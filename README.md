# 钥匙盒 KeyBox

给 TrollStore / 越狱设备用的「本地钥匙管理」小 App：把 GitHub Token、平台授权码、密码之类的东西存进来，
**点一下卡片就复制到剪贴板**，切到别的 App 长按粘贴即可，不用再翻聊天记录找。

- 包名：`com.trollbox.keybox`
- 显示名：钥匙盒
- 最低系统：iOS 16.2
- 版本：1.30.2 (Build 37)

## 功能

| 功能 | 说明 |
|---|---|
| 一键复制 | 点卡片 → 复制到剪贴板 + 震动 + 顶部绿色提示条 |
| 自己加钥匙 | 右下角 ＋ 号：名字 / 内容 / 备注 / 图标 / 到期日 / TOTP |
| 从剪贴板粘贴 | 系统粘贴控件 + 直接读剪贴板双保险（读不到时点旁边那个按钮） |
| 显示 / 隐藏 | 列表里默认打码（只露后 4 位），编辑页可显示全文 |
| 卡片按钮 | 复制 / 换权限 / 编辑 / 置顶 / 删除 |
| 长按菜单 | 复制 / 编辑 / 换一把新钥匙 / 检测是否有效 / 删除 / 打开 GitHub |
| 加密备份 | 导出 / 导入 `.kbox`（HKDF + AES-GCM，自带密码） |
| 隐私保护 | 面容锁、诱饵密码、复制后自动清剪贴板、摇一摇清空、截屏提醒、录屏自动隐藏、切后台打码 |
| GitHub 控制台 | 仓库列表 / 搜索 / 通知 / Issues / 提交记录 / Releases / 编译任务 / 重新编译 / 取消 / 删仓库 / 下载产物 IPA |
| 多把 GitHub 钥匙 | 控制台顶部「钥匙」菜单可切换当前使用的那把 |

## 数据存放

```
Documents/keybox.json                     ← 主
/var/mobile/Library/KeyBox/keybox.json    ← 备份（重装 App 也能找回）
App Group 容器/keybox.json                ← 备份
每个目录下的 keybox.bak.json              ← 上一次的内容
```

启动时一次读取所有位置，取最全的一份并按 id 合并；保存时每个位置都写一遍。
钥匙内容用 AES-GCM 加密后落盘（密钥在 Keychain）。

> 只有 GitHub 控制台会联网（api.github.com）。钥匙数据本身不上传任何服务器。

## 目录结构

```
project.yml                     # XcodeGen 工程描述
.github/workflows/build.yml     # GitHub Actions 云编译（macos-15）
Sources/
├─ App.swift                    # AppDelegate 手动建 window（TrollStore 稳）
├─ Models.swift                 # KeyItem 模型 + KeyStore（读写/复制/提示）
├─ Seed.swift                   # 首次启动预置的钥匙（占位符，CI 注入）
├─ Theme.swift                  # 颜色与按钮样式
├─ ContentView.swift            # 首页：卡片列表 / 悬浮 ＋ / toast / 锁屏
├─ KeyEditView.swift            # 添加 / 编辑
├─ MenuView.swift               # 主菜单：钥匙工具 / 安全中心 / 外观主题 / Siri / 关于
├─ OrderView.swift              # 手动拖拽排序
├─ BulkImportView.swift         # 批量导入
├─ RefreshView.swift            # 换一把新钥匙（应用内建 Token）
├─ GitHubAPI/GitHubView/...     # GitHub 控制台 / 接口 / 搜索通知 / 仓库附加页 / Issues
├─ MiniZip.swift                # 迷你 ZIP 解压（下载产物用）
├─ CryptoBox.swift              # AES-GCM 封装
├─ Backup.swift                 # .kbox 导入导出
├─ Notifier.swift               # 到期本地通知
├─ TOTP.swift                   # 两步验证码
├─ PasteControl.swift           # 粘贴控件（系统 / 直读）
├─ PasswordStrength.swift       # 密码强度
├─ OnboardingView.swift         # 新手引导
├─ Info.plist
├─ KeyBox.entitlements          # platform-application + no-sandbox + App Group
└─ Assets.xcassets              # 图标
Share/                          # 分享面板扩展（存进钥匙盒）
```

## 构建

本机（iSH）不能编译 iOS，用 GitHub Actions：

1. 改代码后重新打包（**必须带上 `Share/`**，漏了就没有分享扩展）：

   ```bash
   cd <源码目录> && zip -qry app.zip project.yml Sources Share .github
   ```

2. 推到仓库根目录的 `app.zip` → 自动触发 `.github/workflows/build.yml`
3. 产物：Actions 的 artifact `KeyBox-V1.30.2`（内含 `KeyBox-V1.30.2.ipa`）

可选：仓库 Secret 里加 `SEED_TOKEN`（真 GitHub Token），CI 编译前会替换 `Seed.swift` 里的
`__SEED_TOKEN__` 占位符；不加也没关系，首次启动就是空的钥匙盒，不会出现假钥匙。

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
3. 装完点开即用；有配 `SEED_TOKEN` 的话会带一把预置 GitHub 钥匙，否则自己加

## 排障

