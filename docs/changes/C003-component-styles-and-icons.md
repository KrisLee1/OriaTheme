# C003: 组件级样式与图标风格联动

Status: Draft

## Outcome and non-scope

**目标是一次选主题，组件与图标自动跟随，例外只改一处。** 主题作者统一设置材质、填充和纹理，应用开发者可以只让某个弹窗用实色。已有页面无需逐个添加透明度或模糊变量。原有主题、普通组件、单图导入保持可用。

| 库 | 负责 | 独立使用 |
| --- | --- | --- |
| OriaTheme | 描述视觉角色、校验主题、编译变量、编辑及分发预设 | 普通 HTML 或任意组件库可消费 CSS 变量 |
| OriaUI | 选择绘制位置，维护组件语义、交互、无障碍、局部覆盖和插槽 | 内置默认样式，允许直接传材质或写 CSS |
| OriaIcon | 根据已有绘图数据选择轮廓、类型、线宽和颜色 | 保留单图入口与 SDK 参数，可接普通配置对象 |

三库无新增相互依赖或强制 peer 依赖，无第四个运行时包。CSS 在同一作用域自动生效，动态换形需要应用在入口连接一次。所有新字段、子路径、示例 API 和性能目标均为提议。仅覆盖 Web，不改变组件的布局、行为协议或既有发布承诺。Phase 09 范围不变。

## Current facts

下表依据本地源码核对，版本指仓库提交。现行约束见 [Token Contract v2](../specifications/token-contract-v2.md)、[主题模型](../specifications/theme-model.md) 和 [Runtime DOM](../specifications/runtime-dom.md)。

| 仓库 | 现状 | 对设计的影响 |
| --- | --- | --- |
| OriaTheme · `2916b7a` | `packages/core/src/standard-v2.ts` 定义 134 个源 token 和 14 个派生变量。`theme.ts` 拒绝未知路径，旧编辑器对字段和布局也有校验。 | 已发布的 `oria-standard@2` 无法直接读取新增字段。`radius.lg` 属于派生结果，不能作为源 token 引用。 |
| OriaUI · `3caf660` | `src/ui/foundation.css` 已把 `--oria-color-fg`、`--oria-color-primary`、`--oria-radius-lg` 等映射到 `--ou-ink`、`--ou-accent`、`--ou-panel-radius`。`src/ui` 跟踪的 CSS 去注释后约有 760 个不同的 `--ou-*` 名称，包含声明与引用。 | 主题接入已有基础。`--ou-*` 还承载光标、测量、动画等局部状态，且有 `--ou-disabled-opacity` 等已记录的覆盖点。 |
| OriaIcon · `9fb8324` | `index.html`、`app.js`、`stroke-weight.js` 和 `scripts/drawing.mjs` 共用「风格」三档。小圆角和大圆角即便使用相同的圆形线帽、连接方式，轮廓仍可能不同。 | CSS 可以传色。换轮廓要选用图标已有的绘制数据。`strokeLinecap` 和 `strokeLinejoin` 保留给兼容输入及显式 SDK 调用。 |

- 本地现有构建包含 44 套预设。88 个明暗模式中，`backdrop.blur.lg` 为 0–36px，`3xl` 最高 115.2px。Line Art 和 Line Blaze 的模糊刻度为零，Glass 的抬升表面色已有 alpha。选择「毛玻璃」时要能解释实际效果。
- `packages/core/src/theme.ts` 当前会遍历契约并排序，未输出的字段可能跳过引用求值。用现有 Core 在内存中验证过，隐藏数值字段的自引用与越界引用可能漏检，基础颜色反向引用扩展键又会在删除扩展字段后悬空。这些边界须纳入扩展验收。
- OriaUI 的 `src/ui/overlays.css` 只覆盖部分浮层。颜色选择器有自己的背景和滤镜，导航栏有 CSS 和 SVG 两条模糊路径，浮动工具栏由外框绘制。Dialog 和 Popover 通过 Portal 挂载。通用选择器无法覆盖全部实际绘制位置。

## Proposed mechanism and affected contracts/data

### 1. 开发者接入与公共命名

**最短路径。** 使用支持本方案的 OriaUI 版本时，保留现有样式导入，在应用根启用一次主题即可。以下为 React 接入草案，`SettingsPage` 为业务页面。

```tsx
// theme-config.ts
import { prepareStyles } from "@oriatheme/runtime-dom/styles"

export const { config, bootstrap } = prepareStyles()
```

```tsx
// App.tsx
import { OriaThemeProvider } from "@oriatheme/react"
import { config } from "./theme-config"
import { SettingsPage } from "./SettingsPage"

export function App() {
  return <OriaThemeProvider config={config}><SettingsPage /></OriaThemeProvider>
}
```

`prepareStyles()` 生成匹配的契约、默认主题、变量前缀、独立存储键与首屏选项。没有传预设时只加载默认主题，传入时只加入所选预设。SSR 和首屏脚本使用同一份 `bootstrap` 选项。仅使用基础 v2 的项目继续走原入口。

统一公开风格，沿用 OriaTheme 的小写点路径、短语义名和连字符 CSS 输出。默认前缀 `--oria-`。编辑器用「组件级样式」「图标」分组，JSON 保持现有 `modes.light` 和 `modes.dark` 平铺结构，避免同时维护两套值。

