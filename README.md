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

## 自动检查

仓库每周一自动在 Arch 容器中执行一次 `makepkg`，推送或手动触发时也会运行。
构建失败时，GitHub 会向工作流创建者发送失败通知（可在 GitHub 通知设置中确认
已经开启 Actions 通知）。上游更新导致打包失效时，无需定期手动检查。

GitHub 会在仓库长期无活动后暂停定时工作流；收到相关邮件后，在 Actions 页面
手动点击一次 “Run workflow” 即可恢复。

## 说明

- 包名 `where-to-study-git` 遵循 Arch 的 VCS 包命名习惯，GitHub 仓库名不受此限制。
  如果以后上传 AUR，AUR 仓库需要使用 `where-to-study-git` 这个名称。
- 本仓库的打包文件按 GPL-3.0-only 分发；应用本体也由上游以同一许可证发布，
  许可证全文见 [LICENSE](./LICENSE)。
