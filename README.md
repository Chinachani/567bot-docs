# 567Bot 开发者指南

V2 开发预览。一个插件声明一份消息，由宿主根据已验证的账号、会话和平台能力选择呈现方式。协议当前可用于可信开发样例。暂未提供面向公众的安装包。

## 先选择开发入口

| 工作 | 入口 | 返回值 |
| --- | --- | --- |
| 实现业务命令 | `567bot-sdk` 的 Python `Plugin`、Go `Plugin` 或 TypeScript `servePlugin` | 按顺序排列的标题、正文、卡片、列表、表格和按钮 |
| 开发其他语言的插件 | `567bot-protocol/bot567/v2/runtime.proto` 的 `Plugin` 服务 | `Handshake` 描述授权范围，`Handle` 返回结构化消息 |
| 实现适配器 | `567bot-adapters/onebot11` 与 `Adapter` 服务，Python `Adapter.serve`、Go `NewAdapter` 或 TypeScript `serveAccountAdapter` | 经过账号校验的事件，以及明确区分成功、拒绝和未知的交付回执 |

## 用独立进程接入平台

当前外接入口是 OneBot V11。实现其他平台还需要宿主提供对应的账号类型、身份校验、能力和渲染方式。插件只声明结构化消息，平台登录与发送由可信适配器负责。两种服务分别使用私有目录内的独立 Unix Socket。

1. 先验证平台返回的机器人身份。每次连接都分配全新的 `connection_id`，将一个 `Watch` 订阅绑定到一个机器人。使用 `bot567-watch` 分别协商 `account.link.v1`、`message.image_reply`、`message.image_input.v1` 和 `message.media_stream`。未协商回发时跳过整条带图指令。
2. 收到 `Send` 时核对账号、连接、场景、会话及话题。文本与原图引用只能二选一。图片引用只允许在原会话短期使用一次，禁止向插件传递平台文件标识。
3. 只有已协商并在事件上标记 `media_stream` 时才接收 `SendMedia`。先核对路由和文件头，逐块校验长度、SHA-256 和流结束状态，最后再次核对原订阅与连接。Python 的 `send_media` 和 Go 的 `SendMedia` 回调可在返回前读取已经校验的媒体流，TypeScript 的 `sendMedia` 回调取得完整缓冲区。
4. 只用原连接发送。断线、取消和撤权应阻止尚未发出的请求。已经发出但平台未确认时保留 `UNKNOWN`，上传成功也需要单独核对消息回执。用重复事件、旧连接和错误摘要测试这条路径。

Go 开发者可用 `NewAdapter(AdapterConfig{...})` 绑定一个账号，提供 `Watch`、`Authorize`、`Send` 三个回调，再按需启用 `SendMedia` 和 `ReadImage`。调用 `a.Serve(ctx, path)` 启动。读取和回发原图独立授权，各限一次。适配器必须响应取消并检查原连接。已有完整 `pb.AdapterServer` 的程序可继续调用 `ServeAdapter`。

TypeScript 使用 `serveAccountAdapter(path, { platform, botId, watch, authorize, send, sendMedia, readImage }, signal)`，最后两项回调可省略。`watch` 逐条等待 `emit`，断线时提交独立的 `LINK_OFFLINE`。已有 `serveAdapter` 底层实现仍需自行管理连接和授权。

三种语言的单账号入口均将图片引用绑定到原连接、会话及话题，保留 15 秒，每账号最多 256 条。重复引用、同会话重复附图事件和超额事件整条跳过。读图还需匹配原事件和发送人。授权回调在读图时收到原事件编号，在回发时收到独立的交付编号。回发不依赖读图能力，某项操作已认领后，即使执行失败也不能重放该操作。

示例见 SDK 仓库的 `go/examples/adapter/main.go`、`python/examples/adapter.py` 和 `typescript/test/worker.ts`。三个样例均使用合成事件，真实平台需另行验证登录、投递与回调。

## 把菜单从平台标记迁到 V2

先判断点击后需要发生什么。需要核对和编辑整条命令时用 `Cell.prefill`，保留尾空格。希望查看详情、翻页或等用户补一段文字时用 `Cell.action`。已有业务处理器继续用 `Button.handler`，例如已获准的 `help`。

