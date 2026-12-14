# florilege-repo

Florilege（venusowl.florilege）自建 apt 仓。本地 LAN 伺服 8899 端口，GitHub 侧为白名单闭包镜像。

## 目录结构

- `dists/` — Release/Packages 索引
- `pool/` — deb 文件池（单文件 ≤100MB）
- 超 100MB 的 deb 不放进池，挂在 Releases 下，索引 Filename 直接指向下载地址

## 包的分类（2026-12-11 rikka 拍板，装机验收教训）

仓库里的包分两类，装法不同：

1. **前缀无关包**（纯 Java jar、脚本、数据文件）——可直接装，内置 Termux 与官方 Termux 通用。
2. **含原生二进制的包**（内部路径写死 `@TERMUX_PREFIX@`，即 `./data/data/com.termux/...`）——**必须**用 termux-package-builder 以 app 前缀（`/data/data/venusowl.florilege/files/usr`）重建，官方 Termux 前缀包装不进内置 Termux。

### 已换仓的包（2026-12-15）

openjdk-21（主包 / -source / -x）已用 termux-package-builder 以 app 前缀重建；d8、kotlin 已解包改前缀重打（wrapper 脚本全部指向 `/data/data/venusowl.florilege`，零 com.termux 残留）。

**注意：这三个包带 `venusowl.florilege` 前缀、只在我们的内置 Termux（venusowl.florilege）里能用——不是通用 Termux 包，别拿去装官方 Termux。**

### 撞过的坑（2026-12-11 装机验收）

openjdk-21 / kotlin / d8 三包原先是 fetch-termux.py 抓的官方 Termux 前缀包，内置 Termux 里 dpkg 报：

```
unable to stat './data/data/com.termux' (which was about to be installed): Permission denied
```

25 包全挂、dpkg --audit 干净——app 无权限创建该路径。之后以 app 前缀重建换仓（见上）。