| 症状 | 原因 / 处理 |
|---|---|
| 点开闪退、没日志 | `platform-application` 丢了：确认用 build.yml 里的 ldid 签名 |
| 复制了粘不出来 | iOS 剪贴板一次只能放一份，复制后别再复制别的；或去「安全中心」确认没被自动清空 |
| 粘贴按钮点不动 | 用编辑页输入框右边的「粘贴」按钮直接读剪贴板 |
| 重装后钥匙没了 | 看 `/var/mobile/Library/KeyBox/keybox.json` 是否还在；App 会自动合并回来 |
| 手动排序没效果 | 钥匙工具 → 排序方式选「手动拖拽」；进排序页会自动切过去 |
| 想改包名/名字 | 改 `project.yml` 的 `PRODUCT_BUNDLE_IDENTIFIER` / Info.plist 的 `CFBundleDisplayName` |

## 安全提醒

- `Sources/Seed.swift` 里只有占位符 `__SEED_TOKEN__`；真 Token 走仓库 Secret，别写进源码。
- 钥匙等于密码：别截图发人、别贴到群里。泄露了就去对应平台撤销重发。
- 手机若有恶意插件仍可能读剪贴板，重要操作后可以复制一段无关文字覆盖剪贴板。

## 版本历史

- **1.30.2**（2026-12-20）清理与修 bug：删掉 4 个失效页面（旧设置页 / 安全体检 / 使用统计 / 剪贴板诊断）与约 500 行死代码；「个人·工作」空壳空间、拖拽排序不生效、多把 GitHub 钥匙只认第一把、首次启动种出 `__SEED_TOKEN__` 假钥匙、面容锁连弹两次、编译进度轮询不取消——全部修好；复制不再每次写 6 个文件，也不再重建全部通知；启动解码次数减半。
- **1.30.1** 修正打包（补回 Share 目录）与版本号统一。
- **1.30.0** 「个人 / 工作」两套空间（本次已移除入口，数据字段一并删除）。
- **1.27.0** 加密操作日志（本次随「使用统计」页一起移除）、密码生成保证四类字符、只去换行保留空格。
- **1.26.0**（2026-12-20）粘贴控件统一改成图标版（UIPasteControl iconOnly）——备注能粘、名字/钥匙内容粘不了的问题修复。
- **1.25.0**（2026-12-20）关于页加「剪贴板诊断」页（本次随清理移除）；添加钥匙页名字框下加提示。
- **1.24.0**（2026-12-20）所有粘贴按钮改用系统 UIPasteControl（由系统代读剪贴板，不要「允许粘贴」权限）。
- **1.23.0**（2026-12-20）粘贴按钮加结果提示；兼容 string/strings/urls 三种剪贴板内容。
- **1.22.0**（2026-12-20）去掉多任务界面遮罩；外观三选一；首页添加按钮改右下角悬浮；开关改紧凑。
- **1.21.0**（2026-12-20）所有输入框加「粘贴」按钮；开关改一行式；保存 GitHub 钥匙后自动检测有效性。
- **1.20.0**（2026-12-20）删除仓库确认页：显示仓库名 + 复制 + 粘贴，对上就能永久删除。
- **1.19.0**（2026-12-20）删仓库 / 公私有切换 / 取消编译 / 新建仓库；密码解锁 + 诱饵密码；分组 emoji；深浅色跟随系统。
- **1.18.0**（2026-12-20）GitHub 搜索 + 通知；快到期提醒条；7 天柱状图；首页多选模式。
- **1.17.0**（2026-12-20）提交记录与 Releases；分组管理。
- **1.16.0**（2026-12-20）Issues + 新建 Issue；只看星标；清理编译记录；首页「最近用」条（本次移除）。
- **1.15.0**（2026-12-20）换 App 图标；新手引导；操作日志（本次移除）；标签淡入动画；关于页彩蛋。
- **1.14.0**（2026-12-20）排版优化；浅色模式；多把 GitHub 钥匙；编译完成通知。
- **1.13.0**（2026-12-20）去掉卡片右上角重复按钮；首页概览条。
- **1.12.0**（2026-12-20）设置/功能合并成「主菜单」；底部标签变 3 个。
- **1.11.0**（2026-12-20）UI 大改版：底部 4 标签 + 功能中心 + 卡片明面按钮。
- **1.10.0**（2026-12-20）换钥匙页加「权限选择」，自动替换旧钥匙并写备注。
- **1.9.0**（2026-12-20）应用内下载编译产物 IPA；星标；最新提交；仓库置顶。
- **1.8.0**（2026-12-20）GitHub 控制台：账号 / 仓库 / 编译任务 / 重新编译 / 删记录。
- **1.7.0**（2026-12-20）多套空间（本次移除）；主题色；摇一摇清剪贴板；截屏提醒；录屏隐藏；Siri。
- **1.6.0**（2026-12-20）拖拽排序；使用统计（本次移除）；自动锁定超时。
- **1.5.0**（2026-12-20）分享面板保存；置顶；批量导入。
- **1.4.0**（2026-12-20）加密备份；密码生成器；分组；最近使用置顶；TOTP；有效性检测；30 秒清剪贴板；后台打码。
- **1.3.0**（2026-12-19）本地加密存储；到期通知；Siri/快捷指令；通知开关。
- **1.2.0**（2026-12-19）长按图标菜单；URL scheme；搜索；到期徽标；60 秒清剪贴板。
- **1.1.0**（2026-12-19）换新钥匙：应用内建 Token 并自动替换。
- **1.0.0**（2026-12-19）首个版本：一键复制、增删改、剪贴板粘贴、面容锁、三处备份、预置钥匙。
