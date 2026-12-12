# Impeccable 工程导读

在聊天框输入 `/impeccable audit`，代理会阅读项目背景，选择检查项，最后按优先级解释问题。在终端执行 `impeccable detect demo.css`，给定相同的文件、配置和引擎，检测器可以重复给出同一条字体警告。**前者由代理执行一套工作流程，后者由程序执行明确的规则。** 理解这两种入口，就能判断一项改动应该落在哪里。

第一次接触仓库，先做第 1 节的实验，再沿第 2 节的图读一遍调用链。准备贡献代码时，第 5 节按任务列出了修改位置和验证方法。

## 1. 用一行 CSS 观察检测器

在仓库根目录运行。开发环境建议用 Node.js 22.18 或更高版本，Bun 版本以 [.bun-version](../.bun-version) 为准。以下命令适用于 Bash，使用仓库自己的 CLI 入口，无需启动网站、浏览器或配置模型密钥。首次安装需要联网获取依赖和对应平台的引擎。

```bash
bun install --frozen-lockfile
node cli/bin/cli.js --version
node cli/bin/cli.js detect --list-rules | grep overused-font
```

用临时目录隔离实验。把命令放在条件判断里，便于在启用 `set -e` 的终端里观察非零退出码。

```bash
demo=$(mktemp -d)
for font in Inter system-ui; do
  printf 'body { font-family: %s, sans-serif; }\n' "$font" > "$demo/demo.css"
  code=0
  node cli/bin/cli.js detect --json "$demo/demo.css" || code=$?
  echo "$font -> $code"
done
```

以引擎 0.1.42 和默认配置为例，第一次能看到一条包含以下字段的记录，第二次得到 `[]`。

```json
{
  "antipattern": "overused-font",
  "severity": "warning",
  "line": 1,
  "snippet": "font-family: Inter"
}
```

| 普通扫描的退出码 | 含义 | 接入持续集成时如何处理 |
| --- | --- | --- |
| 0 | 没有主要发现，仍可能有建议项 | 实验中对应 system-ui |
| 2 | 完成扫描且有主要发现 | 实验中对应 Inter。读取规则 ID、文件和行号 |
| 1 | 扫描出错或未完整执行 | 先查标准错误。即使其他文件有发现，也优先返回 1 |

这里的警告针对字体使用过于普遍。换成系统字体只是实验的对照组。若产品明确规定品牌字体，应结合设计规范判断如何处理。扫描结果为空也不能证明页面在手机上易读。

## 2. 架构全景

图中上半部分发生在维护者构建分发包时，下半部分发生在用户项目里。实线表示生成或调用，虚线表示共享的规则能力。Rust 的独立代码包称为 crate，仓库用 [Cargo 工作区](../Cargo.toml) 统一管理它们。

```mermaid
flowchart TD
  subgraph Build[构建与分发]
    S[skill 源稿与参考材料] --> T[构建脚本与平台转换器]
    T --> D[dist 中的各平台技能包]
  end
  D --> A[安装后由编码代理读取]
  A --> L[技能启动脚本]
  N[终端或 CI] --> J[npm 入口 cli/bin/cli.js]
  L --> R[Rust CLI 路由]
  J --> R
  R --> C[context 与 hook]
  R --> V[live 与 comp-verbs]
  R --> F[detect 调度]
  F --> X[文本匹配]
  F --> H[静态 HTML]
  F --> B[浏览器页面]
  H -.-> K[core 与 foundation]
  B -.-> K
  W[扩展与页内脚本] --> M[WebAssembly 导出]
  M -.-> K
```

### 从终端追到字体规则

