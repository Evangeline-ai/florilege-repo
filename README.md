# florilege-repo

Florilege（venusowl.florilege）自建 apt 仓。8899 端口为全量池（本地 LAN）；GitHub 侧为白名单镜像（71 deb，20261215-1）。

**注意：本仓的包带 venusowl.florilege 前缀，只在 Florilege 的内置 Termux 能用，不是通用 Termux 包。**

## 目录结构

- `dists/` — Release/Packages 索引
- `pool/` — deb 文件池
- 超大包（>100MB，如 openjdk-21 主包）走 GitHub Release 资产，索引 Filename 直接指向下载地址，apt 照常装

## 当前内容（20261215-1）

- 白名单闭包 71 deb（clang / libllvm / lldb / mlir / kotlin / openjdk-21 / d8 / ecj / gradle / git 闭包）
- d8_37.0.0_all、kotlin_2.5.0_all、openjdk-21 三包（主包 / -source / -x）为 app 前缀重建版——wrapper 指向 /data/data/venusowl.florilege，零 com.termux 残留
- 前缀无关包（纯 Java jar、脚本）与官方 Termux 通用
