# 战术板 · CoachBoard

给业余足球队教练用的排兵布阵工具。5～11 人制、多套阵型、进攻/防守双站位，拖动即改，一键出图分享给队友。

- 包名：`com.coachboard.app`
- 当前版本：**v1.23**（versionCode 26）
- 最低系统：Android 6.0（API 23）
- 安装包：`排兵布阵.apk`（约 270KB，无需 Gradle，无第三方依赖）

---

## 功能

**排阵**

- 5 / 6 / 7 / 8 / 9 / 10 / 11 人制，每种赛制内置 4～5 套阵型（4-4-2、4-3-3、3-5-2、4-2-3-1、5-3-2 等）
- 球衣式棋子，按住可自由拖动到任意位置
- 进攻站位与防守站位各存一套坐标，切换 tab 分别调整，互不影响
- 「阵型」「复位」一键重排

**球员标识**

- 队长：左臂一圈黄色袖标 + 深色大写 C，每队只有一人
- 守门员：球衣与全队同色，脚下一圈冷色光晕区分，每队只有一人
- 号码支持 1～3 位（如 119），按位数自动缩放；姓名显示在球衣上，超 8 位截断
- 长按场上球员：设队长 / 设守门员 / 换下场

**名单**

- 球员名单含号码、头像（可选）、队长与门将属性
- **比赛大名单**：单独一页勾选本场可出战的队员，支持全选 / 全不选 / 只留现有首发；勾完后下一步只在大名单里挑上场球员
- 名单导入 / 导出为纯文本，队友粘贴即可一键导入（兼容逗号、顿号、竖线、Tab、门将与队长中英文标记）

**保存与分享**

- 阵容可命名保存到「阵容库」，随时载入或删除
- 导出 1080 宽 PNG：保存到相册或直接分享（微信、QQ 等），导出图中不含选中框
- 导出图顶部自动带「阵型 · 人数 · 进攻/防守」标题栏

**在线更新**

- App 内置 `update.json` 地址，启动静默检查、「⋯ → 检查更新」手动检查
- 直连 GitHub 失败时自动切换 jsDelivr 镜像重试
- 点击下载前先校验链接状态，404 会明确提示原因

---

## 快速上手

1. 打开「球员」页，逐个添加球员：姓名（最多 12 字符）、号码（最多 3 位）、可选头像
2. 点右上角选赛制（如 11 人制），选阵型
3. 点底部「比赛大名单」，勾出本场能打的队员 → 「下一步：选上场球员」
4. 在球场上把球衣拖到想要的位置；切到「防守站位」再摆一套
5. 点「保存阵容」存档，或点「分享」导出一张图发群里

---

## 数据结构

全部数据存在 `SharedPreferences`（文件名 `board`，键 `tactic`）里的一段 JSON 中：

```json
{
  "players": [
    { "id": "...", "name": "MADDISON", "num": 10, "photo": "", "cap": true, "gk": false }
  ],
  "size": 11,
  "formation": "4-2-3-1",
  "lineup": [
    { "pid": "...", "xa": 0.5, "ya": 0.33, "xd": 0.5, "yd": 0.55 }
  ],
  "match": ["playerId1", "playerId2"],
  "squads": [
    { "name": "主力阵容", "size": 11, "formation": "4-2-3-1", "lineup": [] }
  ]
}
```

- `cap` / `gk`：队长、守门员标记，写入时会自动清除其他人的同类标记
- `xa/ya`：进攻站位坐标；`xd/yd`：防守站位坐标，均为 0～1 的相对值
- `match`：比赛大名单的球员 id 数组，不存在时视为全队都可出战
- 头像文件存在 `filesDir/avatars/<pid>.jpg`

---

## 构建

工程不使用 Gradle，直接用 Android SDK 命令行工具编译，`build.sh` 里串起了完整流程：

```bash
bash build.sh
```

流程：`aapt2 compile` → `aapt2 link` → `javac`（`-source 8 -target 8`）→ `d8`（`--min-api 23`）→ 塞 `classes.dex` 进基础包 → `zipalign` → `apksigner` 签名 → 输出 `排兵布阵.apk`。

依赖（路径在脚本头部可改）：

- Android SDK：`build-tools`（含 aapt2 / d8 / zipalign / apksigner）与 `android.jar`
- JDK 8+

签名文件：`build/board.jks`，alias `matchday`。**换签名会导致无法覆盖安装，升级前务必保留同一份 keystore。**

---

## 在线更新

发版只需要维护一个 `update.json`，App 本体不用重发。

```json
{
  "versionCode": 24,
  "versionName": "1.21",
  "url": "https://github.com/<用户名>/<仓库>/releases/download/v1.21/default.apk",
  "notes": "1. 支持三位球衣号码\n2. 下载链接先校验"
}
```

规则：

- `versionCode` 必须**严格大于**用户手机里的版本号才会提示，与 App 的 `AndroidManifest.xml` 保持一致
- `url` 指向 Release 里的 apk 附件；**tag 区分大小写**，`v1.21` 和 `V1.21` 是两个不同的 tag
- 用户可在「⋯ → 设置更新地址」里改成自己的 json 地址

发版三步：传新 Release（附 apk）→ 改 `update.json` 的 versionCode / versionName / url / notes → 提交。

---

## 目录结构

```
coach-apk/
├── AndroidManifest.xml        清单（版本号、权限、Activity 注册）
├── build.sh                   一键构建脚本
├── build/board.jks            签名文件
├── java/com/coachboard/app/
│   ├── MainActivity.java      主界面：赛制、阵型、拖拽、保存分享
│   ├── PitchView.java         球场与球衣自绘、拖动、队长袖标、门将光圈
│   ├── RosterActivity.java    球员名单增删改
│   ├── SquadActivity.java     比赛大名单
│   ├── Store.java             数据模型与持久化
│   ├── UpdateChecker.java     在线更新
│   └── ShareProvider.java     分享图片用的 FileProvider
├── res/                       布局、drawable、图标
└── update.json                更新清单模板
```

---

## 常见问题

**覆盖安装失败/提示签名不一致**
换过 keystore。只能卸载重装，数据会丢，升级前不要更换签名。

**检查更新提示 timeout**
GitHub raw 域名不可达。App 已内置 jsDelivr 镜像自动重试，仍失败可改用对象存储托管 `update.json`。

**检查更新提示「返回的内容不是 update.json」**
地址填错了：填成了 apk 链接（内容以 `PK` 开头）或网页地址（以 `<` 开头）。应填 `.../raw/.../update.json`。

**点下载跳到 404 页面**
`update.json` 里的 `url` 与 Release 实际的 tag / 文件名大小写不一致，或附件还没上传完。

**导入名单没反应**
文本需要包含「姓名,号码」这样的行，分隔符支持 `,`、`、`、`|`、Tab；同姓名同号码会自动去重。

---

## 声明

个人自用工具，未上架任何应用商店。球员姓名、号码均为示例数据，与任何真实球队无关。
> （注：部分内容由豆包 AI 生成）
