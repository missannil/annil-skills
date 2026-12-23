---
name: create-component
description: 创建或调整 Annil 小程序页面、独立自定义组件、原生子组件或 WXML 节点片段，并维护 TS/WXML/JSON/WXSS 与类型契约时使用。
---

# 创建 Annil 组件

按以下顺序实施；先弄清消费项目的版本和约定，再决定组件结构，不要从其他项目照搬目录或业务规则。

## 流程

1. **确认版本与项目规则**
   - 阅读适用的 `AGENTS.md`、项目指令和邻近组件。
   - 从 lockfile 读取项目实际解析的 `annil` 版本（不要用 `package.json` 中的范围版本代替），并按该版本核对安装包类型声明、匹配版本文档/源码和相关测试。不要把其他项目或 `main` 分支行为当作已发布版本事实。
   - 修改现有组件时不要求项目使用最新版；若版本匹配的类型、文档、源码或测试有冲突，记录冲突并依据该已解析版本的发布内容判断。
   - `vscode-annil` 的创建 CLI 只支持 `annil@latest`。仅在新建页面或独立原生组件且已确认锁定版本等于 npm 官方 registry 的 `latest` 稳定版时使用 CLI。若版本不匹配或无法核实，不运行 CLI；只有在邻近项目模板和已安装版本的类型/源码/测试足以验证实现时，才可手动创建，否则停止并报告。
   - 仅在准备调用创建 CLI 时，才通过 npm 官方 registry 查询 `npm view annil@latest version --registry=https://registry.npmjs.org`；修改现有组件时不必为比较最新版而额外查询。可与 `node_modules/annil/package.json` 交叉核对 lockfile 解析版本。可用时一并确认 `hry-types`、小程序 typings 的解析版本，并阅读项目脚本和相关测试以确定验证方式。

2. **判定创建对象**
   - **页面**：`DefineComponent` 使用 `path`；需要根配置时以 `RootComponent()({ isPage: true, ... })` 声明。
   - **独立原生自定义组件**：`DefineComponent` 使用 `name`；需要根配置时使用 `RootComponent()({...})`，`isPage` 默认是 `false`。按项目布局创建自身资源文件。
   - **父组件中的原生子组件**：将已有子组件的文档类型交给 `CustomComponent`，并把返回配置加入父组件的 `subComponents`。若子组件不存在，先确定是否需要新建独立原生组件，再建立父子映射。
   - **WXML 普通节点片段**：若目标只是复用模板中的普通节点片段，检查该版本的 `ChunkComponent` 并按 API 将配置纳入父组件 `subComponents`；它不是独立原生组件，不产生外部组件文档（其 TS 返回类型为 `never`），也不创建 `usingComponents` 注册。
   - 对照需求与现有调用点确认职责，避免把页面、原生组件、子组件配置和模板片段混为一类。

3. **先定组件契约**
   - 明确输入属性、事件、状态归属、模板需要的数据，以及父子组件之间的传值和事件流。
   - 按邻近组件的实际路径、大小写、文件集合和命名方式落位；检查其 `$X` 类型导出、适配器、`usingComponents` 和 `subComponents` 写法。
   - `$X` 是常见的组件文档类型别名，不是 Annil 强制的类型名。普通组件的 `DefineComponent` 返回 `ComponentDoc`，其属性和事件键带 `<name>_` 前缀；页面返回含 `path` 的 `PageDoc`，属性键保留原名。沿用项目导出方式；手写文档类型时，按项目惯例用类型检查（如 `typeEqual`）防止漂移。

