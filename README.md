# florilege-repo

Florilege（venusowl.florilege）自建 apt 仓。本地 LAN 伺服 18899 端口，GitHub 侧为白名单镜像（39 deb）。

## 目录结构

- `dists/` — Release/Packages 索引
- `pool/` — deb 文件池

## 包的分类（2026-12-11 rikka 拍板，装机验收教训）

仓库里的包分两类，装法不同：

1. **前缀无关包**（纯 Java jar、脚本、数据文件）——可直接装，内置 Termux 与官方 Termux 通用。
2. **含原生二进制的包**（内部路径写死 `@TERMUX_PREFIX@`，即 `./data/data/com.termux/...`）——**必须**用 termux-package-builder 以 app 前缀（`/data/data/venusowl.florilege/files/usr`）重建，官方 Termux 前缀包装不进内置 Termux。

### 撞过的坑（2026-12-11 装机验收）

openjdk-21 / kotlin / d8 三包是 fetch-termux.py 抓的官方 Termux 前缀包，内置 Termux 里 dpkg 报：

```
unable to stat './data/data/com.termux' (which was about to be installed): Permission denied
```

25 包全挂、dpkg --audit 干净——app 无权限创建该路径。这三包已归入「手机侧编译链」单，用 termux-package-builder 以 app 前缀重建后换仓；重建完成前不可用于内置 Termux。
