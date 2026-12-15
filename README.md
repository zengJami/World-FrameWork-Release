# World-FrameWork · Unity DLL 版

适用于 Unity 2022.3。包含 Contracts、Rules、Core、Unity Runtime 和仅编辑器加载的 Unity Editor。Samples 提供可选的 Jobs 扩展。DLL 版不含框架源码和 QuickStart 示例。

## 安装与更新

在 **Window → Package Manager → + → Add package from git URL…** 粘贴下方地址，点击 **Add**。已用 `#v0.2.1` 等固定标签安装的项目也可这样切换一次，无需先卸载。

    https://github.com/zengJami/World-FrameWork-Release.git#main

今后选中 **World-FrameWork (DLL)**，点击右上角 **Update**，即可获取发行仓库 `main` 分支的最新提交。Unity 会在 `Packages/packages-lock.json` 记录实际安装的提交。请将此文件和 `Packages/manifest.json` 一起纳入版本管理。

如需固定版本，将地址末尾的 `#main` 换为 `#v0.2.3` 等已发布标签。**Update** 只会检查所选标签。也可下载 GitHub Releases 的 `.tgz`，通过 **Add package from tarball** 安装。

## 从 Samples 安装 Jobs 扩展

1. 选中 **World-FrameWork (DLL)**，点击 **Samples → Jobs 扩展 → Import**。
2. 确认后由 Package Manager 安装 **World-FrameWork Jobs (DLL)** 并解析 Collections 和 Burst 依赖。若已关闭提示，可从 **World → Jobs 扩展** 重新打开。已有同版本扩展时沿用原包。样例中的 `com.world.framework.jobs.tgz` 也可用于本地安装。
3. 使用 `#main` 的项目先更新基础包，再对 Jobs 包单独点击 **Update**，确认两者版本一致。使用固定标签时，两包都保留指定版本。需要手动添加 Jobs 时仍可使用以下 Git 地址。

    https://github.com/zengJami/World-FrameWork-Release.git?path=/Extensions~/com.world.framework.jobs#main

默认串行。安装或更新都不会覆盖已有的 `WorldServices.ScannerFactory`。需要并行筛选整数期限时，在驱动器打开会话前设置 `WorldServices.ScannerFactory = () => new JobDueScanner()`，并在 `WorldSessionDriver` 勾选 **Use Registered Scanner**。相关命名空间为 `WorldFramework.Unity` 和 `WorldFramework.Unity.Jobs`。

## 接入项目

- 默认自动引用 DLL。使用 asmdef 时，删除原先指向框架源码程序集的 references。若开启 Override References，在 Assembly References 中添加所需 DLL。仅编辑器程序集可引用 WorldFramework.Unity.Editor.dll。
- 源码版和 DLL 版使用相同包名，不能同时安装。迁移前请备份项目，原脚本和 DLL 的 Unity 资源标识不同，切换后请检查场景、预制体及 ScriptableObject 的脚本绑定。
- 在 **World / 定义库** 点击 **随机 ID** 即可填入 12 位十六进制 ID，可再次生成或手动修改。空白、复制、模板新建均跨类型查重。已有定义的 ID 保持不变。逐帧调试入口为 **Window / World / World Profiler**。
- Unity 2022.3 测试程序集使用 TestAssemblies 时，请在 asmdef 的 precompiledReferences 中显式列出所需 DLL 文件名。
- 同名 XML 文件提供 API 文档提示。手动拷贝 DLL 时，请将 XML 一起保留在相同目录。