| 层次 | 示例 | 所有者与约束 |
| --- | --- | --- |
| 基础样式 | `color.primary` → `--oria-color-primary` | OriaTheme 保持 v2 原义和回退。 |
| 组件级样式 | `card.radius` → `--oria-card-radius`、`button.primary.bg` → `--oria-button-primary-bg` | 使用通用角色名。其他组件库或普通 HTML 也能消费。 |
| 图标 | `icon.corner` → `--oria-icon-corner`、`icon.stroke.width` → `--oria-icon-stroke-width` | 公开名描述已有能力。图标渲染器通过经校验的值选绘图参数。 |
| 库内实现 | `--ou-*`、OriaIcon 现有 `--oria-cap` / `--oria-join` 等 | 保留现有用途。需要新增 UI 专属公开变量时才用 `--oria-ui-*`，不为每个内部值生成别名。 |

### 2. 视觉角色与组件覆盖

**先确定由谁绘制，再决定需要哪些字段。** OriaTheme 维护有限的角色与字段表。OriaUI 在自己的样式与测试中维护组件映射。一个组件可分属多个角色，例如 Select 的输入外框用 `input`，弹出列表用 `popover`，选中行用 `selection`。新增组件先复用现有角色，只有出现无法独立表达的稳定差异才新增公共字段。

#### 七类表面

支持独立材质、底色、前景色及适用的轮廓和装饰。`overlay` 是悬浮弹层与弹窗的共享设置，页面中没有额外的 overlay 组件。

| 角色 | 首期覆盖 | 实际绘制位置和例外 |
| --- | --- | --- |
| 卡片 `card` | Card、内容卡片、统计卡片的卡片容器 | 外框绘制一次，标题、正文、页脚不重复铺底 |
| 面板 `panel` | 属性面板、设置面板、检查器、有独立底色的分区 | 只改承载表面的外框，跳过布局容器和滚动区 |
| 侧边栏 `sidebar` | Sidebar 列表与折叠窄栏 | 保留分隔边、折叠宽度、虚拟列表和当前项 |
| 导航栏 `navbar` | AppBar、应用明确接入的页头或导航容器 | 背景与胶囊层择一。NavigationMenu、Menubar 保持无外框，菜单弹出部分用 `popover` |
| 工具栏 `toolbar` | 行内、吸附、折叠和悬浮工具栏 | 行内根节点或悬浮外框绘制，工具组和按钮不重复绘制 |
| 悬浮弹层 `popover` | Popover、HoverCard、下拉/右键/多级菜单、导航与工具栏弹层、Select / Combobox / TreeSelect 下拉、日期、时间、颜色选择器 | 弹出外框和箭头同色。内嵌面板、色盘、滚轮与选中条维持自身用途 |
| 弹窗 `dialog` | Dialog、AlertDialog、Sheet、Drawer | 共享窗口表面，保留贴边几何、手势、吸附点与全屏布局。遮罩独立使用 `color.scrim` 或实例指定的 backdrop |

**反馈复用。** 默认表面型 Toast 与 Tooltip 只读取 `overlay` 的材质，保留成功、错误、反色和强调配色。显式无底、反色提示或对比不足时保留原外观。Toast 的旧 outline 滤镜必须纳入互斥检查。原生选择器只在宿主允许自定义绘制时接入。第三方组件可在其共用外框接入一次。

#### 操作、表单与选中状态

| 角色或规则 | 覆盖范围 | 首期开放和复用的能力 |
| --- | --- | --- |
| `button` | 各按钮的共用外形 | `button.radius`。方形、胶囊、图标按钮和组合接缝保留自身几何 |
| `button.primary` / `button.secondary` | 主次按钮 | 可分别设底色、前景、圆角、边线、`hover.bg` 和 `active.bg`。主按钮可设渐变与阴影，次要按钮始终平面，不提供阴影字段 |
| `input` | Input、Textarea、密码、数值、搜索、Select、Combobox、InputGroup 等输入外框 | 底色、前景、轮廓、`focus.border.color`。复用 `field-frames.css`，父框已绘制时内部 input 保持透明 |
| `choice` | Checkbox、半选、Radio、Switch | 仅 `choice.bg` 和 `choice.fg`，用于选中强调色和对比前景。沿用原边线、圆环、轨道、滑块和焦点语义 |
| `selection` | Tabs、分段按钮、菜单、导航当前项、列表与树选中项 | 仅 `bg`、`fg`。可引用 `color.selection` 和 `color.selection.fg`。保留指示线、选中块形状、键盘焦点及原生文本选择 |
| `badge` | Badge、Tag 等标记 | 底色、前景、圆角和边线，业务指定的状态色优先 |

首版不给每个子项、悬停态和禁用态复制整套表面配置。表格、树和虚拟列表复用容器与选中项样式，不在每行、每格铺模糊。按钮、输入框、勾选控件、徽标和图标不自动创建毛玻璃层。

#### 字段边界与外观优先级

