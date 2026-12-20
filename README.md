# 钥匙盒 KeyBox

给 TrollStore / 越狱设备用的「本地钥匙管理」小 App：把 GitHub Token、平台授权码、密码之类的东西存进来，
**点一下卡片就复制到剪贴板**，切到别的 App 长按粘贴即可，不用再翻聊天记录找。

- 包名：`com.trollbox.keybox`
- 显示名：钥匙盒
- 最低系统：iOS 16.2
- 版本：1.26.0 (Build 27)

## 功能

| 功能 | 说明 |
|---|---|
| 一键复制 | 点卡片 → 复制到剪贴板 + 震动 + 顶部绿色提示条 |
| 自己加钥匙 | 底部「添加一把新钥匙」：名字 / 内容 / 备注 / 图标 |
| 从剪贴板粘贴 | 添加页有按钮，直接把剪贴板内容填进去 |
| 显示 / 隐藏 | 列表里默认打码（只露后 4 位），编辑页可显示全文 |
| 长按菜单 | 复制 / 编辑 / 删除 |
| 打开要验证 | 设置里可开「面容 / 指纹解锁」 |
| 三处备份 | App 容器 Documents、/var/mobile/Library/KeyBox、App Group；每次保存留 `keybox.bak.json` |

## 数据存放

```
Documents/keybox.json                     ← 主
/var/mobile/Library/KeyBox/keybox.json    ← 备份（重装 App 也能找回）
App Group 容器/keybox.json                ← 备份
每个目录下的 keybox.bak.json              ← 上一次的内容
```

启动时把所有位置的记录按 id 合并，取最全的一份；保存时每个位置都写一遍。
**完全不联网**（源码里没有 URLSession / 任何网络请求）。

## 目录结构

```
project.yml                     # XcodeGen 工程描述
.github/workflows/build.yml     # GitHub Actions 云编译（macos-15）
Sources/
├─ App.swift                    # AppDelegate 手动建 window（TrollStore 稳）
├─ Models.swift                 # KeyItem 模型 + KeyStore（读写/复制/提示）
├─ Seed.swift                   # 首次启动预置的钥匙
├─ Theme.swift                  # 颜色与按钮样式
├─ ContentView.swift            # 首页：卡片列表 / 底部添加 / toast / 锁屏
├─ KeyEditView.swift            # 添加 / 编辑
├─ SettingsView.swift           # 设置
├─ Info.plist
├─ KeyBox.entitlements          # platform-application + no-sandbox + App Group
└─ Assets.xcassets              # 图标
```

## 构建

本机（iSH）不能编译 iOS，用 GitHub Actions：

1. 改代码后重新打包：`cd <源码目录> && zip -qry app.zip project.yml Sources .github`
2. 推到仓库根目录的 `app.zip` → 自动触发 `.github/workflows/build.yml`
3. 产物：Actions 的 artifact `KeyBox-V1.0.0`（内含 `KeyBox-V1.0.0.ipa`）

本地有 Mac 时也可直接：

```bash
brew install xcodegen ldid
xcodegen generate
xcodebuild -project KeyBox.xcodeproj -scheme KeyBox -configuration Release \
  -sdk iphoneos -derivedDataPath build \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="" build
ldid -SSources/KeyBox.entitlements build/Build/Products/Release-iphoneos/KeyBox.app/KeyBox
```

## 安装

1. 把 IPA 用 AirDrop / 文件 App 存到手机
2. 用 TrollStore 打开 → Install（或 `路径安装`）
3. 装完点开即用，第一次会带一把预置的 GitHub 钥匙

## 排障

| 症状 | 原因 / 处理 |
|---|---|
| 点开闪退、没日志 | `platform-application` 丢了：确认用 build.yml 里的 ldid 签名 |
| 复制了粘不出来 | iOS 剪贴板一次只能放一份，复制后别再复制别的 |
| 重装后钥匙没了 | 看 `/var/mobile/Library/KeyBox/keybox.json` 是否还在；App 会自动合并回来 |
| 想改包名/名字 | 改 `project.yml` 的 `PRODUCT_BUNDLE_IDENTIFIER` / Info.plist 的 `CFBundleDisplayName` |

