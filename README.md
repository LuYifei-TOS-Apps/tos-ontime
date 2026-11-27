# Ontime for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open Ontime from the TOS desktop or visit `http://<NAS IP>:19502` on a trusted event network. Create a rundown, add timed events and open a timer view to cue the show.

The OSC mappings are UDP ports `19503 → 8888` and `19504 → 9999`. Set the addresses and ports for connected equipment in the Ontime integration settings. Projects, assets and settings are stored under `/Volume<N>/DockerAppData/ontime/ontime/` on the volume selected at installation. Stop the app before copying that folder and keep a backup before using **Delete data**.

Ontime is licensed under GNU GPL v3 or later. [Upstream documentation](https://docs.getontime.no/) · [Source](https://github.com/cpvalente/ontime/tree/v4.16.0) · [License](LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

在已安装 Docker Engine 的 TOS 7 上选择对应架构的安装包。从 TOS 桌面打开 Ontime，或在可信活动网络访问 `http://<NAS IP>:19502`。新建流程表、添加带时长的环节，再打开计时界面提示演出进度。

OSC 使用 UDP 端口映射 `19503 → 8888` 和 `19504 → 9999`。在 Ontime 集成设置中配置设备地址和端口。项目、素材和设置保存在安装卷的 `/Volume<N>/DockerAppData/ontime/ontime/`。请停用应用后备份该目录，再选择 **删除数据** 卸载。

Ontime 采用 GNU GPL v3 或更新版本。[上游文档](https://docs.getontime.no/) · [源代码](https://github.com/cpvalente/ontime/tree/v4.16.0) · [许可证](LICENSE) · [隐私政策](PRIVACY.md)