- **按能力开放。** 底色和前景用 `bg / fg`，轮廓用 `radius / border.color / border.width / shadow`。七类表面复用同一组定义。侧栏、顶栏、工具栏只在有边线、圆角或投影的实际表面接入对应字段。贴边面只改自由边。编辑器依据角色能力和预览变体隐藏无效选项并说明原因。
- **明确优先级。** 可访问性和语义状态优先，其次为实例显式设置、角色、共享组、全局设置，最后回退到组件原样。仅在确需区分时在 props 解构前记录是否显式传入。省略外观时可随主题切换默认表现，旧主题沿用既有默认。显式 `outline` 保持透明背景、可见描边和无阴影，显式 `raised` 保持有底和投影，显式 `plain` 不强加底色。Card 默认 `raised` 与显式指定必须分开验收。
- **状态独立。** 保留危险、校验错误、禁用、加载、焦点和选中状态。`hover.bg` / `active.bg` 生效时撤下遮挡它的渐变和重复亮度滤镜。边宽变动不得改变命中区。只在组件自己的状态选择器消费变量，禁止全局重写 `[aria-selected]`、`nav`、`header` 或 `svg *`。

### 3. 材质、填充和纹理可独立组合

**在「组件级样式 → 材质」先选全局默认，再改例外。** 首屏显示各角色的实际结果与来源。每个角色只有一个材质选择，点开高级设置才显示不透明度和模糊档位。修改全局保留例外，点「跟随上级」移除该层设置。「全部统一」预览差异后一次清除组与角色材质例外，并把选定类型及强度写到全局。可一步撤销，不影响填充、图标或控件。

| 使用者的选择 | 保存方式 | 绘制效果 |
| --- | --- | --- |
| 跟随上级 | 省略对应字段 | 继承组或全局。根级省略时保留原外观 |
| 沿用组件默认 | 局部显式 `native` | 退出上级材质，恢复该组件原有的背景透明度和滤镜 |
| 实色 | `solid` | 背景不透明，滤镜 `none` |
| 半透明 | `translucent` | 只改变底色的 alpha，滤镜 `none` |
| 毛玻璃 | `frosted` | 半透明底色加背景模糊，文字和图标保持清晰 |

**示例。** 以现有 Default 预设的浅色模式为例，下列差异使卡片、面板、工具栏保持实色，侧栏 92% 不透明，导航栏使用轻度毛玻璃，菜单和下拉列表使用弹层组的毛玻璃，弹窗和移动抽屉保持实色。主题文件只保存少量设置。

```json
{
  "material": "solid",
  "sidebar.material": "translucent",
  "sidebar.material.opacity": 0.92,
  "navbar.material": "frosted",
  "navbar.material.blur": "sm",
  "overlay.material": "frosted",
  "dialog.material": "solid"
}
```

#### 先继承源参数，再计算最终值

1. **稀疏配置。** 以 `material`、`material.opacity`、`material.blur` 为三种字段，按需加组或角色前缀。逐项按角色 → 弹层组（如适用）→ 全局取首个显式值。无类型时单独调参数不激活材质。没有 `inherit` 字符串。保留显式与上级同值的项，允许单独清除一个参数或整层。`native` 是退出标记，截断向上的材质取值，后代显式重选材质可重新启用。
2. **强度。** 不透明度为 0–1。模糊选 `xs/sm/md/lg`，引用当前模式的 `backdrop.blur.*`。普通表面建议缺省 88% 和 `sm`，弹层组缺省 `opacity.overlay` 和 `lg`。全局显式强度覆盖两套缺省。上例导航栏为 88% / 8px，菜单为 82% / 20px。上级选实色只关闭该级显示，保留子级可用的源参数。
3. **关键反例。** 全局 `solid`、`overlay.material.opacity = 0.6`、`popover.material = frosted` 时，弹窗为实色，菜单必须使用 60% 和弹层模糊档。禁止先把上级压成 `1 / none` 再供子级继承。实例设置在绘制点最后覆盖。
4. **最终值。** 完全不透明、模糊半径为零、非毛玻璃时关闭滤镜。只用已校验的非负有限长度，拒绝负数与百分比，建议编译上限 36px。相对长度使用受限 `min()`，Core 不读取 DOM。编辑器显示实际档位和限制原因。Line Art 选毛玻璃仍可能保持实色，允许用户调整基础刻度并预览影响范围，不擅自修改其他组件。
5. **覆盖可逆。** `solid` 必须显式输出 1 和 `none`。`native` 恢复组件原规则，允许原有无底或原有滤镜。恢复继承、切换主题、取消预览后清除不再生效的结果。

#### 复用既有表面效果

| 维度 | 配置 | 规则 |
| --- | --- | --- |
| 材质 | 三档材质和强度 | 只处理底色 alpha 与背景滤镜，不降低整个元素的 `opacity` |
| 填充 | 角色 `bg`，可选 `gradient` | 复用 v2 颜色和结构化渐变。缺省保持原底色，弹层有材质时优先使用角色底色或 `color.overlay` |
| 纹理 | 可选 `pattern` | 复用 `pattern.surface` 或 v2 的点阵、条纹、网格和噪点结构。保留图层顺序，避免重复内嵌 SVG |
| 轮廓与层次 | 圆角、边线、阴影 | 复用现有刻度和多层阴影，不与材质绑定 |

