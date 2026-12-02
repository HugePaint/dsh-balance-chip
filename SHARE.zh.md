> 本文件在仓库中名为 `SHARE.zh.md`。

# 分享给别人

这个插件从 1.2.0 起是**标准 DSH npm 插件**，推荐让对方从 **插件面板** 安装；`install.py` 作为备用路径保留（脚本装进去的包不会被记成 profile 依赖，之后从面板装任何插件时 pnpm 会把它当多余依赖清掉）。

把下面的正文连同附件（zip / 目录 / `.tgz` 都可以）发给对方即可。**不需要知道对方用的是桌面应用还是 `dsh web`** —— 面板会装进当前 profile，脚本会自动识别所有 profile。

---

## 转发正文 A：对方自己动手（推荐，可直接复制）

> 给你一个 DSH 小插件：**在侧边栏左下角、头像上方显示两行** —— 实时账户余额，以及当前计费时段（高峰 / 空闲）和它几点结束。点余额行打开用量页，点时段行打开计费说明。
>
> 装法（推荐插件面板）：
>
> 1. 解压 `dsh-balance-chip-<版本>.zip`，得到 `dsh-balance-chip/` 目录，记下它的**绝对路径**
> 2. 打开 DSH 的 **插件 → 添加插件 → 安装第三方插件**
> 3. 把那个绝对路径填进去（例如 `C:\Users\你\Downloads\dsh-balance-chip`），确认安装、启用
> 4. 让插件生效：先按 `Ctrl+R` 刷新；没变化就把 DSH **完全退出**再打开（macOS `⌘Q`，关窗口不算退出）
>
> 装好后看**侧边栏左下角、头像上方**：会出现「余额 ¥xx.xx」和「空闲 09:00 结束」（高峰时是「高峰 12:00 结束」）。
>
> 面板装的是**目录链接**，所以解压出来的目录别删。
>
> 卸载：插件面板里移除即可；如果当初是用脚本装的，在目录里跑 `python3 install.py --uninstall`。

---

## 转发正文 B：让对方把附件交给自己的 AI 助手（省事）

> 附件是一个 DSH 插件（`dsh-balance-chip-<版本>.zip`），帮我装上。
>
> 解压后目录里有 `AGENT-INSTALL.md`，那是给你看的安装指南：里面有环境检查、离线校验（`node test-client.cjs .` / `node test-peak.cjs .`）、面板与脚本两条安装路径、激活方式、验证方法、故障排查和回滚步骤。按它执行即可。
>
> 提醒两点：装完需要刷新或重启 DSH 才会显示；如果我是用 API Key 而不是 DeepSeek 账号登录，余额那行会显示「未登录」，这是正常的。

---

## 包里有什么

| 文件 | 给对方看 / 用 |
|---|---|
| `package.json`、`lib/`、`cordis.patch.yml` | 插件本体（`dsh.bundle.patch` 指向本包的 patch，装上即插入 `balance-chip` 行） |
| `AGENT-INSTALL.md` / `.zh.md` | **给 AI 助手**的安装指南（校验 → 安装 → 激活 → 回报 → 回滚，中 / 英） |
| `README.md` / `README.zh.md` | 完整说明：功能、时段规则、config、实现要点、测试 |
| `SHARE.zh.md` | 本文件（转发正文） |
| `install.py` | **备用**安装 / 卸载脚本（不声明 profile 依赖，会被面板安装时的 pnpm 清理） |
| `test-client.cjs`、`test-peak.cjs` | 离线测试，对方可先跑一遍确认没被改坏 |

从面板安装时，DSH 会把包记进该 profile 的 `dsh.profile.bundles` 与 `dependencies`，并启用它；不需要手改任何 profile 文件。

## 备用路径：`install.py`

脚本只做三件事：扫描 `$DSH_HOME/profiles/`（默认 `~/.dsh/profiles/`）下所有含 `package.json` 的 profile → 把 4 个文件复制进 `<profile>/node_modules/dsh-balance-chip/` → 在 `<profile>/cordis.patch.yml` 末尾追加一条 `insert` 条目。不碰 profile 的 `package.json` 和 bundle 列表，不联网，不读凭据，幂等。

```bash
python3 install.py --list              # 只看检测到哪些 profile
python3 install.py --profile web       # 只装 web
python3 install.py --profile desktop   # 只装桌面版
python3 install.py --uninstall         # 摘掉条目
python3 install.py --purge             # 连包一起删
```

⚠️ 这样装出来的包**不是** profile 依赖。之后只要从插件面板安装/升级任何插件，pnpm 就会把它当多余包移到 `node_modules/.ignored/`，插件随之消失。长期使用请走面板。

## 对方需要什么

- **面板路径**：什么都不用装（不需要 Python、不需要 Node）。
- **脚本路径**：需要 **Python 3**（macOS / 多数 Linux 自带；Windows 用 `python`）。
- **可选 Node.js**：只用来跑离线测试。

## 已知前提

- 插件读取的是 **DeepSeek 账号**的余额（走 `account` Remote），和「设置 → 账号」里显示的是同一个数。
- 用的是 **API Key / 第三方 provider** 而不是 DeepSeek 账号时，余额行会显示 `未登录`，这是预期行为；峰谷行不受影响。
- 峰谷时段按 DeepSeek 开放平台的公开规则推算（北京时间、工作日 09:00–12:00 / 14:00–18:00 为高峰，节假日与周末全天空闲），**以官方「模型 & 价格」页为准**。
