# Grav for TOS

Grav builds websites from Markdown files and includes a browser administration interface. Install the package for your NAS architecture on TOS 7 with Docker Engine.

1. On a restricted network, open Grav from the TOS desktop or visit `http://NAS_IP:19178/`. Follow the administrator setup prompt and keep the chosen credentials private.
2. Open `/admin`, create a page, and review the public page URL. The container keeps the site content and accounts under `/config`. Markdown files can also be managed using Grav's documented `user/pages` directory.
3. Back up the Docker volume mounted at `/config`, including the account, page, theme and configuration files. Verify TOS data options before uninstalling or reinstalling. Use TLS before making an administrator sign-in available outside a trusted network.

This package uses the LinuxServer.io image. The image starts its supervisor with root privileges to set volume permissions and load packaged modules. The web and PHP workers use the image's `abc` account with UID/GID `1000:1000`. Review upstream theme and plugin behavior before enabling additional integrations or installing packages.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从可信的受限网络打开桌面入口，或访问 `http://NAS_IP:19178/`。跟随提示完成管理员设置。在 `/admin` 创建页面后，访问页面地址检查结果。

站点配置、账号及页面内容放在 `/config` 对应的 Docker 卷。可按 Grav 文档管理 `user/pages` 下的 Markdown 文件。卸载或重装前请备份该卷并核对 TOS 数据选项。对受信网络之外的用户开放管理员登录前，请配置 TLS。

[Upstream / 上游项目](https://getgrav.org/) · [LinuxServer image / 镜像文档](https://docs.linuxserver.io/images/docker-grav/) · [License / 许可证](https://github.com/getgrav/grav/blob/develop/LICENSE.txt)

[Privacy policy / 隐私政策](PRIVACY.md)