1. [cli/bin/cli.js](../cli/bin/cli.js) 负责选择可执行文件。依次查看显式指定的 `IMPECCABLE_BIN`、npm 平台可选依赖、版本缓存和下载路径。`--version` 由这层直接回答，显示 npm 包版本。要确认引擎可用，实际跑一次扫描。
2. [main.rs](../crates/cli/src/main.rs) 进入 [router.rs](../crates/cli/src/router.rs)。从 `run` 跟到 `run_inner`，搜索 `"detect" =>`。路由把参数、输入输出环境和已装配的检测引擎交给检测模块。
3. [detect/src/cli.rs](../crates/detect/src/cli.rs) 组织扫描、配置与结果输出。沿 [detect_text.rs](../crates/detect/src/detect_text.rs) 和 [regex_matchers.rs](../crates/detect/src/regex_matchers.rs) 查找字体匹配条件，再到 [registry.rs](../crates/foundation/src/registry.rs) 对照规则元数据。规则名称和触发条件可以分别修改。
4. 回到 `detect/src/cli.rs` 搜索 `had_operational_failure`，对照上面的退出码表。供脚本读取的 JSON、GitHub 行内注释和 SARIF 扫描报告在这里分流。修改输出格式前先查 [CLI 行为契约](CLI-CONTRACT.md)。

用一个稳定的规则 ID 搜索比从头读完整个工作区更快。下面的命令会同时找到实现、忽略逻辑和回归用例。

```bash
git grep -n 'overused-font' -- crates/detect crates/foundation crates/html crates/core
```

### 同一页面为什么会有不同结果

| 输入 | 检测器看得到什么 | 下一处断点 |
| --- | --- | --- |
| CSS 等源码 | 文件中的声明、位置及相邻文本 | [文本扫描](../crates/detect/src/detect_text.rs) |
| 静态 HTML | 解析后的元素树和静态可求得的样式 | [HTML 适配器](../crates/html/src/page.rs) |
| URL | 浏览器执行脚本后的页面、布局及可采集的视觉信息 | [浏览器采集](../crates/browser/src) 和 [页面检查](../crates/core/src/browser/page_checks.rs) |

例如，组件运行后才插入的标题不会出现在初始 HTML 里。排查漏报时先确认输入是否含有目标元素，再查规则。[engines.rs](../crates/detect/src/engines.rs) 定义了静态和浏览器引擎的接口，CLI 路由负责提供具体实现。这样测试调度逻辑时可以替换采集方式。URL 路径通过 Chrome DevTools Protocol（CDP）读取浏览器状态，需要可用的 Chrome 或 Edge。

[foundation](../crates/foundation/src) 定义页面抽象、颜色运算、规则目录和发现记录，[core](../crates/core/src) 实现共享检查和判定。[wasm](../crates/wasm/src) 把其中的能力导出为可在浏览器内运行的 WebAssembly。[bundle](../crates/bundle/src) 将它与 [页内脚本](../browser-bundle) 组装起来，供 [浏览器扩展](../extension) 等使用。修改共享规则后，原生 CLI 和浏览器端都要验证。

## 3. 从聊天命令追到项目上下文

以在编码代理中输入 `/impeccable audit` 为例，按下面的顺序读源码。

1. [SKILL.src.md](../skill/SKILL.src.md) 是代理读取的技能说明源稿。先找 `context`，再找命令表中的 `audit`。代理会在用户项目目录运行技能自带的[启动脚本](../skill/scripts/impeccable)，由它找到并调用 Rust 二进制。这里的工作目录决定了要读取哪个项目。
2. [context](../crates/context/src) 收集项目背景。项目里的 `PRODUCT.md` 说明为谁解决什么问题，`DESIGN.md` 记录视觉系统。前者可通过聊天命令 `/impeccable init` 建立，后者可用 `/impeccable document` 提取。想看真实样例，可读本仓库的 [产品说明](../PRODUCT.md) 和 [设计说明](../DESIGN.md)。
3. 比较 [Web 审计流程](../skill/reference/audit.md) 和 [原生应用审计流程](../skill/reference/audit.native.md)。代理按目标选择材料，结合证据组织报告。如果要改变报告的排序或建议，先读这里。如果检测器对同一输入稳定误报，再查第 2 节。
4. [hook](../crates/hook/src) 提供另一种触发方式。支持钩子的代理可以在编辑 UI 文件后自动收到检测反馈。排查“手动扫描有效，编辑后没有反馈”时，先查宿主是否安装并触发了钩子。

