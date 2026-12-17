# Cromaleta 简体中文版

基于 [sleepyyhctrr/cromaleta v0.4.0](https://github.com/sleepyyhctrr/cromaleta/tree/v0.4.0) 的 Windows 11 x64 桌面应用汉化版。可在文件资源管理器中为文件夹设置颜色、图标与封面，并通过历史记录撤销。

首次打开默认使用简体中文。在 **设置 → 语言** 中可切换到英语或西班牙语。图标库支持用“场记板”“照片”等中文词语检索，符号选择器也支持中文搜索。自建预设和导入图标保留原名。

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
