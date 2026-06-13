# Windows-Reinstall

记录使用 U 盘重装 Windows 的流程，当前方案基于 [Ventoy](https://www.ventoy.net/cn/index.html) 制作启动盘。

## 准备工作

- 一个容量足够的 U 盘，建议 8GB 或更大。
- Windows ISO 镜像文件。
- Ventoy 启动盘制作工具。

> 注意：使用 Ventoy 写入 U 盘时会格式化 U 盘，请提前备份其中的数据。

## 制作 Windows 启动 U 盘

Ventoy 是一个开源的可启动 U 盘制作工具。安装完成后，只需要把 ISO 文件复制到 U 盘中，就可以从 U 盘启动并选择对应镜像安装系统。

1. 打开 [Ventoy 下载页](https://www.ventoy.net/cn/download.html)。
2. 下载 Windows 版本的压缩包。

   也可以通过南京大学镜像站下载最新 Release：

   [南京大学镜像站 Ventoy LatestRelease](https://mirrors.nju.edu.cn/github-release/ventoy/Ventoy/LatestRelease/)

3. 解压压缩包，运行 `Ventoy2Disk.exe`。
4. 在工具中选择目标 U 盘，并执行安装。

## 获取 Windows ISO 镜像

推荐优先从 Microsoft 官方网站下载：

- [Windows 11 下载页面](https://www.microsoft.com/zh-cn/software-download/windows11)

也可以从第三方 MSDN 镜像站获取 ISO，例如：

- [MSDN Windows 11 镜像页面](https://msdn.sjjzm.com/win11.html)

使用第三方镜像时，建议确认文件来源可信，并在条件允许时校验文件哈希。

## 复制 ISO 到 U 盘

Ventoy 安装完成后，U 盘会出现一个可直接存放文件的分区。将下载好的 `.iso` 文件复制到该分区即可。

复制完成后，可以从目标电脑的启动菜单选择 U 盘启动，然后在 Ventoy 菜单中选择对应的 Windows ISO 镜像。

## 后续计划

- 研究远程安装系统的 inventory 管理。
- 搭建 PXE 服务器，实现局域网批量装机。
