# vscode-annil CLI

本文只记录 `vscode-annil` 创建和检查组件的 CLI 操作细节。使用前仍须按主 Skill 的版本门槛判断是否允许调用；这些脚本不是 Annil API 版本证据，也不能代替消费项目自身的类型检查和测试。

## 创建页面或独立原生组件

创建 CLI 只支持 `annil@latest`。仅在已确认消费项目 lockfile 中解析的 Annil 版本等于 npm 官方 registry 的 `latest` 稳定版后，才可为新页面或独立原生组件调用。只在准备调用创建 CLI 时查询：

```sh
npm view annil@latest version --registry=https://registry.npmjs.org
```

优先使用 `ANNIL_VSCODE_ANNIL_DIR` 指定的 checkout；变量未设置或其中没有创建脚本时，只回退到 `$HOME/Desktop/vscode-annil`。不要搜索整个磁盘或臆造路径。确认插件目录包含 `package.json` 和 `scripts/create-component.mjs`，并确认 Node 与插件依赖可用；从消费项目根目录直接运行插件仓库中的脚本，这样不依赖消费项目选择的 pnpm 版本。`--workspace-root` 必须显式指向消费项目：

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

页面使用 `--kind page`，并添加 `--page-path "<relative-page-route>"`。`--parent-dir` 必须是消费项目中已存在的相对目录；组件名不能包含空格或下划线。成功时 CLI 返回创建文件的 JSON 清单；目标目录已存在会拒绝覆盖。发生冲突时不要删除或覆盖现有目录，应先检查现有文件并另行决定。

CLI 使用插件相同的默认/用户 snippets。检查生成的 TypeScript 模板是否符合已核实的 Annil 版本。如果用户 snippet 不兼容，保留用户设置，在新组件中修正并报告问题；不要重置 snippets。若 Node 或插件依赖不可用，说明具体错误，不要自动安装依赖。只有项目模板和版本证据足以验证实现时才手动创建，否则停止并报告。

## 检查单个组件

检查 CLI 不要求消费项目使用最新版 Annil。优先使用 `ANNIL_VSCODE_ANNIL_DIR` 指定的 checkout；变量未设置或其中没有检查脚本时，只回退到 `$HOME/Desktop/vscode-annil`。不要搜索整个磁盘或臆造路径。确认目录内存在 `package.json` 和 `scripts/check-component.mjs` 后，从消费项目根目录运行：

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

`--component-file` 可指向目标组件的 `.ts`、`.json` 或 `.wxml` 文件。CLI 检查该文件所在组件目录的 `.ts`、`.json`、`.wxml`，可以读取其引用的子组件定义，但不检查或报告其他组件。它使用工作区 `.vscode/settings.json` 和插件默认值，不包含 VS Code 用户级设置。退出码 `0` 表示无诊断，`1` 表示存在诊断，`2` 表示参数或检查运行错误。

若检查 CLI 不存在或无法运行，不要用 `annil.check-all` 代替，也不要自动安装插件依赖；继续运行消费项目已有的类型检查、lint 或测试，并在结果中说明插件诊断未执行。只修复与本次实现相关且符合项目预期的诊断；不要为清除警告臆造业务逻辑或放宽规则。修复后重新运行目标组件检查；仍无法解决时保留诊断并如实报告。
