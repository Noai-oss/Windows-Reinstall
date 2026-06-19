# Windows-Reinstall

记录使用 U 盘重装 Windows 的流程，当前方案基于 [Ventoy](https://www.ventoy.net/cn/index.html) 制作启动盘。

## 1. 准备工作

- 一个容量足够的 U 盘，建议 8GB 或更大。
- Windows ISO 镜像文件。
- Ventoy 启动盘制作工具。

> 注意：使用 Ventoy 写入 U 盘时会格式化 U 盘，请提前备份其中的数据。

## 2. 制作 Windows 启动 U 盘

Ventoy 是一个开源的可启动 U 盘制作工具。安装完成后，只需要把 ISO 文件复制到 U 盘中，就可以从 U 盘启动并选择对应镜像安装系统。

1. 打开 [Ventoy 下载页](https://www.ventoy.net/cn/download.html)。
2. 下载 Windows 版本的压缩包。

   也可以通过南京大学镜像站下载最新 Release：

   [南京大学镜像站 Ventoy LatestRelease](https://mirrors.nju.edu.cn/github-release/ventoy/Ventoy/LatestRelease/)

3. 解压压缩包，运行 `Ventoy2Disk.exe`。
4. 在工具中选择目标 U 盘，并执行安装。

## 3. 获取 Windows ISO 镜像

推荐优先从 Microsoft 官方网站下载：

- [Windows 11 下载页面](https://www.microsoft.com/zh-cn/software-download/windows11)

也可以从第三方 MSDN 镜像站获取 ISO，例如：

- [MSDN Windows 11 镜像页面](https://msdn.sjjzm.com/win11.html)

使用第三方镜像时，建议确认文件来源可信，并在条件允许时校验文件哈希。

## 4. 复制 ISO 到 U 盘

Ventoy 安装完成后，U 盘会出现一个可直接存放文件的分区。将下载好的 `.iso` 文件复制到该分区即可。

复制完成后，可以从目标电脑的启动菜单选择 U 盘启动，然后在 Ventoy 菜单中选择对应的 Windows ISO 镜像。

## 5. 注意事项

### 5.1 处理 Security Violation 错误

如果 BIOS 中开启了安全启动（Secure Boot），首次从 Ventoy 启动时可能会出现以下错误：

```
Verification failed: (0x1A) Security Violation
```

有两种处理方式：

- **关闭安全启动**：进入 BIOS，关闭 Secure Boot，保存并重新启动。
- **导入证书**：在错误界面点击 OK，选择 `Enroll Key From Disk`，然后选择 U 盘中的 `.cer` 文件，继续即可。

> 详细说明参考：[Ventoy 安全启动文档](https://www.ventoy.net/cn/doc_secure.html)

### 5.2 无网络驱动时的离线安装

在 Windows 安装过程中，部分机型可能会要求连接网络。如果没有无线网卡驱动，可以先跳过网络设置完成离线安装，进入系统后再通过有线连接共享手机流量完成系统更新。

具体步骤：

1. 在要求连接网络的界面，按 `Shift + F10` 打开命令提示符（部分笔记本可能需要按 `Shift + Fn + F10`）。
2. 键入 `oobe\bypassnro`，按 Enter 键。系统将自动重启并重新开始设置流程。
3. 重新选择区域和键盘布局。
4. 在"让我们将您连接到网络"界面，选择"我没有互联网"。
5. 在下一个界面选择"有限设置继续"，完成后续设置即可。

> 详细说明参考：[Intel NUC 离线安装指南](https://www.intel.cn/content/www/cn/zh/support/articles/000092599/intel-nuc.html)

## 6. 后续计划

- 研究远程安装系统的 inventory 管理。
- 搭建 PXE 服务器，实现局域网批量装机。
