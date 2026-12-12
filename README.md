# AU77 Games — 游戏商店资料中心 V0.2

这是 AU77 Games 多款游戏共用的静态资料网站仓库，可免费部署到 GitHub Pages，并在将来绑定 `au77.com`。

## 目录

- `index.html`：品牌资料首页，列出不同游戏的独立入口。
- `games/xiangqin.html`：《相亲练习手册》游戏资料与商店入口。
- `privacy/xiangqin.html`：《相亲练习手册》独立隐私政策。
- `privacy/mafialove.html`：Mafia Love 独立隐私政策（简体中文 / English）。
- `support/offsidehearts.html`：Offside Hearts 技术支持（English / 简体中文 / Français canadien）。
- `privacy/offsidehearts.html`：Offside Hearts 独立隐私政策（同上）。
- `support/pixelmafia.html`：Pixel Mafia 支持与帮助（简体中文 / English）。
- `privacy/pixelmafia.html`：Pixel Mafia 隐私政策草稿（简体中文 / English），待发行核对后生效。
- `styles/pixelmafia.css`：Pixel Mafia 两页共用样式。
- `games/pixelmafia.html`：Pixel Mafia 中英双语营销页，包含玩法介绍、宣传截图、发行说明和支持入口。
- `styles/pixelmafia-marketing.css`：营销页独立响应式样式。
- `assets/pixelmafia/`：来自游戏项目既有商店资料的三张宣传截图。
- `app-ads.txt`：网站根目录的广告卖方授权文件，包含 Google 与 ironSource 的指定条目。

## Pixel Mafia · 页面网址

- 营销页：`https://chao1573.github.io/au77-games/games/pixelmafia.html`
- 支持：`https://chao1573.github.io/au77-games/support/pixelmafia.html`
- 隐私政策草稿：`https://chao1573.github.io/au77-games/privacy/pixelmafia.html`

当前确认：提供广告及内购；无玩家账号、云存档或额外统计/崩溃 SDK；客服邮箱为 `chao1573@qq.com`。存档说明参考相邻 `PixelMafia` 项目的上架模板及存档实现，网页未修改该游戏项目。

隐私页暂为未生效草稿。发布为正式政策前须确认实际运营主体及生效日期、最终使用 Unity LevelPlay 还是 Unity Ads、聚合时实际启用的各广告网络及其隐私链接、最终 SDK 的数据与授权行为，以及内购支付平台、商品类型和恢复方式。当前本地游戏代码的广告与购买仍为演示实现，不能据此认定正式发行包行为。页面不承诺“未收集数据”。部署后还需验证以上 HTTPS 地址可访问，再填入商店。

## Offside Hearts · App Store 网址

- 技术支持：`https://chao1573.github.io/au77-games/support/offsidehearts.html`
- 隐私政策：`https://chao1573.github.io/au77-games/privacy/offsidehearts.html`

两页各有英文、简体中文、加拿大法语段落及页面内语言导航。提交商店前需确认线上页面可直接访问，并核对最终 iOS 包的数据处理、发行主体和 App Store Connect 隐私问卷。
- `PUBLISH_CHECKLIST.md`：提交 TapTap 前的核对事项。

## 本次已经确认的《相亲练习手册》方案

- Android 离线单机，无账号、广告、统计、联网功能与云存档；不接入额外广告/统计/登录等 SDK。
- 正常游玩不申请通讯录、摄像头、麦克风、定位、短信等敏感权限。
- 剧情进度和选择仅保存在本地。原型含 JSON 存档导入导出；正式 Android 是否保留该功能须以最终版本为准。
- 适龄提示拟定 16+；16—17 岁依法仍为未成年人。
- 不需要在政策中公开个人电话、身份证号码或家庭住址。
- **尚缺正式上架的真实运营者姓名/单位名称、公开客服邮箱和生效日期；未填前不作为正式合规版本提交。**

## GitHub Pages 发布

1. 创建 GitHub 公共仓库，例如 `au77-games`。
2. 将本文件夹中的内容按目录结构上传至仓库**根目录**，不要将 ZIP 原样上传。
3. 进入仓库 Settings → Pages，Source 选择 Deploy from a branch，Branch `main`，Folder `/(root)`，保存。
4. 确认页面可访问，例如 `https://用户名.github.io/au77-games/privacy/xiangqin.html`。
5. 补全法律主体、邮箱、日期并核对正式 Android APK/Manifest/第三方依赖后，才把最终页面链接填入 TapTap。

## 以后增加游戏

在 `games/<game-slug>.html` 增加游戏介绍，在 `privacy/<game-slug>.html` 增加**该游戏独立**隐私政策。各游戏实际权限、SDK、内容分级和发行主体须分别核对。不要把《相亲练习手册》的离线声明直接复制到其他游戏。

## 绑定 au77.com

将来可在 GitHub Pages 的 Custom domain 中设置 `au77.com` 并配置相应 DNS 和 HTTPS。部署完成后可使用 `https://au77.com/privacy/xiangqin.html` 作为独立政策链接。未部署前不要把示例网址填进商店。

网页为纯静态 HTML，不加载第三方 JavaScript，也没有玩家账号或表单；静态网页托管平台自身仍可能处理 HTTP 请求日志。
