# where-to-study-arch

Arch Linux 下从源码构建 [Where To Study](https://github.com/Nemoyuzx/where_to_study)
的打包仓库。包名为 `where-to-study-git`，跟踪上游 `main` 分支。

## 安装

克隆本仓库后，在仓库根目录执行：

```sh
makepkg -si
```

`makepkg` 会根据 PKGBUILD 自动安装 `cargo`、`nodejs`、`npm`、`webkit2gtk-4.1`
等构建与运行依赖。构建过程会联网下载 npm 与 crates.io 依赖。

这个包跟踪上游最新提交；`pkgver()` 会按 git 提交自动更新版本。改完 PKGBUILD
后记得用 `makepkg --printsrcinfo > .SRCINFO` 同步元数据。

安装后命令为 `where-to-study`，桌面菜单中显示为 “Where To Study”。

## 说明

- 包名 `where-to-study-git` 遵循 Arch 的 VCS 包命名习惯，GitHub 仓库名不受此限制。
  如果以后上传 AUR，AUR 仓库需要使用 `where-to-study-git` 这个名称。
- 本仓库的打包文件按 GPL-3.0-only 分发；应用本体也由上游以同一许可证发布，
  许可证全文见 [LICENSE](./LICENSE)。