七类表面使用相同的可选填充与纹理规则。默认不铺装饰，优先引用已定义的 `gradient.surface`、`gradient.accent` 或 `pattern.surface`，允许按角色覆盖。按底色、渐变、纹理、内容的顺序绘制，实际 CSS 背景列表最上层在前。合成前用材质 alpha **替换**底色原有 alpha，避免 Glass 透明度相乘。已知完全遮挡的渐变下禁用无效模糊，不确定的组合在编辑器提示实测。装饰不参与点击，不创建新的交互节点。

**同色对照**由编辑器批量写入字段，主题不保存第二份风格名称或预设状态。纸张、玻璃、硬朗等由基础效果组合，不增加对应的运行时类型。

| 同一配色的演示 | 卡片与面板 | 悬浮弹层与弹窗 | 主按钮与次要按钮 | 图标风格 |
| --- | --- | --- | --- | --- |
| 硬朗 | 直角、粗边、无阴影 | 小圆角、硬偏移阴影 | 实心方角、浅底方角 | 直角，线宽 2 |
| 轻纸 | 中圆角、细边、面板无阴影 | 较大圆角、柔和投影 | 微圆实心、浅底细边 | 小圆角，线宽 1.8 |
| 柔和 | 大圆角、弱边、浅渐变 | 大圆角、分层投影 | 胶囊渐变、胶囊浅底 | 大圆角，线宽 1.6 |

### 4. OriaTheme 的实现边界

**契约选择。** 建议提供按需导入的 `@oriatheme/core/styles`，导出基于 v2 注册的扩展契约 `oria-styles@1`、转换函数和读取图标参数的纯函数。保持 `oria-standard@2` 为默认。每个 Runtime 仍只有一个契约。在可选的 `@oriatheme/runtime-dom/styles` 中提供 `prepareStyles`，一次准备匹配的默认主题、选中预设、契约、前缀、存储键和首屏选项。Core 保持纯数据能力。只需图标或只需组件时，用同一扩展，只填需要的键。

#### Core 与运行时

- **单次分派。** 由应用显式传入受信的扩展契约对象。`core/styles` 内部持有有限的字段描述、校验与编译步骤，复用 Core 的引用解析、颜色、渐变、图案、阴影和派生计算。普通入口不导入角色表，不向公共 `TokenType` 添加各组件类型，不接受主题 JSON 中的执行逻辑，不设计通用插件系统。`contract.ts` 当前只继承 tokens，扩展要显式保留 `cssNameStyle: "kebab"` 和 v2 全部 14 个派生规则。
- **按实际字段处理。** 契约构建时准备不可变的必填清单、顺序和查找表。按实际输入的路径查询「角色允许哪些字段」及「字段如何校验」两张小表。标准字段复用现有定义，枚举选项由扩展描述提供。校验与编辑器共用同一来源。只有打开编辑器时才按需列出全部可编辑项，换肤不遍历全部可能组合。`normalizeTheme`、克隆、导入导出均保留显式扩展键，省略的值不写回主题。
- **引用与输入。** 枚举仅接受白名单字面量。圆角选 v2 的 `xs` 到 `4xl`、`square` 或适用的 `pill`，由现有几何源解析，边宽选零或已有档位。扩展值只能引用同类型 v2 源值，禁止反向引用、指向派生路径或跨扩展串联。渐变色标和纹理内的引用也遵守此规则。检查最终值类型、上下界、循环、未知键及变量重名。空角色阴影输出 `none`。不接收任意 CSS、URL、选择器、滤镜或 SVG 字符串。
- **整份解析。** 结构校验后解析两个模式的全部有效输入，含未激活的显式参数及 `output: false` 项。校验跨模式约束和引用终值。共用内部单模式解析过程，避免 `validateTheme` 和 `resolveTheme` 互相递归。两个模式都成功才允许提交。失败保留原页面、预览和正式数据，返回字段路径。
- **CSS 输出。** 各表面只消费编译后的结果，例如 `--oria-card-material-alpha` 和 `--oria-card-material-filter`。每个生效角色最多一对，反馈共用一对 `--oria-overlay-material-*`。七类表面加反馈每模式最多 16 个材质变量，和页面实例数量无关。禁用或 `native` 的角色不输出该对变量。全局和组源配置不再作为第二条 CSS 继承链下发，避免局部退出或重置后又命中父级。支持自定义前缀的静态映射，检查冲突和循环。
- **原子应用。** `runtime.ts`、`bootstrap.ts` 和内联引导脚本统一校验契约、前缀、变量与安全值。复用同次正式提交已解析的明暗结果，避免显示与存储重复求值。每个根一次提交，有变化才更新，清理过期可选值和首屏残留。写入失败按现有 Runtime 规则恢复，存储失败单独报告并保留有效内存状态。预览不持久化。订阅只消费成功提交的视觉结果，防止过期过渡回调回写。

**另一份模式差异示例。** 下列值与完整主题合并后校验，跨模式共享字段同时写入两侧。

```json
{
  "card.radius": "xl",
  "card.shadow": { "$ref": "shadow.md" },
  "panel.radius": "square",
  "button.primary.radius": "pill",
  "button.secondary.border.color": { "$ref": "color.border" },
  "icon.corner": "rounded",
  "icon.variant": "outline",
  "icon.stroke.width": 1.8
}
```

