# Unciv 音乐 Mod 制作与维护指南（unciv-wusic）

本文档整理自 Unciv 官方文档与源码实测（`MusicController.kt`、`MusicMood.kt`、`MusicTrackChooserFlags.kt`、`AlertPopup.kt`、`VictoryScreen.kt`、`GithubAPI.kt`、`ModUIData.kt`），用于指导 `unciv-wusic` 曲库的后续扩充、命名校验与发布维护。

---

## 1. 仓库目录与白名单规范

Unciv 解压 Mod 压缩包时，会通过 `GithubAPI.isValidModFolder` 校验根目录条目，要求 **`good > 0 && good > bad`**，否则报错 `Invalid Mod archive structure`：

- **白名单目录（`goodFolders`）**：`Images`、`jsons`、`maps`、`music`、`scenarios`、`sounds`、`voices`、`Images.*`、`.github`
- **白名单文件（`goodFiles`）**：`*.atlas`、`*.png`、`preview.jpg`、`*.md`、`Atlases.json`、`.nomedia`、`license`

### 实践约定

1. **保持根目录 0 杂项（`bad = 0`）**：
   - 不要在仓库提交 `.gitignore`、`.DS_Store` 或 `docs/` 等非白名单目录/文件。
   - 本机忽略规则统一写在 `.git/info/exclude`（例如 `.DS_Store`）。
   - 项目文档直接以 `*.md` 放在根目录（如 `README.md`、`MUSIC_GUIDE.md`），天然在白名单内。
2. **标准目录结构**：
   ```text
   unciv-wusic/
   ├── .nomedia                # 防止 Android 系统音乐播放器扫描游戏配乐
   ├── README.md               # 对外展示的曲目清单与安装说明
   ├── MUSIC_GUIDE.md          # 本制作与维护指南
   ├── preview.jpg / .png      # 可选，Mod 管理界面封面图（缺失时回退为 GitHub 头像）
   ├── jsons/
   │   └── ModOptions.json     # 声明为纯常驻音视频 Mod
   └── music/
       └── *.mp3 / *.ogg       # 全部背景音乐与情景曲目
   ```
3. **`jsons/ModOptions.json` 配置**：
   ```json
   {
     "author": "ctrlshiftaltdel",
     "uniques": [
       "Should only be used as permanent audiovisual mod"
     ]
   }
   ```
   该 Unique 告诉 Unciv 这是一个纯音视频 Mod，玩家应在 **Mods → Installed** 中勾选 **Permanent audiovisual mod** 全局启用，而无需在新建对局时绑定到规则集。

---

## 2. 音频格式、参数与体积控制

- **支持格式**：`music/` 目录仅识别 **`.mp3`** 和 **`.ogg`**（必须是 **Ogg Vorbis** 编码；libGDX 不支持 Ogg Opus，也不支持 `.m4a`/`.aac`/`.flac`）。
- **推荐参数**：
  - 采样率 44.1 kHz 或 48 kHz，双声道 Stereo。
  - MP3 建议 128 kbps；若从无损源（WAV/FLAC）导出，推荐直接压制 **Ogg Vorbis `-q 2`（~96 kbps VBR）或 `-q 3`（~112 kbps VBR）**，听感与 128 kbps MP3 相当，体积可小 15%–25%。
  - 避免把已有 128 kbps MP3 反复二次转码；仅在确实需要压缩手机端下载体积时再考虑转 `-q 2` OGG。
  - 避免使用超高码率音频，防止回合结束刷新大地图时出现播放卡顿。
- **`music/` 与 `sounds/` 的区别**：
  - `music/`：单轨流式播放，切歌时会淡出当前正在播放的 BGM，且**不会覆盖**游戏默认曲目（只做追加随机）。
  - `sounds/`：短音效叠加播放（不打断 BGM），支持覆盖内置音效（如 `construction.mp3`、`policy.mp3`、`chimes.mp3`），但解压后必须小于 1 MB。

---

## 3. 曲目命名与情景触发速查（源码实测）

Unciv 通过 `nameWithoutExtension().startsWith(prefix)` 与 `endsWith(suffix)` 匹配文件名（**区分大小写**），排序优先级为：

> **前缀匹配 > 后缀匹配 > 最近未播放（尽量间隔 ≥ 8 首不重复）> 随机**

### 触发器与命名规则表

| 触发场景 | 前缀（英文原名） | 后缀 | 强制条件 | 命名示例 |
| :--- | :--- | :--- | :--- | :--- |
| 启动游戏 / 主菜单 | 无 | `Menu` | 仅校验后缀 | `opening Menu.mp3` |
| 通用背景循环 / 自动或手动下一首 | 无 | `Ambient` | 仅校验后缀 | `calm-theme-1 Ambient.mp3` |
| 新建游戏选中本 Mod | Mod 显示名 | `Theme` | **前缀必须匹配** | `unciv wusic Theme.mp3` |
| 选文明 / 首次接触 / 地图出生点 | 文明名 | `Theme` 或 `Peace` | **前缀必须匹配** | `China Theme.mp3` |
| 每 10 回合 / 外交界面选中文明 | 文明名 | `Peace` 或 `War` | **前缀必须匹配** | `China 1 Peace.mp3` |
| 宣战提示 / 外交宣战 | 文明名 | `War` | **前后缀都必须匹配** | `America War.mp3` |
| 文明进入黄金时代 | 文明名 | `Golden` | **前后缀都必须匹配** | `China Golden.mp3` |
| 奇观建成弹窗 | 奇观原名 | `Wonder` | **前后缀都必须匹配** | `Stonehenge Wonder.mp3` |
| 科技研发完成弹窗 | 科技原名 | `Researched` | **前后缀都必须匹配** | `Writing Researched.mp3` |
| 玩家获胜 | 胜利类型原名 | `Victory` | **前后缀都必须匹配** | `Scientific Victory.mp3` |
| 文明战败 / 玩家失败 | 可选（文明名） | `Defeat` | 仅校验后缀 | `Defeat.mp3` |

