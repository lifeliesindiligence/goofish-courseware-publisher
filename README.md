# 闲鱼互动课件上架 Skill

把互动教学 HTML 或 Word/PDF/HTML 教师备课资料套装制作成可核验的闲鱼商品：检查源文件、写真实卖点、设计封面、通过已登录网页发布或替换商品，并打开最终链接验收。每件商品至少加入一张与交付版本一致的真实运行截图，标注当前闲鱼卖家账号展示名水印。

## 在腾讯 WorkBuddy 中安装

分别下载[上架技能导入包](workbuddy-upload.zip)与[上架后交付技能导入包](workbuddy-post-publish-delivery.zip)，在 WorkBuddy 左侧“专家·技能·连接器”进入技能页，选择“添加技能 → 上传技能”。导入后到“已安装”确认 `goofish-courseware-publisher` 和 `goofish-post-publish-delivery` 均已启用；百度网盘操作还需要可用的 `baidu-drive`（bdpan）技能。WorkBuddy 的[官方技能说明](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)列出了导入与启用入口。

发布商品前，到“设置 → 智能体 → 浏览器操控”确认浏览器组件可用，并在 WorkBuddy 将要使用的浏览器中登录闲鱼。内置浏览器与 Chrome 等独立浏览器的登录态应分别核对。详见 [WorkBuddy 专用说明](references/workbuddy.md)。

## 在 Codex 中安装

将本仓库根目录中的 `SKILL.md`、`agents/`、`references/`、`templates/` 放入 Codex 的 `~/.codex/skills/goofish-courseware-publisher/`；将 `goofish-post-publish-delivery/` 单独放入 `~/.codex/skills/`。两份技能各有自己的 `SKILL.md`。重启或刷新技能列表后核对可发现、已启用。

## 使用

例如：`使用 $goofish-courseware-publisher，把这份 HTML 课件整理成闲鱼图文，先给我看成品。` 上架并核验后，使用 `$goofish-post-publish-delivery` 处理百度网盘分享、私密飞书台账和用户指定的 QQ 群消息。

若需要实际上架，请在当次对话明确授权所操作的商品，并在浏览器中自行登录闲鱼。技能不会提供登录凭据，也不会将原始课件、账户资料或商品 ID 上传到此仓库。

封面采用现代明亮的 Rubber-Hose 插画方向，可按当次需求调整；本流程不使用 Runway。Word/PDF/HTML 三文件套装的源件核对、四图、双网盘和时间轴见[讲义套装说明](references/lecture-bundle.md)与[套装记录模板](templates/lecture-bundle-ledger.csv)。普通批量任务仍使用[进度记录模板](templates/listing-ledger.csv)。上架后的数字交付文件需经 bdpan 技能上传并核验永久分享，再写入仅用户可访问的飞书台账；文档内每条实际商品链接和百度分享链接各附对应二维码并扫码核验。私密飞书文档链接只交付给用户，不发到群聊。具体规则见[上架技能](SKILL.md)及[上架后交付技能](goofish-post-publish-delivery/SKILL.md)。公开仓库不存放具体群名、飞书地址或商品数据。