#### 编辑器与预设

- 在 `editor-core/src/fields.ts`、`index.ts`、React/Vue 编辑器和 registry 的 `editor-layout.ts` 使用当前契约描述。旧契约保持旧布局。已有「层次与材质」继续管理基础刻度与效果资源，「组件级样式」负责选择应用位置。明确显示调整来源、实际值和例外数量。
- 首版提供统一设置、单独调整、恢复继承、重置。几何与图标三项跨模式共享，颜色、阴影、材质、渐变和纹理按模式保存。操作前标明影响范围，可同步另一模式。同步用该模式的语义引用或对应配方，避免复制浅色常量。一次批量设置和移除字段，一次预览，一步撤销，保留两侧原先未设置的键状态。`reset` 仍回到基线。高级锁定、历史面板和独立材质预设管理暂缓。
- 拖动每帧只提交最新有效值，直接替换预览，不先清空。验证保存、取消、冲突与 `preservePreview`。诊断实际前景、悬停/按下、焦点及表面叠色。渐变多点采样，复杂背景不能确定时标记需人工复核。预览可由应用注入真实组件和图标，默认使用轻量示意。Core 和 Editor Core 不访问 DOM 或框架，Editor Core 不访问 Storage，框架层复用既有状态机。
- `@oriatheme/presets/styles/<slug>` 复用单份原预设与少量风格差异。先做三套同色演示，再审查 44 套预设的明暗表现。原预设导出保持不变。更新 React/Vue 和共享 registry 模板、文件哈希、兼容范围、CLI 副本及中英文指南，保持 manifest v1 和已有路径。网站保持 private，待发布后通过正式公开入口消费。

### 5. OriaUI 接入与隔离

**页面无需重复声明变量。** OriaUI 以静态 CSS 消费公开结果。建议只为支持的表面增加同名可选 `material` 属性。下面的三个例子分别表示跟随、单个实色例外和退出材质。`trigger` 仅负责打开，材质由弹窗表面消费。

```tsx
import { Card, Dialog } from "oria-ui"

export function SettingsPage() {
  return (
    <>
      <Card title="概览">跟随主题</Card>
      <Card title="账单" material="solid">这张卡片保持实色</Card>
      <Dialog trigger="查看" title="详情" material="native">保留原材质</Dialog>
    </>
  )
}
```

- **实例。** 未传时使用最近主题的角色结果。显式 `solid / translucent / frosted / native` 是完整的本地材质预设，采用组件库自带参数或当前基础刻度，不反推已编译的主题源值。通过绘制节点自身的 `data-material` 和静态规则生效，禁止将实例值写到可继承的公开角色变量上。独立使用 OriaUI 时同样可用。
- **作用域。** 普通外框的局部 CSS 覆盖允许继承。独立主题根通过静态、低优先级的重置表隔离**所有可选输出**，包括颜色、圆角、渐变、纹理、图标和材质。覆盖层必须高于重置层。Document、ShadowRoot 与独立预览都要支持。基础别名在边界重算或在使用点读取。保留现有公开的 `--ou-*` 覆盖，禁止循环赋值。自建表面按相同规则接入。
- **Portal。** Dialog、Popover 等触发器把实例设置传给真实 Popup。增加可选的容器入口，应用级可一次提供目标容器，特殊实例可覆盖，现有项目默认挂载方式不变。子菜单沿用父弹层的挂载范围，避免触发器在局部主题、弹层却落入另一个根。只传容器引用，不复制变量、不新增主题订阅。
- **已有样式。** 在基础样式层按 `data-oria`、`data-part`、`data-appearance` 消费，保留 `var(--oria-card-radius, var(--ou-panel-radius))` 一类使用点回退。`dark.css` 不覆盖已指定的角色阴影。图鉴 `SiteHeader.tsx` 和 `src/theme.css` 在 Runtime 管理的根上停用第二套主题写入。`--oria-color-input` 的既有用途保持，新增 `input.bg` 和 `input.border.color` 分别接到外框底色和边线。

#### 实际绘制检查表

| 区域 | 必改点和删除范围 |
| --- | --- |
| 侧栏、顶栏、工具栏 | `sidebar.css`、`app-bar.css`、`toolbar.css`、`toolbar-floating.css`。AppBar 的 `::before` 背景与 `::after` 胶囊择一。保留显式 `blur-fade` 既有 CSS 或 SVG 路径，主题不得叠加滤镜或启动额外监听。悬浮工具栏只在 `[data-toolbar-frame]` 绘制 |
| 菜单与选择器 | `overlays.css`、`anchored.css`、`menu-overlays.css`、`picker-shape.css`、`select-details.css`、`color-wheel.css`、`color-surface.css`。`.ou-anchor` 负责背景与箭头，内部 surface 负责滚动。合并色轮独立模糊与内外双重底色。`popup-motion.ts` 在已有测量阶段复用实际圆角，避免主题方角仍按固定圆角裁切 |
| 模态与反馈 | `modal-panels.tsx`、`modal-panels.css`、`toast.css`。窗口与遮罩分别控制，默认只模糊其中一个。保留移动抽屉拖拽、焦点归还、通知语义和 Tooltip 箭头 |
| 控件和选择 | `control-sizes.css`、`field-frames.css`、`form-controls.css`、`validation.css`、`switch.css`、`variants.css`、`shot-tabs.css`。只在真实外壳或选中背景上着色，移除冲突的重复亮度处理，不改变原有行为 |
| 内置图标 | 保留 `startIcon`、`endIcon` 和实例插槽。首期只给关闭、展开、选中三个语义位置增加可选映射。宿主注入需要的图标，未传保留原实现与可访问名称，单独测量默认图标是否重复打包 |

