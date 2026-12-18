# Cromaleta 简体中文版

**[下载 Windows x64 中文免安装版](https://github.com/yaoiyiXu/cromaleta-zh-CN/releases/download/v0.4.0-zh-CN/Cromaleta-0.4.0-zh-CN-Portable.zip)** · [图文上手教程](docs/QUICKSTART.md) · [版本与校验值](https://github.com/yaoiyiXu/cromaleta-zh-CN/releases/latest)

下载 ZIP 后选择 **全部解压**，双击 **Cromaleta.exe** 即可使用。无需安装 .NET。

基于 [sleepyyhctrr/cromaleta v0.4.0](https://github.com/sleepyyhctrr/cromaleta/tree/v0.4.0) 的 Windows 11 x64 桌面应用汉化版。可在文件资源管理器中为文件夹设置颜色、图标与封面，并通过历史记录撤销。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/library-dark.png">
  <img src="docs/images/library-light.png" alt="简体中文图标库，内置 110 款设计，右侧可预览图标并调整颜色、质感和符号">
</picture>

首次打开默认使用简体中文。在 **设置 → 语言** 中可切换到英语或西班牙语。图标库支持用“场记板”“照片”等中文词语检索，符号选择器也支持中文搜索。自建预设和导入图标保留原名。

## 中文界面预览

| 快速上色 | 新建个性化文件夹 |
| :---: | :---: |
| ![为“旅行照片”选择相机图标，预览更换前后的效果](docs/images/quick-paint.png) | ![在“视频项目”中新建“剪辑工程”文件夹，选用电影场记板造型](docs/images/new-folder.png) |

| 设计工作室 | 拟物造型 |
| :---: | :---: |
| ![调整“极光”的渐变角度、材质和光照，预览不同尺寸的图标](docs/images/studio.png) | ![在深夜靛蓝主题下预览电影场记板和其他拟物造型](docs/images/shapes.png) |
| **色轮与调色板** | **符号选择器** |
| ![从色轮选择主色，生成五种邻近色并保存为调色板](docs/images/palettes.png) | ![从 364 个符号中用中文、英文或西班牙文搜索](docs/images/symbols.png) |

<details>
<summary>查看语言和主题设置</summary>

![设置页选中了简体中文和暖沙主题](docs/images/settings.png)

对比图标库的[浅色主题](docs/images/library-light.png)和[深夜靛蓝主题](docs/images/library-dark.png)。

</details>

## 从源码运行

准备 Windows x64 版 [.NET 10 SDK](https://dotnet.microsoft.com/zh-cn/download/dotnet/10.0)。项目的 [global.json](global.json) 指定了 10.0.405 及版本选择规则。在仓库根目录打开 PowerShell。

```powershell
dotnet restore .\src\Studio.App\Studio.App.csproj --locked-mode
dotnet run --project .\src\Studio.App\Studio.App.csproj -c Release --no-restore
```

## 发布便携版

以下命令将图形界面程序和运行时发布到一个新目录。首次发布可能需要联网。

```powershell
dotnet publish .\src\Studio.App\Studio.App.csproj -c Release -r win-x64 --self-contained true -o .\portable
if ($LASTEXITCODE -eq 0 -and !(Test-Path -LiteralPath .\portable\portable.flag)) {
    New-Item -ItemType File -Path .\portable\portable.flag
}
```

打开 `portable\Cromaleta.exe`。移动时请保留整个目录。便携模式下的 `data` 文件夹包含设置和本地操作历史，请勿上传。首次试用建议选择空文件夹，在“历史记录”中验证还原效果。

## 修改翻译

主要译文位于 [Chinese.cs](src/Studio.App/Chinese.cs)。例如，修改 `["My folders"] = "我的文件夹",` 右侧的中文并重新编译即可调整导航文案。含变量的提示分布在各个界面文件中，翻译时应保留变量名。更多细节见[汉化说明](README.zh-CN.md)。

汉化范围为图形界面。命令行工具、部分底层错误消息和在线发布说明保留原语言。切换到上游官方版本可能使界面恢复为原语言。

## 来源与许可

上游提交为 [98b52e5](https://github.com/sleepyyhctrr/cromaleta/commit/98b52e55317c21e7ef898d8b642a989b7e131980)。保留原项目的 [MIT 许可证](LICENSE)和[第三方声明](THIRD_PARTY.md)。此仓库包含源码及构建所需的资源，不包含安装包或个人数据。