还有两条适合进阶阅读的路径。[live](../crates/live/src) 管理本地服务、会话、框架注入和接受变更，可沿 `live`、`live-status`、`live-accept` 追踪一次交互。[comp-verbs](../crates/comp-verbs/src) 组织设计稿比对命令，[comp](../crates/comp/src) 负责像素、字体和度量运算。需要理解比对指标时读 [保真度说明](COMP-FIDELITY.md)。

## 4. 从一份技能源稿到多个平台

仓库根目录里有很多相似的技能文件。先辨认文件由谁维护，能避免手改的内容在下次生成时丢失。

| 位置 | 维护方式 |
| --- | --- |
| [skill/](../skill) | 编辑源稿、参考文档、代理说明和启动脚本 |
| [scripts/build.js](../scripts/build.js) | 读取源稿，组织转换、打包和校验 |
| [providers.js](../scripts/lib/transformers/providers.js) 和 [factory.js](../scripts/lib/transformers/factory.js) | 定义宿主平台差异，生成对应的目录、文件头和路径 |
| `dist/` 与 `build/` | 本地构建产物，Git 忽略 |
| `.agents/`、`.claude/`、`.cursor/`、`plugin/` 等 | 供直接安装的受版本控制产物，由技能发布流程同步 |

**动手练习**　在仓库根目录运行以下命令，对照源稿与 Codex 产物的文件头。观察平台保留了哪些字段，再在转换器配置中找原因。

```bash
bun run build
head -n 12 skill/SKILL.src.md
head -n 12 dist/codex/.codex/skills/impeccable/SKILL.md
git status --short
```

日常构建跳过根目录同步。普通贡献无需执行 `build:release`。新增平台前读 [开发说明](DEVELOP.md) 和 [平台能力表](HARNESSES.md)。官网与线上服务由独立仓库维护，运行本地检测器无需启动它们。

## 5. 从第一次修改到跨端贡献

| 阶段 | 练习 | 如何判断完成 |
| --- | --- | --- |
| 入门 | 复现第 1 节，解释警告与退出码 | 能区分命中规则与扫描未完成 |
| 修改技能 | 选一条审计说明，追踪它在两个平台的生成位置 | `bun run build` 和 `bun test tests/build.test.js` 通过，根目录分发文件无意外变化 |
| 修改规则 | 针对一个误报写最小复现，同时保留一个应命中的正例 | 先看到回归测试失败，修改后两例均符合预期。用本地引擎重跑示例 |
| 跨端验证 | 用同一页面比较静态文件、URL 和扩展结果 | 能解释采集差异，对共享逻辑的变化补充回归测试 |

**验证自己编译的引擎**　准备 Rust stable 和 [工具链文件](../rust-toolchain.toml) 指定的目标。在仓库根目录执行以下命令。环境变量只影响这一次调用，避免后续误用调试版本。

```bash
cargo build --release -p impeccable
IMPECCABLE_BIN="$PWD/target/release/impeccable" node cli/bin/cli.js detect --list-rules
cargo test --workspace
```

修改 Rust 后仅执行 `bun run build` 不会重编引擎。若改动看不到效果，给第 1 节的扫描命令也加上同一个 `IMPECCABLE_BIN` 前缀。使用发布版时可对照 [ENGINE_VERSION](../ENGINE_VERSION) 与 [技能版本锁定文件](../skill/scripts/VERSION)。

**选择测试范围**　日常 JavaScript 回归用 `bun run test:core`。若 Linux 环境的默认 `umask` 为 `0077`，且归档解压测试得到 `0700` 而期望 `0755`，可用 `(umask 022 && bun run test:core)` 仅调整测试子进程。涉及命令输出时对照 [oracle 样本](../tests/oracle) 并检查测试是否实际运行。涉及扩展时按 [引擎构建说明](ENGINE.md) 准备 wasm-pack，再执行 `bun run build:extension`，用真实页面验证。

提交前查看 [贡献约定](../AGENTS.md) 和 [CI 工作流](../.github/workflows/ci.yml)。技能、npm CLI、引擎和扩展各有版本与发布流程。代码合入 main 后，已安装的用户仍可能在运行旧版，排查问题时应同时记录入口、版本、输入和退出码。