### 关键避坑点

1. **Mod 名连字符转空格**：Unciv 会把仓库名 `unciv-wusic` 中的 `-` 转为空格作为 Mod 名，因此 Mod 主题曲必须命名为 `unciv wusic Theme.mp3`，不能写 `unciv-wusic Theme.mp3`。
2. **禁止无前缀的 `Peace` / `War` / `Golden` / `Wonder` / `Researched`**：这些触发器在源码中均带有 `PrefixMustMatch`，不带具体前缀的同名文件（如裸 `Peace.mp3`、`Researched.mp3`）在正常对局中**不会被触发**。
   - 通用和平背景乐应使用 **`Ambient`** 后缀（如 `peace-theme Ambient.mp3`）。
   - `Wonder` / `Researched` 原本是为还原《文明 5》每个奇观/科技的专属名言配音而设计，不必全量覆盖，挑少数标志性奇观或科技配即可，其余静默跳过不会打断 BGM。
3. **同一前缀+后缀多首变体**：只要开头匹配前缀、结尾匹配后缀即可，中间可自由加编号或描述，例如 `China 1 Peace.mp3`、`China 2 Peace.mp3`、`Rome 1 War.mp3`。
4. **标准胜利类型原名**（`VictoryTypes.json`）：`Scientific`、`Cultural`、`Domination`、`Diplomatic`、`Time`。
5. **Ambient 数量门槛**：`Ambient` 曲目达到 **8 首及以上**时，可充分发挥 Unciv「间隔 8 首不重复」的防重复队列机制。

---

## 4. 发布、下载与客户端更新机制

### GitHub 仓库配置

- 仓库设为 **Public**，在 GitHub Topics 中添加 **`unciv-mod`** 和 **`unciv-mod-audio`**，Unciv 内置 Mod 列表会自动索引并归类到 Audio。

### 客户端更新机制（无版本号字段）

- Unciv 的 `ModOptions.json` **没有 `version` 字段**，也不通过 GitHub Release/Tag 检测更新。
- 客户端检测更新的唯一依据是比对 GitHub API 返回的 **`pushed_at`** 与本地 `ModOptions.json` 记录的 **`lastUpdated`**。只要向 `main` 分支推送新 commit，通过 Mod 列表或仓库主页安装过的客户端会自动显示 `- Updated`。
- 如需人工追踪版本变更，可额外打 GitHub Release Tag（如 `v0.2.0`），玩家也可直接用 Tag 链接安装指定版本。

### 常见报错：`Invalid Mod archive structure` 排查

当仓库目录本身完全合规，但在 **Download mod from URL** 输入仓库主页地址仍报 `Invalid Mod archive structure` 时，通常是 **Unciv 回退逻辑导致的误报**：
- 输入仓库主页 URL 时，Unciv 会先匿名请求 `api.github.com` 查询默认分支。
- 若出口 IP（常见于代理/VPN 共享 IP）触发 GitHub 匿名 API 限流（60 次/小时）或请求失败，Unciv 会直接把主页 URL 当成 ZIP 下载 HTML 网页，解压出 0 个文件，进而抛出 `Invalid Mod archive structure`。
- **绕过方式**：直接填入分支路径或 ZIP 直链，跳过 `api.github.com`：
  - 分支地址：`<repo-url>/tree/main`
  - ZIP 直链：`<repo-url>/archive/refs/heads/main.zip`
- 用 `/tree/main` 方式安装不会记录 `pushed_at`，后续更新时再次粘贴同一地址重新下载即可安全覆盖旧版。

---

## 5. 当前曲库进度与扩充计划（Roadmap）

当前曲库共 **33 首**（全部为 48 kHz / 128 kbps Stereo MP3，`Ambient` 已达 8 首门槛）。后续建议按以下优先级扩充：

1. **补全已有文明三件套（Theme / Peace / War）**
   - [ ] `Rome Theme.mp3`
   - [ ] `Japan Theme.mp3`、`Japan War.mp3`
   - [ ] `America Theme.mp3`、`America Peace.mp3`
2. **扩充高人气主流文明（各配 Theme + Peace + War）**
   - [ ] `Greece`、`England`、`France`、`Germany`、`Russia`、`India`、`Arabia`、`Korea`、`Persia`
3. **前期标志性奇观短曲（30–60 秒）**
   - [ ] `Great Library Wonder.mp3`、`Stonehenge Wonder.mp3`、`Pyramids Wonder.mp3`、`Hanging Gardens Wonder.mp3`、`Petra Wonder.mp3`
4. **收尾与视觉包装**
   - [ ] `Time Victory.mp3`（补齐 5 种标准胜利）
   - [ ] 常玩文明黄金时代短曲（如 `Rome Golden.mp3`、`Egypt Golden.mp3`、`Mongolia Golden.mp3`）
   - [ ] 根目录封面图 `preview.jpg` 或 `preview.png`