#### 绘制成本与降级

- 旧主题不新增滤镜。官方预设以实色为主，优先在顶栏或小面积弹层演示毛玻璃。允许显式全局开启，编辑器提示大面板、长列表与重叠背景的成本，提供单个角色改实色的快捷操作。
- 每个实际表面绘制一次。避免复制背景、常驻 `will-change`、额外 DOM、逐帧改变模糊半径、扫描可见元素、按滚动或布局测量动态降级。独立嵌套表面仍各自可调。
- 使用静态能力检测。相对颜色不可用、所需滤镜不支持、用户要求减少透明度或应用主动开启实色降级时，使用可读的不透明底色并关闭材质滤镜。强制颜色模式采用系统色。`transparent` 或 `currentColor` 无法作为独立底色时回退到可解析的表面色。降级不改变存储设置。

### 6. OriaIcon 按需联动

图标区只显示「风格」「类型」「线宽」。**风格只有直角 `sharp`、小圆角 `soft`、大圆角 `rounded`**。不加独立「转角」、线帽或连接方式。类型为线形 `outline`、填充 `solid`、彩色 `color`。线宽沿用 24 单位网格、0.5–3、编辑步长 0.1，SDK 常规默认 1.8 和 `soft`。尺寸随组件，主色跟随 `currentColor`。卡片的 24px 圆角不会推算成图标风格，只有选择组合外观时才一起赋值。

| 图标用法 | 自动跟随范围 |
| --- | --- |
| 原始单图直接导入 | 继承 `currentColor` 的部分随文字变色，几何仍由原参数控制 |
| `themed` 包装固定类型入口，如 `@oriaicon/react/outline/folder` | 风格和线宽，类型保持固定 |
| `themed` 包装通用入口，如 `@oriaicon/react/folder` | 风格、线宽、线形 / 填充 / 彩色类型 |
| 已导出的静态 SVG、外部图片、其他图标库 | 无自动换形。保留原素材及插槽 |

**应用只连接一次。** 下例复用第 1 节的 `config`，把 `AppIcons` 放在 `OriaThemeProvider` 内，集中导出需要联动的图标。业务页面继续使用 `<Button startIcon={<FolderIcon />}>打开</Button>`。这段代码位于宿主应用或其示例中，任何一个库都不需要导入另外两个库。

```tsx
import type { ReactNode } from "react"
import type { ThemeSnapshot } from "@oriatheme/runtime-dom"
import { useThemeSnapshot } from "@oriatheme/react"
import { readIconStyle, equalIconStyle } from "@oriatheme/core/styles"
import { IconStyleProvider, themed } from "@oriaicon/react/theme"
import { FolderIcon as Folder } from "@oriaicon/react/folder"
import { config } from "./theme-config"

export const FolderIcon = themed(Folder)
const selectIcons = (snapshot: ThemeSnapshot) =>
  readIconStyle(snapshot.resolvedTheme, config.variablePrefix)

export function AppIcons({ children }: { children: ReactNode }) {
  const value = useThemeSnapshot(selectIcons, equalIconStyle)
  return <IconStyleProvider value={value}>{children}</IconStyleProvider>
}
```

- 在 `scripts/package-icons.mjs` 和对应模板提供可选 `/theme` 入口。使用已有预编译数据，单图入口不导入 Provider、全库索引、路径解析器或动效。CLI、工作台、ZIP 继续按需输出。保留旧收藏、链接、显式描边参数、品牌固定色、角标裁切、ref、局部 ID、动效状态和无障碍名称。
- 每个主题根至多增加一个 Runtime 订阅。按配置前缀从成功提交的 `resolvedTheme.variables` 读取三项，含实时预览与取消。相等时保持引用。先按入口能力过滤，再按实例、局部设置、主题和包默认值取值。纯换色不重绘几何，类型变化不重绘固定类型的图形。禁止逐图订阅、读取计算样式或监听 DOM。
- Vue 使用现有快照和 `provide/inject` 共享浅引用。原生 JS 只登记主动接入且仍挂载的图标，支持解绑和销毁。无 OriaTheme 时直接传普通样式对象。服务端与首次水合用相同参数，客户端偏好在就绪后同步。检查快速切换和 View Transition 前后帧。

### 7. 交付顺序与兼容

