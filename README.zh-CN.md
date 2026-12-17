# Cromaleta 0.4.0 简体中文界面

本地修改基于 [官方源码 v0.4.0](https://github.com/sleepyyhctrr/cromaleta/tree/v0.4.0)，沿用 MIT 许可证。

在 Windows 11 x64 上使用 .NET 10 SDK 和 PowerShell。从解压目录运行以下命令即可构建应用。首次恢复依赖可能需要联网。

~~~powershell
dotnet restore src/Studio.App/Studio.App.csproj --locked-mode
dotnet build src/Studio.App/Studio.App.csproj -c Release --no-restore
~~~

- 中文文案与图标译名见 src/Studio.App/Chinese.cs。带变量的提示在各自界面文件里。
- 设置和语言偏好见 Pages.cs 与 Workspace.cs。没有语言标记时默认使用简体中文，保留英语、西班牙语。
- 图标库与符号搜索见 Library.cs 和 Symbols.cs。预设、用户命名、分类键和收藏键独立处理。
- 本地交付的便携版使用 Roslyn 5 编译界面代码，保留官方编译的 WPF 资源和 .NET 运行时。使用 SDK 从源码构建的文件字节可能有所不同。
- 本地验证涵盖启动、页面渲染、切换语言及保存设置、图标中文检索、新建文件夹与快速上色窗口，并在临时目录验证图标应用和撤销。未运行上游完整测试套件。