4. **需要时通过 vscode-annil CLI 建立骨架**
   - 按第一步的版本门槛确认后，只为新页面或独立原生组件调用 CLI；不要用它替代父组件中的 `CustomComponent`/`ChunkComponent` 配置。
   - 先解析插件 checkout 路径：优先使用 `ANNIL_VSCODE_ANNIL_DIR`；未设置或路径无效时，只检查本机约定路径 `$HOME/Desktop/vscode-annil`。确认目录内存在 `package.json` 和 `scripts/create-component.mjs` 后再调用；不要搜索整个磁盘或臆造路径。两处都不可用时，按项目模式手动创建。
   - 确认 Node 和插件 checkout 的依赖可用后，从消费项目根目录直接运行插件仓库中的脚本；这样不依赖消费项目选择的 pnpm 版本。`--workspace-root` 必须显式指向消费项目，`--parent-dir` 是该项目内已存在的相对目录：

     ```sh
     plugin_dir="${ANNIL_VSCODE_ANNIL_DIR:-}"
     if [ -z "$plugin_dir" ] || [ ! -f "$plugin_dir/scripts/create-component.mjs" ]; then
       plugin_dir="$HOME/Desktop/vscode-annil"
     fi
     if [ ! -f "$plugin_dir/package.json" ] || [ ! -f "$plugin_dir/scripts/create-component.mjs" ]; then
       echo "vscode-annil CLI 未配置或不可用" >&2
       exit 1
     fi
     node "$plugin_dir/scripts/create-component.mjs" \
       --kind component \
       --name "<component-name>" \
       --workspace-root "$PWD" \
       --parent-dir "<existing-relative-parent-directory>"
     ```

     页面将 `--kind component` 改为 `--kind page`，并加 `--page-path "<relative-page-route>"`。组件名不能包含空格或下划线。CLI 成功时返回创建文件的 JSON 清单；目标目录已存在会拒绝覆盖。发生冲突时不要删除或覆盖现有目录，应检查现有文件并另行决定。
   - CLI 使用插件相同的默认/用户 snippets。生成后检查 TypeScript 模板是否符合已核实版本；如果用户 snippet 与该版本不兼容，保留用户设置，报告问题并在新组件中修正，不要重置 snippets。若 Node 或插件依赖不可用，说明具体错误；只有能依据项目模板和版本证据验证时才手动实施，不要自动安装依赖或重置用户 snippets。

5. **同步实现关联契约**
   - 按需以 `RootComponent` 声明根配置，再由 `DefineComponent` 以正确的页面路径或组件名构建；遵循安装版本的 `name`/`path` 类型约束，不用类型断言绕开。属性、事件和模板引用必须互相对应。
   - `RootComponent` 是两阶段工厂；只在确有根数据/逻辑时增加 `rootComponent`。其首调泛型仅在根级 `events` 需要根据子组件文档推导时使用，不要无条件套用泛型。
   - 对原生子组件导入其组件文档类型，以 `CustomComponent<ParentRoot, ChildDoc, OptionalPrefix>()({...})` 建立映射；`OptionalPrefix` 仅在需要时使用。若项目有适配器约定，在适配器中维护映射，并将结果接入 `subComponents`。
   - 同步 TS、WXML 和 JSON：模板标签及属性/事件绑定须与类型契约相符；JSON 只注册实际原生组件，路径与标签一致。不要为已有子组件或 `ChunkComponent` 片段重复创建资源文件。
   - 无论是否使用 CLI，都按项目契约完成组件属性、事件、页面路由、子组件适配器、`subComponents` 及 WXML/JSON 关联。CLI 生成的只是骨架，不代表实现完成。
   - 若未使用 CLI，为新页面或独立原生组件按邻近实现创建项目期望的 `.ts`、`.wxml`、`.json`、`.wxss` 文件；遵循项目对空样式文件、路由注册和 JSON 字段的处理方式。

6. **检查目标组件并处理诊断**
   - 实现完成后，若 `vscode-annil` checkout 中存在 `scripts/check-component.mjs`，用其 CLI 检查目标组件；不要调用 `annil.check-all`，因为该命令会触发全工作区扫描。重新解析 `ANNIL_VSCODE_ANNIL_DIR`，无效时仅检查 `$HOME/Desktop/vscode-annil`，与生成 CLI 使用相同的路径安全规则。

     ```sh
     plugin_dir="${ANNIL_VSCODE_ANNIL_DIR:-}"
     if [ -z "$plugin_dir" ] || [ ! -f "$plugin_dir/scripts/check-component.mjs" ]; then
       plugin_dir="$HOME/Desktop/vscode-annil"
     fi
     if [ ! -f "$plugin_dir/package.json" ] || [ ! -f "$plugin_dir/scripts/check-component.mjs" ]; then
       echo "vscode-annil 单组件检查 CLI 未配置或不可用" >&2
     else
       node "$plugin_dir/scripts/check-component.mjs" \
         --workspace-root "$PWD" \
         --component-file "<relative-path-to-component-ts-json-or-wxml>"
     fi
     ```

     CLI 检查目标文件所在组件目录的 `.ts`、`.json`、`.wxml`，可以读取其引用的子组件定义，但不检查或报告其他组件。它使用工作区 `.vscode/settings.json` 和插件默认值，不包含 VS Code 用户级设置。退出码 `0` 表示无诊断，`1` 表示存在诊断，`2` 表示参数或检查运行错误。
   - 若检查 CLI 不存在或无法运行，不要调用 `annil.check-all` 代替，也不要自动安装插件依赖；继续运行项目已有的类型检查、lint 或测试，并在结果中说明插件诊断未执行。
   - 对与本次实现相关且符合项目预期的诊断进行修复；不要为了清除警告而臆造业务逻辑或放宽规则。修复后重新运行目标组件检查；仍无法解决时保留诊断并在结果中说明。

