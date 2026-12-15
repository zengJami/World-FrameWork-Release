# World-FrameWork · Unity DLL 版

适用于 Unity 2022.3。包含 Contracts、Rules、Core、Unity Runtime 和仅编辑器加载的 Unity Editor。此包不含源码和示例。

在 Window → Package Manager → + → Add package from git URL 中粘贴以下链接，点击 Add。

    https://github.com/zengJami/World-FrameWork-Release.git#v0.2.2

需要 Jobs 批量筛选时，先装基础包，再添加以下链接。Unity 会解析 Collections 和 Burst 依赖。

    https://github.com/zengJami/World-FrameWork-Release.git?path=/Extensions~/com.world.framework.jobs#v0.2.2

也可从 GitHub Releases 下载 .tgz，用 Add package from tarball 安装。升级时将两个包的版本保持一致。

## 接入项目

- 默认自动引用 DLL。使用 asmdef 时，删除原先指向框架源码程序集的 references。若开启 Override References，在 Assembly References 中添加所需 DLL。仅编辑器程序集可引用 WorldFramework.Unity.Editor.dll。
- 源码版和 DLL 版使用相同包名，不能同时安装。迁移前请备份项目，原脚本和 DLL 的 Unity 资源标识不同，切换后请检查场景、预制体及 ScriptableObject 的脚本绑定。
- 在 **World / 定义库** 点击 **随机 ID** 即可填入 12 位十六进制 ID，可再次生成或手动修改。空白、复制、模板新建均跨类型查重。已有定义的 ID 保持不变。逐帧调试入口为 **Window / World / World Profiler**。
- Unity 2022.3 测试程序集使用 TestAssemblies 时，请在 asmdef 的 precompiledReferences 中显式列出所需 DLL 文件名。
- 同名 XML 文件提供 API 文档提示。手动拷贝 DLL 时，请将 XML 一起保留在相同目录。