| 语义 | QQ 官方请求 | Telegram 请求 | OneBot V11 |
| --- | --- | --- | --- |
| 卡片 | 标题和逐行字段 | 富消息可展开或收起，普通消息完整展开 | 展开标题、正文与字段 |
| 列表 | 顺序编号或项目符号，可填入 | 富消息行内按钮，兼容模式使用内联键盘 | 分行显示条目和指令 |
| 结构化表格 | Markdown 表格 | 富消息 HTML 表格 | 逐行列名和值 |
| `action` 直接打开 | 原生键盘走回调并另发回复，正文中填入指令 | 点选后刷新原卡，预览可另发 | 展示完整指令 |
| `action` 补参数 | 填入带尾空格的可见指令，由用户编辑并发送 | 选择后定向提示，本人引用回复 | 展示指令前缀 |
| `prefill` 自行编辑 | 在格内填入草稿 | 复制草稿，核对后发送 | 展示完整指令 |
| 点选操作 | 指定发起人的回调 | 短引用回调，保留聊天话题 | 本人引用原菜单回复 `#1` |
| 回发本条图片 | 原会话上传，拿到 `file_info` 后被动回复 | `sendPhoto` 复用同机器人照片 ID，保留话题 | 原连接发送一个 `image` 数组段 |
| 附图制作 | 指令和图片同发 | 在照片说明中写指令 | 命令后附图，须启用专用缓存并协商读图 |
| 生成媒体 | 小图直传，其他媒体分片上传后合并，回复原会话 | multipart `sendPhoto`、`sendVideo` 或 `sendDocument` | `SendMedia` 校验后发送 `image` 或 `video` 数组段 |
| 原生图册 | 官方图片素材、Markdown 图注和键盘同发，翻页另发 | 照片配内联键盘，翻页更新原图 | 文字列表，可按额度另看普通样图 |

需要卡片或列表时，在握手中声明 `message.card` 或 `message.list`。卡片的折叠属性只用于节省屏幕空间，所有接收者仍能查看内容。列表序号用于阅读，只有单独声明的按钮才可执行操作。请勿将密钥等私有信息放入折叠卡片。

要给卡片配图，在支持 `message.card_resource.v1` 的宿主上给 `Card.resource_key` 填一个与管理员约定的名字，例如 `intro`。由管理员在对应机器人和插件下配置图片及可选跳转链接。插件不需要接触地址或素材凭据。正文须能独立阅读，避免写成“详情见图”。未配置资源、平台不支持或用户选择纯文本时，仍能看到核心信息。

要提供只能二选一的按钮，先检查 `message.button_options.v1`。例如给“领取”和“放弃”设置相同的 `choice_group=1`，“帮助”保留默认值 0。选择后，跨页的同组操作也会失效，“帮助”仍可用。若宿主缺少这项能力，隐藏二选一入口。`confirm_prompt` 可加一句短提示。QQ 可显示原生确认框，其他端以文字提示，授权、余额检查和重复提交保护仍由服务端负责。

QQ 已验证本地签名 Webhook 和测试账号接入，Telegram 测试账号已通过代理长轮询。原卡编辑、关闭和定向输入已用模拟 Bot API 验证，真实客户端显示仍需验收。OneBot 已验证模拟 WebSocket 往返。用户提供的普通文本不得被解析为额外操作或平台标记。

QQ 的群成员和私聊用户分别来自 `member_openid` 和 `user_openid`。插件应结合平台、机器人和会话场景识别用户。宿主负责识别命令和校验回调。表格中填入内容或显示文本超过 100 个字符时改为显示完整文字。回调只供发起人在原会话使用，过期后请重开菜单。插件无需自行接收或应答平台回调，也不应读取平台密钥。

### 给表格或列表加原生操作

在 `Hello.features` 中检查 `message.cell_action.v1`。插件依赖这项能力才能运行时，加入 `required_features`。兼容旧宿主时，缺少该能力就用 `prefill` 或文字。`message.text_only.v1` 表示当前账号强制纯文本，提示用户直接发送命令。插件不需要持有令牌、生成回调令牌或指定消息 ID。