## 安全提醒

- `Sources/Seed.swift` 里有首次预置的钥匙（GitHub Token）——**这个仓库请保持私有**，别公开。
- 钥匙等于密码：别截图发人、别贴到群里。泄露了就去对应平台撤销重发。
- App 不联网，但手机本身若有恶意插件仍可能读剪贴板，重要操作后可以复制一段无关文字覆盖剪贴板。

## 版本历史

- **1.26.0**（2026-12-20）粘贴控件统一改成图标版（UIPasteControl iconOnly）——备注能粘、名字/钥匙内容粘不了的问题修复（那两处原来用的是带文字版本，点不动）。
- **1.25.0**（2026-12-20）关于页加「剪贴板诊断」页（显示 hasStrings/numberOfItems/changeCount/读内容成功还是 nil）；添加钥匙页名字框下加「长按输入框→系统粘贴」提示。
- **1.24.0**（2026-12-20）所有粘贴按钮改用系统 UIPasteControl（由系统代读剪贴板，不要「允许粘贴」权限、微信复制的也能粘）。
- **1.23.0**（2026-12-20）名字/钥匙内容的粘贴按钮加结果提示（读不到剪贴板时提示去设置里允许粘贴）；粘贴读取兼容 string/strings/urls 三种剪贴板内容。
- **1.22.0**（2026-12-20）去掉多任务界面的黑屏遮罩；外观改成「跟随系统 / 浅色 / 深色」三选一；首页「添加一把钥匙」改成右下角悬浮小圆按钮；添加钥匙页 TOTP/到期日开关改紧凑。
- **1.21.0**（2026-12-20）所有输入框加「粘贴」按钮（名字/备注/分组/新仓库/Issue/批量导入）；安全中心+外观的开关改成紧凑一行式；保存 GitHub 钥匙后自动检测有效性并提示。
- **1.20.0**（2026-12-20）删除仓库确认改成专门的页面：显示仓库名 + 「复制名字」按钮 + 输入框旁「粘贴」按钮，粘贴对上就能一键「永久删除」，不用一个字一个字打。
- **1.19.0**（2026-12-20）GitHub 仓库管理：删除仓库（需 delete_repo 权限、二次确认输入仓库名）、私有/公开切换、取消运行中编译、新建仓库；密码解锁 + 诱饵密码；分组 emoji/颜色；复制 GitHub 钥匙后自动打开 GitHub；深浅色跟随系统。
- **1.18.0**（2026-12-20）一次加 5 样：GitHub 仓库搜索 + 通知列表；首页「快到期」提醒条（≤3天，点一下去换新）；使用统计加「最近 7 天复制趋势」柱状图；首页「选择」多选模式（全选 / 改分组 / 移到另一空间 / 批量删除）。
- **1.17.0**（2026-12-20）GitHub 仓库详情加「提交记录（最近 20 条）」与「Releases（发布的版本）」；主菜单 → 钥匙工具 → 「分组管理」（改名/删除分组）。
- **1.16.0**（2026-12-20）GitHub：Issues 列表 + 新建 Issue、只看星标仓库、清理已完成编译记录；首页「最近用」快捷条。
- **1.15.0**（2026-12-20）换 App 图标（4 套彩色图标，外观主题里选）；首次安装 3 页新手引导；操作日志（复制记录，统计页可看可清空）；标签切换淡入动画；关于页彩蛋。
- **1.14.0**（2026-12-20）排版优化（概览条改三等分统计卡、卡片按钮改等宽图标条）；浅色模式开关（外观主题里，全局深浅两套配色+状态栏适配）；支持多把 GitHub 钥匙（新钥匙可自定义名字，各自独立权限，GitHub 页右上角「＋新钥匙」）；GitHub 重新编译后自动盯进度，完成弹本地通知（成功/失败）。
- **1.13.0**（2026-12-20）去掉卡片右上角重复的复制/换权限圆形按钮（保留下面一排明面按钮，复制后变成「已复制 ✓」）；首页新增概览条（钥匙数 / 快到期 / 累计复制次数）。
- **1.12.0**（2026-12-20）去掉重复入口：设置/功能合并成「主菜单」标签页（钥匙工具 / 安全中心 / 外观主题 / Siri / 关于 五个分类，点进去是子页面）；首页右上角齿轮移除、底部标签变 3 个（钥匙 / 主菜单 / GitHub）；统计/排序/批量导入/备份改为推入式子页面。
- **1.11.0**（2026-12-20）UI 大改版：底部 4 标签（钥匙 / 功能 / GitHub / 设置）；新增「功能中心」页（常用工具、安全开关、主题色、快捷指令、小提示）；钥匙卡片下加一排明面按钮（复制 / 换权限 / 编辑 / 置顶 / 删除）；设置与 GitHub 控制台直接做成标签页。
- **1.10.0**（2026-12-20）换钥匙/重新授权页加入「权限选择」：最小(repo) / 日常(repo+workflow) / 全能 / 自定义勾选，选好生成带 scopes 的 GitHub 建 Token 链接，新钥匙自动替换旧钥匙并把权限写进备注；控制台立即用新钥匙。
- **1.9.0**（2026-12-20）GitHub 控制台升级：App 内直接下载编译产物 IPA（下载 artifact → 迷你 ZIP 解压 → 分享/存文件/TrollStore 打开）；仓库星标收藏（⭐/取消）；仓库详情显示最新一次提交；常用仓库置顶（长按仓库 → 置顶）。
- **1.8.0**（2026-12-20）GitHub 控制台：用钥匙里的 GitHub token 连 api.github.com，看账号/仓库列表（可搜）、进仓库看 Actions 编译任务状态、一键重新编译（workflow_dispatch）、删除编译记录和产物、在浏览器打开。入口：首页右上角 </> 按钮，或长按 GitHub 卡片。
- **1.7.0**（2026-12-20）多套空间（个人/工作 一键切换，钥匙互不打扰）；主题色 5 选 1；摇一摇清剪贴板；截屏提醒；录屏/投屏自动隐藏钥匙；Siri「查看到期」。
- **1.6.0**（2026-12-20）手动拖拽排序（设置 → 显示 → 排序方式：最近使用/手动拖拽/添加顺序 + 拖拽排序页）；使用统计页（总复制次数 + 最常用 Top 8 进度条）；自动锁定超时（切出去立即/1 分钟/5 分钟/从不重新验证）。
- **1.5.0**（2026-12-20）分享面板保存（其他 App 选中文字 → 分享 → 「存进钥匙盒」）；置顶/取消置顶（长按卡片 → 置顶）；批量导入文本（每行 名字=内容）。
- **1.4.0**（2026-12-20）加密备份导出/导入（.kbox，HKDF+AES-GCM）；密码生成器（12/16/24 位）；分组标签 + 首页分组筛选；最近使用置顶（可在设置关）；两步验证码 TOTP（6 位动态码 + 30 秒倒计时，点一下复制）；GitHub 钥匙有效性检测（长按 → 检测是否还有效）；离开 App 超 30 秒自动清剪贴板；切后台自动毛玻璃打码。
- **1.3.0**（2026-12-19）本地加密存储（AES-GCM + Keychain 密钥，旧明文自动迁移）；到期本地通知（前 3 天 + 当天 9:00）；Siri/快捷指令「复制钥匙」；设置里加「快到期时通知我」开关。
- **1.2.0**（2026-12-19）长按图标快捷菜单（复制 GitHub 钥匙 / 换新钥匙 / 添加）；`keybox://` URL scheme（copy/refresh/add/settings）；搜索框；到期倒计时徽标（≤7天变黄、过期变红）+ 编辑页可设到期日；复制后 60 秒自动清空剪贴板（设置里可关）；老数据自动补 30 天到期日。
- **1.1.0**（2026-12-19）新增「换新钥匙」：卡片上多一个金色刷新按钮 / 长按菜单「换一把新钥匙」，App 内直接打开 GitHub 建 Token 页（有效期能自动选 No expiration），生成后自动抓取 ghp_ 串并替换旧钥匙；抓不到时可用右上角「粘贴板」手动贴。
- **1.0.0**（2026-12-19）首个版本：卡片一键复制、增删改、剪贴板粘贴、面容锁、三处备份、预置 GitHub 钥匙。
