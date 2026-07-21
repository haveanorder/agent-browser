# Windows Chrome 启动崩溃修复记录

## 项目背景

agent-browser 是 Vercel Labs 开源的浏览器自动化工具，核心是一个用 Rust 编写的 CLI 和常驻 daemon。daemon 负责管理 Chrome 生命周期，通过 Chrome DevTools Protocol (CDP) 与浏览器通信，对外暴露快照、导航、表单交互、截图、网络控制等命令。

跨平台进程管理是这个项目最棘手的工程问题之一。Chrome 不是单一进程，而是一个进程树：主进程负责协调，GPU 进程负责渲染，renderer 进程负责每个标签页的页面逻辑，utility 进程负责网络服务和各种辅助任务，crashpad 进程负责崩溃上报。这些子进程是 Chrome 自己 fork 出来的，不是 agent-browser 直接创建的。当 agent-browser 要关闭 Chrome 时，只杀主进程是不够的，子进程会变成孤儿继续运行，占住端口、锁住 user-data-dir 里的文件、拖慢系统。

Unix 平台用进程组（process group）来解决这个问题。`try_launch_chrome` 在 `pre_exec` 里调用 `setpgid(0, 0)` 让 Chrome 主进程成为一个新进程组的组长，之后用 `killpg(-pgid, SIGKILL)` 一次性杀掉整个进程树。Windows 平台没有进程组这个概念，需要用别的机制。

## Bug 描述

### 症状

在 Windows 上执行 `agent-browser open <url>` 时，daemon 尝试自动启动 Chrome 但静默失败，报错信息如下：

```
Chrome exited early (exit code: 0) without writing DevToolsActivePort
(also tried parsing stderr) Chrome exited before providing DevTools URL (no stderr output from Chrome)
Hint: try passing --args "--no-sandbox" if Chrome crashes silently in your environment
```

Chrome 的退出码是 0，意味着不是崩溃，而是正常退出。错误提示里的 `--no-sandbox` 建议是误导性的，手动加这个参数无法修复问题。

### 关键事实

手动用命令行启动 Chrome 完全正常。以下命令在 Windows 上可以成功启动 Chrome 并开放 CDP 调试端口：

```
chrome.exe --headless --remote-debugging-port=9222 --no-sandbox --user-data-dir=<dir>
```

用 curl 访问 `http://localhost:9222/json/version` 能拿到正常的 CDP 端点信息。这说明 Chrome 本身没有问题，问题出在 agent-browser daemon 启动 Chrome 的方式上。

`agent-browser doctor` 的所有检查项都能通过，包括 Chrome 路径发现和网络连通性检测。

### 影响范围

这个 bug 不是偶发的，而是在 Windows 上稳定复现。Issue #1506 的报告者和确认者（ManifestM23）在两台不同的 Windows 机器上独立复现了相同症状。

确认者还发现了一个严重的次生问题：每次失败的启动都会泄漏整个 Chrome 进程树。Chrome 主进程退出后，它创建的 renderer、GPU、utility、crashpad 子进程不会被清理，继续驻留在系统中。单次失败大约泄漏 35 个进程，在反复测试中累积到了 507 个孤儿 chrome.exe 进程。

版本回归方面，0.28.0 版本只在传 `--session <name>` 参数时复现，0.31.1 版本在所有路径上都复现，说明问题在某次更新中扩大了。

### 涉及的 GitHub Issues