1. **先定边界。** 批准后先更新受影响的当前规范、[架构边界](../architecture/overview.md) 和持久决策 ADR。记录三库基线、测试输入和依赖图。约定相同的 CSS 名称与样例输出，不引入跨库运行时依赖。
2. **先贯通再推广。** 用一张嵌套卡片、一个导航栏、菜单和弹窗、主次按钮、固定和通用文件夹图标，走通旧主题、独立运行、同根联动、局部退出、预览和恢复。通过兼容与体积门槛后，按第 2 节映射补齐表面、反馈、表单和选中态，最后扩展预设与两套编辑器。三库可独立构建、回滚和发布。
3. **数据迁移。** 保留 `ThemeDefinition.schemaVersion: 1`、存储 v1、旧键 `oria-theme` 及其快照。扩展配置默认独立键 `oria-theme:styles`，不同实例可指定不同键。显式导入时校验并复制 v2 主题，保留标识、名称、元数据、明暗值和有效偏好，处理 ID 冲突并重建快照。v1 先走既有迁移，保留警告及 `requiresReview`。全批成功才切换，失败保留来源和原目标。旧客户端不读写新键。降级导出先列出将丢弃的字段，明确选择后生成新副本并用 v2 重新校验和解析两种模式，失败不导出。`resolvedMode`、派生值和预览不进入用户偏好。
4. **交付。** 按[发布要求](../engineering/packaging.md)为变更的公开包编写 Changeset，单独评估 registry 版本。新增可选导出走兼容发布，若公共类型令既有消费者编译失败，先隔离类型或执行破坏性版本策略并提供迁移说明。保留所有旧入口和已记录变量，无计划弃用。检查 ESM、类型声明、source map、`sideEffects` 和干净消费者。先验证打包产物，再独立发布各库，最后切换示例和网站。本方案不授权发布。

## Alternatives, risks, and rollback/deletion

| 备选或风险 | 取舍与处理 |
| --- | --- |
| v2 原地增加键，或全量改名 | 已发布的读取方会拒绝未知字段。保持旧标准、入口和变量，扩展显式启用，保留旧数据 |
| 按组件逐个造 Token 或增加材料类型 | 共享绘制角色与有限字段。主题编辑器按需展示，同一输入只维护一处。无真实差异的组件不增加公开路径 |
| 给所有组件订阅主题，或每个图标注册全局事件 | 外观直接消费 CSS，几何按根连接。禁止引入通用插件管理器、实时 DOM 扫描或全量图标注册表 |
| 大面积玻璃影响滚动 | 测量实际绘制、合成和掉帧。未达标时先减少重复绘制、降低预设半径或缩小模糊范围，复测后再推广 |
| 回滚与删除 | 先移除可选图标连接与映射，再切回原预设、契约与存储键。保留扩展数据供再次启用。未发布的试验入口、重复别名、临时兼容分支和无效夹具一并删除。已发布变更按兼容策略处理 |

## Validation

**七种组合**均用实际消费端验证依赖和渲染。以下是验收目标，尚未执行。

| 安装组合 | 必须观察到的结果 |
| --- | --- |
| Theme | 普通 HTML 可消费变量，校验、保存、导入、撤销和首屏恢复正常 |
| UI | 无主题时默认明暗、键盘、焦点和现有覆盖不变 |
| Icon | 原单图、固定类型、三档风格、线宽和本地默认值独立可用 |
| Theme + UI | 同一作用域切换即生效，组件无新增 JS 订阅，嵌套和弹层无串色 |
| Theme + Icon | 无 UI，单连接支持预览、取消、手动覆盖、类型锁定和销毁 |
| UI + Icon | 无 Theme，插槽、局部设置和 `currentColor` 生效 |
| 三库 | 只改一次主题，验证表面、按钮、图标及预览恢复。分别移除可选连接后，其余组合仍能工作 |

**功能验收。** 先使用同色对照检查差异，再覆盖 44 套预设 × 明暗模式。不能只检查变量存在，需同时检查真实组件计算样式、截图、键盘和焦点。

| 场景 | 通过条件 |
| --- | --- |
| 继承和退出 | 第 3 节示例同屏展示七类表面。改全局时保留例外，显式同值也保留。验证 60% 反例、单项恢复、`native`、全部统一、撤销、两模式同步与重新导入 |
| 表面组合 | Glass 不重复降低 alpha，Line Art / Line Blaze 的零半径无残留模糊。验证渐变与纹理顺序、深浅图片背景、强制颜色、减少透明度、减少动效与滤镜缺失 |
| 浮层覆盖 | 保持菜单和子菜单打开时切换实色 → 毛玻璃 → 旧主题。检查日期、时间、树、色轮、移动 Sheet / Drawer、Toast 和 Tooltip 的背景、语义色、箭头和焦点 |
| 局部范围 | 外层含卡片颜色、圆角、材质、图标覆盖，内层独立根用空扩展或旧 v2，不得串色或串样式。卡片内嵌同类卡片，只有外卡设实色。两个 Dialog 只改一个。覆盖 Portal、ShadowRoot、自定义前缀和首屏水合 |
| 控件 | 主题默认与显式外观分别验证。次要按钮各状态无阴影，输入组合框只有一套边框，半选、错误、禁用、Tabs、导航和列表选中态清晰 |
| 完整性 | 未输出字段自引用、越界引用、反向引用、错误类型、负模糊、百分比、恶意字符串和损坏快照均被拒绝。另测不透明度 0/1、半径上限、存储失败、跨标签适配器、快速预览和降级副本 |
| 图标 | 三档风格 × 三类型 × 线宽 0.5/1.8/2.3/2.4/3，含固定入口、角标、动效、局部覆盖、SSR 与卸载 |