```python
from bot567 import action, message, table

# 假设本插件已注册 /menu，并在握手中确认了上述能力。
def tools():
    return message(table(["功能", "说明"], [
        [action("查看版本", "/menu version"), "在原卡查看"],
        [action("回显文字", "/menu echo", prompt="回复想要回显的文字"), "本人回复一次"],
        [action("生成色卡", "/menu export", separate_reply=True), "另发 PNG"],
    ]))
```

同一单元格只用一种交互。`action` 的命令必须属于本插件，不带尾空格。Telegram 每页最多 24 个命令动作。Go 用 `Action` 和 `ActionOptions`，TypeScript 用 `action` 和 `separateReply`。参见 [Python、Go、TypeScript 示例](../567bot-sdk/README.md#列表项与表格单元格的命令动作)。发送图片仍需 `message.media.send` 和匹配的 `event.media_limits`。

Telegram 在多列表格内保留行内操作。上例中的「查看版本」和「生成色卡」直接生效，点「回显文字」打开定向回复框。`prefill` 保留为待核对的复制草稿。

需要独立的底部按钮时，另加一块全部由 `action` 组成的单列表格或无序列表。Telegram 把它们放进 `reply_markup.inline_keyboard`，「关闭菜单」单独占最后一行。兼容模式还会把正文中的可点击项放在这组按钮上方。

QQ 将符合按钮限制的整块动作放到原生键盘。没有 `prompt` 的「下一页」「样图总览」等按钮经宿主校验后执行。带 `prompt` 的「搜索表情」「跳页」等按钮只把命令和一个尾空格填进输入框（`enter=false`）。用户可以看到并修改全部参数，发送后宿主按新命令重新鉴权。填入内容应使用公开信息，按钮 ID 不能代替发送。

Meme 的 Telegram 文字列表把制作和详情放在同一行。点文字模板名后引用提示回复内容，点「详情」查看用法。附图模板点名称查看用法，点「预览」看样图。下面用同一条兼容命令处理入场券的两种操作，编号只用于内部路由。

```python
from bot567 import action, message, table

def templates():
    return message(table(["模板", "素材", "操作"], [
        [action("入场券", "/meme #303", prompt="请回复标题，可用｜补充副标题。"),
         "1–2 段文字", action("详情", "/meme #303")],
    ]), table(["操作"], [
        [action("搜索表情", "/meme search", prompt="请回复关键词")],
        [action("样图总览", "/meme preview", separate_reply=True)],
    ]))
```

收到回调后宿主先核对账号、发起人、会话、话题、原消息、有效期和插件归属。插件收到 `Event.text`。Telegram 的普通浏览操作通过 `editMessageText` 原位更新内容和按钮，旧按钮失效。宿主对长表格的自动翻页复用快照，插件自己提供的「下一页」则会重新调用插件。Telegram 的「关闭菜单」只删除当前机器人的这条菜单。

`prompt` 和 `separate_reply` 互斥。前者让 Telegram 显示定向回复框。用户引用该提示回复单行文字后，宿主将命令、一个空格和去除首尾空白的回复拼成一次命令，结果另发。普通发言、他人回复、旧提示、图片和以 `/` 开头的指令均不能补参数。示例中回复 `你好`，插件收到 `/menu echo 你好`。账号绑定、私人快捷指令、付款和资产变更应保留独立的用户确认与服务端校验。此入口不允许提交 `private_update`。

含命令动作的菜单只在当前进程内有效，最多 5 分钟，翻页不续期。重启、撤权或更换插件后重新打开菜单。按钮应答只表示已收到点击，操作结果以回执为准。超时或回执不明确时宿主不会自动重发。

在 QQ 的本次命令中，插件可以通过签名权限 `event.context.read` 和握手能力 `event.context.v1` 申请 `message_context`。它只包含可选的昵称、群名片、角色、头像存在标记、消息和卡片类型、单独提及的成员与附件摘要。没有该字段时按普通命令处理。无法从中取得附件地址、跨应用标识或鉴权令牌。请勿用角色提示代替权限校验。插件可单独请求 `quote_source`，由宿主引用当前指令，无法引用时正常回复。

QQ 和 Telegram 还可以按账号选择纯文本模式。卡片全部展开，表格逐行保留列名和值，填入项给出完整指令。操作按钮改为本人限时可执行一次的 `/pick 短码 序号`，也可引用原菜单回复 `#序号`。宿主保留 `/pick` 及其大小写变体。插件只收到已授权的处理器名称。请勿在插件中解析短码或调用其他插件的处理器。OneBot 只支持引用原菜单选择。

## 给图片加按钮和引用回复

Meme 0.14.0 在 QQ 官方和 Telegram 上优先用 `/meme` 打开原生图册。每页三列、最多九款，模板按钮与拼图从左到右、从上到下对应。图册、样图总览、文字列表和详情按名称展示，隐藏模板编号。页码仍然可见。

| 操作 | QQ 官方 | Telegram |
| --- | --- | --- |
| 点文字模板 | 输入框优先填入模板名，例如 `/meme 入场券 `，名称有歧义时使用模板键。补齐内容后手动发送 | 引用定向提示回复文字，可用 `｜` 分段 |
| 点附图模板 | 补齐命令并在同一条消息附图 | 另发用法，指令写在照片说明中 |
| 翻页和搜索 | 上一页、下一页用新的被动回复，搜索填入 `/meme search ` | `editMessageMedia` 替换原图和键盘，搜索时引用提示回复关键词 |
| 查看文字和预览 | 「文字列表」打开同页列表，点「样图总览」另收普通图片 | 「文字列表」另发同页列表，预览保留原卡 |
| 生成成品 | 普通图片 | 文字成品支持引用改字或「同款再做」，附图成品为普通图片 |

可直接发送 `/meme gallery 2` 打开第二页图册，`/meme list 2` 打开文字列表，`/meme search 语录` 搜索。`/meme 预览 2` 查看整页，`/meme 预览 入场券` 查看单张。旧指令 `/meme #303`、`/meme 预览 #303`、`/meme #303 周末快乐 即刻生效` 仍分别用于详情、预览和制作。多段文字也可用 `|` 或 `｜` 分隔，保留段内空格。

### 内置样图和回退

构建镜像时，插件为普通目录和附图目录生成固定单张样图、整页总览和交互图册。内置图片使用固定示例，按插件版本和摘要校验。整页还要匹配模板顺序、页码、总页数及用途。按钮由宿主每次重新绑定。基础镜像普通目录为 9 款 1 页，附图目录为 27 款 3 页。扩展镜像分别为 40 款 5 页和 132 款 15 页。

- **权限与能力**　基础清单申请 `event.command`、`message.reply` 和 `message.media.send`。附图目录另需 `message.image.read` 和本次 `image_input`。纯文本模式、缺少图片动作能力或没有 PNG 额度时，Meme 返回文字列表。普通预览按当次媒体额度发送。
- **图册缺页**　QQ 只把完整匹配的内置图册作为官方图片素材。没有对应内置页时，插件直接返回同页文字列表。Telegram 可为自定义模板组合按需拼图，生成失败或超出额度时回到文字列表。
- **QQ 上传失败**　宿主申请素材上传、向受限 COS 地址上传并校验 ETag、完成上传后，将图片和键盘放进同一条 Markdown。上传被拒或回执未知时，可在发送前改用原图注和键盘。`Receipt.upload` 保留上传结果，`Receipt.status` 表示这条消息的送达结果。上传不重试，消息结果未知时不补发。点击预览可用 `event_id` 回复生成媒体，原图 URL 回发仍限 `msg_id`。

### 为成品设置引用回复

先在 `Hello.features` 中确认 `message.media_stream`、`message.cell_action.v1` 和 `message.photo_actions.v1`，再检查本次 `Event.photo_actions` 和媒体额度。QQ 图册的 `reply_action` 必须为 0。以下示例假设插件已注册 `/meme`，`png` 是文字成品，只在 Telegram 上添加重做动作。

```python
from bot567 import Media, action, message, paragraph, photo_actions

def result(event, features, png):
    if not any(item.mime == "image/png" and 0 < len(png) <= item.max_bytes
               for item in event.media_limits):
        return message(paragraph("本次无法发送图片，请稍后重试。"))
    controls = None
    required = {"message.media_stream", "message.cell_action.v1", "message.photo_actions.v1"}
    if event.account.platform == "telegram" and required <= set(features) and event.photo_actions:
        controls = photo_actions([[
            action("同款再做", "/meme #303", prompt="回复标题，可用｜补充副标题"),
            action("换模板", "/meme", separate_reply=True),
        ]], caption="引用这张图回复新文字，即可再做一次同款。", reply_action=1)
    return Media.from_bytes("meme.png", "image/png", png, actions=controls)
```

- 两端图册都可省略 `reply_action`，默认 0。Telegram 图册留一行和一个动作给「关闭菜单」，另发文字列表或独立消息用 `separate_reply=True`。模板提示用过后可重新点，旧提示随之失效。
- 仅 Telegram 成品使用正数 `reply_action`，从 1 开始按行计数，必须指向带 `prompt` 的动作。示例中引用图片回复 `晚风｜周五`，插件收到 `/meme #303 晚风｜周五`。点击「同款再做」会把这次机会转到新的定向提示。宿主保留成品，后续图片另发。
- 图卡支持 PNG/JPEG，图注限单行 128 字。每行 1–4 个动作，合计最多 24 个。QQ 最多 5 行，标签限 10 字，填入指令含尾空格限 100 字。Telegram 最多 8 行，标签限 32 字。回调限原发起人、会话和话题，默认 300 秒有效，导航和连续改字沿用原截止时间。详见[三种 SDK 的写法](../567bot-sdk/README.md#发送带动作的图片)。

## 用当前指令的附图制作图片

在签名清单中申请 `message.image.read`，握手声明 `message.image_input.v1`。用户在 QQ 把一张普通图片和指令一起发送，在 Telegram 的照片说明里写指令，或在 OneBot 的命令文字后附一张普通图片。只取本次命令的缩略图。要发送制作结果，还需独立申请 `message.media.send`，声明 `message.media_stream` 并遵守 `event.media_limits`。

Python 用 `read_image_input(event)`，Go 用 `ReadImageInput(event)`，TypeScript 用 `readImageInput(event)`。先判断返回对象是否存在，缺省时隐藏附图模板。对象存在时，先检查 `unavailable` 并提示读取失败。其余情况下，`jpeg` 为空表示未附图，可显示填写说明。收到的 JPEG 最大 32 KiB，最长边 320 像素。请按本次请求处理，不记录图片内容，也不要把它放进公共样图缓存。

OneBot 默认关闭读图。管理员需为适配器配置 `-image-cache`，指定该账号专用的同机目录。`get_image` 须返回目录内同名文件的绝对路径。宿主与适配器协商 `message.image_reply` 和 `message.image_input.v1` 后，按事件检查 `Incoming.image_read`。插件只需根据本次 `Event.image_input` 判断是否展示附图选项。原图回发权限另行审批。

纯文本模式、菜单回调和未协商读图的连接不提供缩略图。勿解析图片句柄、下载任意链接或取上一条消息代替附图。

## 同一会话的图片回显

用户在 QQ 随命令附一张 JPEG 或 PNG，在 Telegram 发送普通照片并把命令写到照片说明，或在 OneBot 的命令文字后附一张图片。插件只要识别命令并检查 `event.image_handle`。握手依赖 `message.image_reply`，管理员还须单独批准 `message.image.reply`。纯文本模式不提供图片句柄。

```python
from bot567 import message, paragraph, reply_image

def handle(event):
    if event.image_handle:
        return reply_image(event)
    return message(paragraph("请随命令附一张普通图片。"))
```

只允许回发本次命令附带的原图。不要缓存句柄或把它插入其他文本，也不要引导用户提交下载地址。插件无需自行上传或重试。操作未获确认时，应先核对平台端是否已收到。

回调按钮默认 5 分钟有效。需要缩短时声明 `message.action_ttl`，在每份含按钮的消息中设置 `action_ttl_seconds`，例如 120 秒。不能超过 300 秒，整个菜单共用这个期限。草稿只是方便填写，发送时按新指令重新鉴权。

宿主可为签名安装的插件启用加密菜单恢复。QQ 和 Telegram 的原生图卡、含 `Cell.action` 的原生菜单及待回复提示只保存在当前进程。启用恢复后，普通处理器可能在重启后收到未过期的操作，处理器不能依赖上次调用的内存状态。未启用时重启后需重开菜单。升级、撤销和回滚都会使该插件旧菜单失效。按钮会在调用处理器之前被消耗。若此后进程意外退出，业务可能尚未执行。涉及付款、长期领取等操作时仍要独立记录业务状态、验证权限并防止重复执行。

### 同一份菜单跨平台翻页

依赖自动分页时，在握手中加入 `message.pagination`。例如一次查询返回 30 行带填入指令的表格，插件只需返回一份 `Message`。宿主先校验所有行，按当前格式的容量计算页数，每次只发送一页。表头会重复，有序列表接续编号，单页不显示页码。请将相关数据放在同一行，避免依赖固定的每页行数。

自动翻页时，宿主核对发起人和会话，从首次回复的快照取出相邻页。翻页不会重新查询、掷骰或调用业务处理器。返回原页不会恢复已使用的 `Button.handler`。`Cell.action` 按当前页面重新生成，翻页后旧提示失效，返回时可再次请求预览或输入。所有页面共用首页的截止时间。界面上的指令草稿仍需本人编辑、发送并重新鉴权。

每份回复最多 32 个块和 32768 字节，每个表格或列表最多 30 行或项。卡片、段落、表格行和按钮行都不可拆分。超大查询需要由插件先筛选或分批读取。需要确认结果的操作若出现超时，应先查询业务状态，避免重复提交。

## 账号关联与插件边界

宿主可选启用私聊 `/link` 和 `/绑定`，两端核对后各自确认，任一端可解除。`core.identity`、`/绑定` 和 `/link` 的大小写变体均为保留标识，即使宿主关闭账号关联也不可注册。插件不会收到这些命令，也没有查询绑定关系的接口。

始终按平台、机器人和场景区分用户。不能因不同平台的数字 ID 或昵称相同就共用存储、权限或资产。关联不会自动共享偏好、余额、订单、角色和代执行权限。适配器应将真实私聊的会话和发送者标识保持一致，禁止将群消息转为私聊。

用户可在私聊 `/link lang` 设置本端语言，或另外提议共享一份语言副本。另一端须在 5 分钟内确认。停止共享或解绑会恢复各自的设置。签名插件需申请 `preference.language.read`，获得管理员批准并由本端用户在 `/link readers` 授权后，才可能收到 `Event.preferred_language`。按当前事件选择 `zh-CN`、`en` 或插件默认语言。不能从空字段判断是否已关联，不能取得另一端的标识。

## 交付签名插件

开发预览可将已审核的插件封装成独立 Linux 镜像。入口 `/plugin/worker` 接收一个私有 Unix Socket 路径。镜像内需要宿主配套的 `/567bot-relay`，运行时无外网、无宿主目录挂载，使用 UID 65532、只读根文件系统和临时工作目录。不要将机器人凭据放入镜像。调试时可先用本地可信套接字。

清单字段、签名原文和版本范围见同级仓库的[插件签名清单 v1](../567bot-market/release-v1.md)。命令与回调名称及顺序必须和 SDK 实际握手一致。使用 `567bot plugin public` 获取发布者公钥与指纹，用 `567bot plugin sign` 生成签名清单。运行方通过可信渠道确认公钥，为每个账号单独批准 `trust` 和 `install`。签名不会给其他机器人授予权限。

宿主可在 `installed:` 模式下按账号运行多个插件。`plugin --live` 供同机管理员查看状态及批准变更，插件无需实现管理协议。切换或撤销后旧菜单立即失效。发布前请验证升级失败后旧版仍能响应、升级成功后旧菜单失效、回滚时新旧数据兼容。当前仅支持本机镜像，尚未开放公开下载。

独立启动器支持[镜像预检](../567Bot/docs/plugin-management.md#镜像预检)。管理客户端只在 `image_check` 为 `ready` 时展示预检通过。`unsupported` 或字段缺失时提示人工核对。收到 `preflight_*` 错误时保留筛选条件，修复后允许重新预览，不发送确认。预检不运行插件，确认时仍需复验、启动和握手。插件和 SDK 无需增加权限。

### 收录、同步与浏览签名市场

发布者按目标架构签署清单，维护者用独立的市场密钥签署限时索引。每条收录提供 1–8 个标签，全市场跨平台、版本和架构忽略大小写后最多 256 个不同标签。名称、摘要和标签会展示给获准浏览的用户，只填写公开信息。详见[签名市场索引 v1](../567bot-market/index-v1.md)。

本地可直接使用已签文件。若维护者提供 HTTPS 直达地址，可按[同步市场索引](../567Bot/docs/plugin-management.md#同步市场索引)准备私有目录，核对市场公钥后执行 `567bot market sync "$SOURCE" "$MARKET_KEY" "$CACHE"`。用 `567bot market status "$CACHE" "$MARKET_KEY"` 核对结果。不同快照的签发秒必须严格递增。同步不下载镜像、安装插件或变更账号权限。

管理员用 `567bot market search "$INDEX" "$MARKET_KEY" telegram` 查找每个 ID 的最新兼容版本，再用 `market show` 按 ID、版本和快照核对完整签名条目。安装、升级和重新授权分别使用 `market install`、`upgrade`、`regrant`，预览批准绑定账号修订号和索引快照。回滚用 `plugin rollback` 重新验证本机上一份清单。见[按账号审批与回滚](../567Bot/docs/plugin-management.md#从离线市场选择版本)。

使用同步目录时，以上五个 `market` 命令都可将独立索引文件 `"$INDEX"` 换成 `--cache "$CACHE"`。例如 `567bot market search --cache "$CACHE" "$MARKET_KEY" telegram`。CLI 会核验已有备份，审批时阻止并发同步。等待用户决定时已释放锁，快照改变后必须重新查询并预览。详见[从同步目录查询和审批](../567Bot/docs/plugin-management.md#从同步目录查询和审批)。

服务用户可用 `admin serve` 的 `--market "$INDEX" "$MARKET_KEY"` 固定启动时的索引，或用 `--market-cache "$CACHE" "$MARKET_KEY"` 在查询时核验本地更新。`GET /v1/accounts/{platform}/{bot}/market` 可在账号离线时查询。委托用户须有对应账号的 `status` 和 `market` 权限。客户端从 `plugins[].id` 和 `plugins[].version` 读取插件 ID 和版本，展示名称、摘要、标签和声明权限。第二页起带上第一页的 `snapshot`，完整请求 URI 最多 512 字节。收到 409 时清空旧快照，从第一页重查。收到 503 时提示检查索引，保留当前筛选条件。详见[本机市场只读查询](../567Bot/docs/admin-api.md#市场只读查询)。

在线 `admin control` 和停机 `admin onboard` 也支持 `--market-cache "$CACHE" "$MARKET_KEY"`。确认时仅提交预览中的 `reference`，服务端重新核对完整快照和发布清单。收到 `market_changed`、`market_busy` 或 `market_unavailable` 时保留筛选条件，等同步完成或缓存恢复后，从第一页重查并重新预览。确认超时、断线或收到 `plugin_unconfirmed` 时先按原编号核对审计记录。详见[跟随本地市场更新](../567Bot/docs/admin-api.md#跟随本地市场更新)。

## 接收核心与适配器开发构建

四个 Go 程序可使用[单文件开发包](../567bot-releases/README.md#传输单个签名开发包)交付。维护者用 `567release export` 导出已签包，接收方用 `import` 从本地文件或 `fetch` 从 HTTPS 直达地址导入。通过独立渠道核对可信工具、发行公钥、版本、架构和归档 SHA-256。验签后再明确选择版本，保留上一版程序和选择记录。核心程序的签名密钥与插件发布者、市场密钥分别管理。

使用两套可信构建可[验证进程升级与失败回滚](../567Bot/README.md#演练签名归档升级与回滚)。程序归档不含机器人配置、账号数据、插件镜像或运行时解释器。切换程序前需另行验证存储兼容性和插件协议。

启动签名开发包时，把维护者通过独立渠道确认的清单摘要 `manifest_sha256` 和版本一起保存在服务配置中。归档 `sha256` 用于传输，`manifest_sha256` 用于[启动已选版本](../567bot-releases/README.md#启动已选版本)。`567release run` 支持 `567bot`、`onebot11` 和 `567bot-launcher`，参数按原程序传递。分别为各服务提供精简环境。服务日志和退出码由原程序产生，启动失败不自动重试或降级。插件中继仅在隔离镜像内运行。

## 开发测试清单

1. 发送空表格、错误列数、超长文本和未声明命令。未经授权的操作应被拒绝。
2. 使用同号的两个机器人和两个会话。重投同一事件仅执行一次，换人、换群、换话题不能消费原按钮。
3. 在等待回复或媒体上传时撤销权限、断开连接，再建立新连接。旧连接不得通过新连接发送。回执不明时先核实，禁止盲目重发。
4. 分别验证默认的内存菜单和签名插件可选的加密短期菜单。重启后仅允许未过期、未消费、授权仍有效且已确认发送的操作。长期领取和付费仍需独立的业务记录与对账。
5. 在 Telegram 富消息和兼容模式分别打开 `/menu`，点击「查看版本」再「返回菜单」，核对消息 ID 不变。点「回显文字」，先发普通消息，再引用提示回复一次。只有后者触发回显。最后点「关闭菜单」，确认原卡消失，另发的消息仍保留。
6. 在 Telegram 发送 `/start` 或 `/help`。未注册同名插件命令时，无参数入口会打开账号目录。点「搜索指令」回复 `表情`，点 `/meme`，核对图册翻页仍用同一个消息 ID。点「文字列表」后点文字模板的「详情」，返回时保留搜索条件和页码。
7. 点图册的「5000兆」，回复 `上｜下`。引用成品改字，核对生成了另一张图。再点原图的「同款再做」应被拒绝。点新图的「同款再做」并回复提示，应只收到一张图。点「换模板」确认旧成品仍在。
8. 在 Telegram 扩展模板库发送 `/meme list`，核对模板表格隐藏编号。底部依次是「跳页 / 下一页」「搜索表情 / 样图总览」和单独一行「关闭菜单」。点「跳页」并引用回复 `2`，检查第二页的「上一页」和「下一页」可用。
9. 在 QQ 打开 `/meme`，核对三列样图与同名按钮顺序一致。点「入场券」，确认输入框出现可编辑的指令，补充文字并发送后才生成图片。再用 `/meme #303 周末快乐 即刻生效` 核对旧指令。点「样图总览」核对只收到一张预览。
10. 用模拟环境移除一页内置图册，检查 QQ 返回文字列表、Telegram 可按需拼图。再模拟 QQ 素材上传拒绝、上传回执丢失和消息回执丢失，分别检查上传状态、最终状态及消息发送次数。

## 个人快捷文本试用

测试账号的管理员需安装已批准 `state.private` 的娱乐与工具 0.8.0 或 0.9.0，并为平台宿主配置独立的个人存储密钥。在机器人私聊里发送 `/sc 新增 问候 早上好！`，再发送 `/sc 列表`。点击名称填入查看命令，确认发送后显示正文。也可手动输入 `/sc 查看 问候`、`/sc 修改 问候 晚上好！` 或 `/sc 删除 问候`。保存的文字不会被当成指令执行。回复没到时先查看当前记录。

支持 `state.private.draft.v1` 的宿主还可以生成草稿。发送 `/sc 添加 算 /fun 计算` 后，私聊输入 `/算 1+2`，核对 `/fun 计算 1+2` 再发送。QQ 可直接填入，Telegram 可以复制，OneBot 显示完整指令。旧宿主可继续使用 0.7.0 的文本功能。

群聊不会读取这份数据。切换机器人、平台或账号后，看到的是各自的记录，完成身份绑定也不会合并。未配置存储时仍可使用 `/fun`。SDK 通过 `state.private.v1` 协商能力，插件只需检查当前事件是否带快照，按原版本提交变更。