| Issue | 标题 | 关键信息 |
|-------|------|----------|
| [#1506](https://github.com/vercel-labs/agent-browser/issues/1506) | Windows: Chrome exits immediately (exit code 0) — missing DETACHED_PROCESS flag | 最核心的 issue，报告者做了深入的根因分析 |
| [#868](https://github.com/vercel-labs/agent-browser/issues/868) | Browser fails to start on Windows - DevTools URL not detected | 早期报告，同类问题 |
| [#1406](https://github.com/vercel-labs/agent-browser/issues/1406) | Chrome fails to launch when running agent-browser from an elevated shell on Windows | 管理员权限启动时的变体，根因不同但症状相似 |

## 根因分析

### 问题一：Chrome 进程未与父进程分离

`try_launch_chrome` 函数（`cli/src/native/cdp/chrome.rs`）负责启动 Chrome。它构建命令行参数，设置 stdio 管道，然后调用 `Command::new(chrome_path).spawn()` 创建子进程。

Unix 平台的实现是完整的。在 `spawn()` 之前，代码通过 `pre_exec` 钩子调用了 `setpgid(0, 0)`，把 Chrome 放入一个新的进程组，使其独立于父进程的进程组。这样即使 daemon 的进程组收到信号或者 daemon 本身退出，Chrome 也不会受影响。

Windows 平台缺少等效的进程分离逻辑。`Command::spawn()` 创建的 Chrome 进程默认继承父进程的 console 和进程组。当 daemon 的 stdin、stdout、stderr 管道被关闭，或者父进程的 console handle 状态发生变化时，Chrome 子进程会跟着退出。Chrome 写了 DevToolsActivePort 文件之后就退出了，退出码 0，没有任何 stderr 输出，从 agent-browser 的角度看就是"Chrome 正常启动后立刻消失了"。

Windows 提供了三个进程创建标志来解决这个问题：

- `DETACHED_PROCESS` (0x00000008)：子进程不继承父进程的 console，相当于 Unix 的进程组脱离
- `CREATE_NEW_PROCESS_GROUP` (0x00000200)：子进程成为新进程组的根，不受父进程 Ctrl+C 信号影响
- `CREATE_NO_WINDOW` (0x08000000)：不创建 console 窗口，避免 headed 模式下的窗口闪烁

这三个标志组合使用，可以让 Chrome 进程在 daemon 的 console handle 关闭后继续存活。

### 问题二：进程树清理缺失

`ChromeProcess::kill` 负责关闭 Chrome。Unix 平台先用 `child.kill()` 杀主进程，再用 `killpg(-pgid, SIGKILL)` 杀整个进程组，最后 `child.wait()` 回收资源。这套流程能确保 Chrome 的所有子进程都被清理。

Windows 平台只有 `child.kill()` 和 `child.wait()`。`child.kill()` 在 Windows 上调用 `TerminateProcess`，只终止主进程，不影响它的子进程。Chrome 的 renderer、GPU、utility 进程成为孤儿，继续运行直到系统重启或手动杀掉。

这正是 Issue #1506 确认者观察到的进程泄漏的来源。每次 `try_launch_chrome` 失败后进入错误处理路径，调用 `child.kill()` 尝试清理，但只杀了主进程，几十个子进程全部残留。

## 我们的修复方案

修改集中在 `cli/src/native/cdp/chrome.rs` 一个文件，共 36 行新增代码，不改动任何现有逻辑。

### 修复一：Windows 进程分离标志

在 `try_launch_chrome` 函数中，`cmd.spawn()` 之前，Unix 的 `pre_exec` 代码块之后，新增 Windows 专用的进程创建标志设置：

```rust
#[cfg(windows)]
{
    use std::os::windows::process::CommandExt;
    const DETACHED_PROCESS: u32 = 0x00000008;
    const CREATE_NEW_PROCESS_GROUP: u32 = 0x00000200;
    const CREATE_NO_WINDOW: u32 = 0x08000000;
    cmd.creation_flags(DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP | CREATE_NO_WINDOW);
}
```

这段代码通过 `#[cfg(windows)]` 条件编译，只在 Windows 平台编译时生效，对 macOS 和 Linux 完全无影响。`CommandExt::creation_flags` 是 Rust 标准库提供的 Windows 专属 API，底层调用 `CreateProcess` 的 `dwCreationFlags` 参数。

### 修复二：Windows 进程树清理

在 `ChromeProcess::kill` 方法开头，`child.kill()` 之前，新增 Windows 专用的进程树终止逻辑：

```rust
#[cfg(windows)]
{
    let pid = self.child.id().to_string();
    let _ = Command::new("taskkill")
        .args(["/T", "/F", "/PID", &pid])
        .stdout(Stdio::null())
        .stderr(Stdio::null())
        .spawn()
        .and_then(|mut c| c.wait());
}
```

`taskkill /T /F /PID <pid>` 是 Windows 内置命令，`/T` 表示递归终止整个进程树，`/F` 表示强制终止。先于 `child.kill()` 执行，确保在杀主进程之前先清理所有子进程。`taskkill` 的输出被重定向到 null，避免在 daemon 的日志里产生噪音。

选择 `taskkill` 而不是 Windows API 是出于实现简洁性和可靠性的权衡。`taskkill` 是 Windows 自带工具，不需要额外依赖，且能正确处理多级子进程树。缺点是启动一个额外的 `taskkill` 进程有少量开销，但对于 Chrome 关闭这种低频操作来说可以忽略。

### 设计决策说明

这个修复方案刻意保持了最小化改动。两个 `#[cfg(windows)]` 代码块分别插入到现有的 Unix 代码块之后，结构上完全对称，不修改任何共享代码路径。这样的好处是：

1. Unix 平台的编译和运行行为完全不变，不会引入回归
2. 代码审查时容易理解每个改动的意图
3. 如果上游维护者有自己的方案，可以只 cherry-pick 其中一部分

没有选择修改 `ChromeProcess` 结构体添加新字段，是因为 `taskkill` 方案不需要持久化任何句柄或状态。进程树清理是即时操作，不需要在 `ChromeProcess` 的生命周期中维护额外资源。

## 其他修复方案对比

在调研过程中发现了两个相关的上游 PR，它们用不同的方式解决了 Windows 进程管理问题。

### PR #1549：Windows Job Object 方案

由 mynameistito 提交，目前处于 DRAFT 状态，主要解决 Issue #1498（headless 模式下的桌面残留黑框），同时顺带处理了进程树清理。

这个方案的核心是用 Windows Job Object 来管理 Chrome 进程树。Job Object 是 Windows 内核提供的进程组管理机制，比 `taskkill` 更底层也更可靠。

**进程树清理方面**，PR #1549 在 `ChromeProcess` 结构体中新增了一个 `WindowsJob` 字段，持有一个 Job Object 句柄。启动 Chrome 后立即调用 `AssignProcessToJobObject` 把 Chrome 主进程关联到这个 Job Object，并设置 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` 限制标志。这个标志的语义是：当 Job Object 的最后一个句柄被关闭时，关联的所有进程（包括子进程）会被自动终止。

清理时调用 `TerminateJobObject` 一次性杀掉整个 Job 里的进程树。即使 daemon 进程意外崩溃，`WindowsJob` 的 `Drop` 实现会关闭句柄，触发 kill-on-close，Chrome 进程树也会被自动清理。这是一个比 `taskkill` 更优雅的方案，因为它保证了即使 daemon 被强制终止，Chrome 子进程也不会变成孤儿。

**进程分离方面**，PR #1549 没有添加 `DETACHED_PROCESS` 等创建标志。它处理的不是 Chrome 静默退出的问题，而是 headless 模式下 Chrome 的隐藏窗口在 Windows 桌面上留下黑色矩形的视觉 bug。修复方式是给 headless Chrome 加 `--window-position=-32000,-32000` 参数，把隐藏窗口移到虚拟桌面之外的区域。

**依赖方面**，PR #1549 需要扩展 `windows-sys` 的 feature flags，新增 `Win32_System_JobObjects` 和 `Win32_Security`，增加了编译依赖。

### PR #1430：管理员权限降级方案

由 mxschmitt（Playwright 的核心贡献者）提交，解决 Issue #1406，处理的是另一种 Chrome 启动失败场景：当 agent-browser 从 UAC 提权的 shell 中运行时，Chrome 检测到自己是被提权进程启动的，会自动降权重启一个非提权版本的自己，导致 daemon 持有的进程句柄指向一个已经退出的进程。

这个方案的修复方式是用 `CreateProcessWithTokenW` 复制 Explorer 的中等完整性令牌来启动 Chrome，从源头上避免提权问题。Chrome 不会触发自动降权，daemon 也能保持有效的进程句柄。

这个方案和我们的 bug 是不同的根因，但症状高度相似（Chrome exit code 0，DevToolsActivePort 缺失），值得一提因为它们说明了 Windows 上 Chrome 进程管理的复杂性。

### 方案对比总结

| 维度 | 我们的方案 | PR #1549 (Job Object) | PR #1430 (降权) |
|------|-----------|----------------------|----------------|
| 解决的核心问题 | Chrome 静默退出 + 进程泄漏 | 桌面黑框 + 进程泄漏 | 提权导致的 Chrome 退出 |
| 进程分离机制 | DETACHED_PROCESS 等创建标志 | 无（未处理此问题） | 令牌复制 + 非提权启动 |
| 进程树清理机制 | taskkill /T /F | Job Object kill-on-close | 未涉及 |
| daemon 崩溃时的清理 | 不保证 | 保证（句柄关闭触发清理） | 不适用 |
| 新增依赖 | 无 | windows-sys 新 feature | Windows API 调用 |
| 代码复杂度 | 低（36 行，纯标准库） | 中（新增 WindowsJob 结构体） | 高（令牌复制 + CreateProcess） |
| 修复的 issue | #1506, #868 | #1498 | #1406 |

理想情况下，完整的 Windows 修复应该结合我们的进程分离标志和 PR #1549 的 Job Object 清理机制。前者解决 Chrome 静默退出，后者提供更可靠的进程树生命周期管理。这两个方案是互补的，不是互斥的。

## 编译验证

代码使用 Rust stable 工具链编译验证。由于开发环境没有安装 MSVC Build Tools，使用 MinGW (x86_64-pc-windows-gnu) target 编译。项目的 CI 使用 MSVC target (x86_64-pc-windows-msvc)，两者在 `#[cfg(windows)]` 代码块的编译行为上一致，`CommandExt::creation_flags` 和 `Command::new("taskkill")` 都是跨 toolchain 的标准库 API。

```
cargo +stable-x86_64-pc-windows-gnu build --release --target x86_64-pc-windows-gnu
```

`cargo fmt -- --check` 确认代码格式符合项目规范。

## 文件变更

```
cli/src/native/cdp/chrome.rs | 36 ++++++++++++++++++++++++++++++++++++
1 file changed, 36 insertions(+)
```

仅修改一个文件，36 行纯新增，零行删除。两个改动点都是 `#[cfg(windows)]` 条件编译块，对 Unix 平台编译结果无任何影响。