**性能门槛均为待验证目标。** 固定设备、浏览器、锁文件、生产构建和压缩工具，先测旧版，再对比扩展未启用、空扩展、单个覆盖、完整预设。分别报告总代价与增量，单列存量超限。

- **空扩展。** 对照原版 44 套预设的 88 个模式，未配置时 CSS 变量名和值逐一相同，新增材质变量为零。单独测纯解析，不混入浏览器绘制。记录每次访问的扩展字段数与排序次数，空扩展不遍历候选字段，契约创建后不重复排序整张定义表。与现有 v2 同机交替运行，预热后每组至少 20 轮，空扩展单次解析中位耗时增幅目标 ≤ 5%。
- 未启用时不引入角色表、样式预设、图标适配器、第三方运行时依赖或无关预设。按 minify 后 gzip 计，基础 Core 通用改动 ≤ 1 KiB，按需扩展 ≤ 5 KiB，每框架图标连接 ≤ 1.5 KiB，OriaUI 新增 CSS 合计 ≤ 3 KiB，含变量回退和作用域重置。框架、图标和编辑器资源单列。
- 保留 OriaUI 既有 Button < 8 KiB、InteractiveDocument < 6 KiB、RichComposer < 24 KiB、UIRenderer < 9 KiB 门槛。OriaIcon 固定 Heart 和十图样本沿用原预算。`docs/stroke-style-plan.md` 记录过十图超限，先复测并分别报告存量和增量，不放宽预算或将失败记为通过。
- **切换。** 0 / 50 个自定义主题、100 / 1,000 个组件和 100 个图标，分别测初始化、纯换色、材质、图标三项、拖动预览和恢复。冷启动单列，预热后每项至少 100 次，记录同步 JS、样式计算、布局、绘制和下一帧的 p50 / p95。原路径 p95 回退不超过基线的 5% 与 0.5 ms 中较大者。100 个组件和 100 个普通图标热切换同步 JS p95 目标 ≤ 4 ms。
- **工作量。** 材质无新增组件订阅和滚动监听。仅换颜色或材质时，图标几何绘制调用增量为零。每根新增 Runtime 订阅至多一个，拖动每帧最多一次提交。对比 1 和 1,000 个实例的输出规模、卸载后的订阅和缓存残留。
- **滚动。** 分别测原样、实色、半透明、局部与全局毛玻璃。固定 60 Hz 桌面和移动设备，在千卡片列表、吸顶栏、全高侧栏、大弹窗与多级菜单中各滚动 10 秒，预热后至少三轮。记录可见面积、绘制和合成时间、帧间隔。默认预设及局部效果目标为 p95 ≤ 18 ms，超过 33.3 ms 的帧占比 < 1%。全局重叠模糊单列结果，禁止根据 JS 耗时推断稳定帧率。

| 仓库 | 实施后执行的检查 |
| --- | --- |
| OriaTheme | `pnpm build`、`pnpm typecheck`、`pnpm lint`、`pnpm test`、`pnpm build:registry`、`pnpm changeset status`、`git diff --check`，补充打包产物的四种包管理器及 React/Vue/Next 消费测试。网站更新后执行 `pnpm build:site`。 |
| OriaUI | `npm run build`、`npm test -- tests/bundle.spec.ts tests/bundle-isolation.spec.ts tests/consumer-types.spec.ts tests/gallery-build.spec.ts`、`npm test -- tests/component/{surface-theme,action-appearance,popup-appearance,naming-square,panel-slots,mount-loading}.spec.ts tests/accessibility.spec.ts`、`npm test -- tests/component/{sidebar-styles,property-panel,app-bar,app-bar-slots,navigation-variants,navigation-popup-square,toolbar,toolbar-floating,toolbar-position,modal-panels}.spec.ts`。追加 `npm test -- tests/component/{field-frames,field-options,choice-contract,switch-motion,selection-motion,control-options,picker-shapes,date-popup-square,color-popup-square,toast-scenarios}.spec.ts`。新增材质矩阵并补测 WebKit，启动 4173 预览服务后运行 `npm run test:themes -- ../OriaTheme` 并增加真实 Runtime 切换测试。 |
| OriaIcon | `node --test tests/corner-style.test.js tests/stroke-style.test.js tests/workbench-settings.test.js tests/component-sdk.test.js`、`npm test`、`npm run verify:strokes`、`npm run verify:m1`、`npm run verify:m2`。涉及动效时追加 `npm run verify:60hz`。 |

## Result

Draft，待确认后再实施。当前交付为设计、兼容策略和验收计划。已核对三库源码、文档结构、5 个链接、2 段 JSON、4 段 TSX 语法、31 个 OriaUI 测试路径及现有 44 套预设的明暗参数。内存中推演了 9 组配置在七类表面与反馈组件上的结果，仅验证方案一致性。三库功能实现、构建、浏览器回归、包体积和性能验收、发布均未执行。批准后在此补充实际结果、风险和回滚证据。