7. **验证并如实报告**
   - 先检查改动涉及的类型引用、组件路径、WXML 标签与属性/事件、JSON 注册和父组件 `subComponents` 是否一致。
   - 运行消费项目实际提供的最小相关类型检查、lint 或测试；只有项目定义且适用时才运行其专用测试命令。不要假定某个目录布局、前缀或 MiniTest 命令适用于其他项目。
   - 报告实际运行的检查及结果，并说明未能运行的验证。

## API 事实与项目约定

以下 API 关系只适用于已确认的最新稳定版；实现前仍须核对该版本 tag 的文档/源码及安装包类型声明：`RootComponent()({...})` 是两阶段工厂，`isPage` 默认为 `false`；`DefineComponent` 的根定义和 `subComponents` 可选，页面用 `path`、普通组件用 `name`；`CustomComponent` 为父组件内的原生子组件构造类型化配置；`ChunkComponent` 用于 WXML 普通节点片段，不产生独立原生组件文档。维护旧版组件时，以项目 lockfile 指向的版本为准，不直接套用本节结论。

目录布局、文件命名、`$X` 导出名、适配器是否存在及其命名、内部字段前缀、WXML 风格、业务不变量和验证命令都是消费项目约定。Chunk 专属的局部 `Prefix`/`id` 规则只在对应工具协议要求时采用，不是 Annil 全局字段命名规则。先从项目指令与相邻实现取证，不能把单个项目的做法升级为 Annil API 限制或全局要求。

## 参考

以下链接指向 GitHub `main`，仅作为 API 主题索引，不能直接作为版本证据。完成版本核实时，应把链接中的 `main` 替换为与 `annil@latest` 版本对应的 Git tag，并与该版发布包的类型声明交叉核对：

- [RootComponent](https://github.com/missannil/annil/blob/main/docs/api/root-component.md)、[DefineComponent](https://github.com/missannil/annil/blob/main/docs/api/define-component.md)、[CustomComponent](https://github.com/missannil/annil/blob/main/docs/api/custom-component.md)、[ChunkComponent](https://github.com/missannil/annil/blob/main/docs/api/chunk-component.md)
- 返回类型与路径约束：[ComponentDoc](https://github.com/missannil/annil/blob/main/src/api/DefineComponent/returnType/ComponentDoc.ts)、[PageDoc](https://github.com/missannil/annil/blob/main/src/api/DefineComponent/returnType/GeneratePageDoc.ts)、[name/path](https://github.com/missannil/annil/blob/main/src/api/DefineComponent/NameOrPath/NameOrPathOption.ts)
- 实现、直接类型依赖与测试：[package.json](https://github.com/missannil/annil/blob/main/package.json)（peer dependencies）、[RootComponent](https://github.com/missannil/annil/blob/main/src/api/RootComponent/index.ts)、[DefineComponent](https://github.com/missannil/annil/blob/main/src/api/DefineComponent/index.ts)、[CustomComponent](https://github.com/missannil/annil/blob/main/src/api/CustomComponent/index.ts)、[ChunkComponent](https://github.com/missannil/annil/blob/main/src/api/ChunkComponent/index.ts)、[子组件组合实现](https://github.com/missannil/annil/blob/main/src/api/DefineComponent/normalizeOptions/handleSubComponents.ts)、[页面/组件文档测试](https://github.com/missannil/annil/tree/main/src/api/DefineComponent/returnType/test)、[subComponents 测试](https://github.com/missannil/annil/blob/main/src/api/DefineComponent/SubComponents/test/normal.test.ts)
