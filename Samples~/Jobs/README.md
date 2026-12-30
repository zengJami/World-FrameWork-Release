# Jobs 扩展

导入后点击 **安装**。如果错过提示，可从 **World → Jobs 扩展** 重新打开。基础包使用 Git 安装时，扩展沿用同一发行库及分支或版本标签。本地源码使用同一仓库下的 `Extensions~/com.world.framework.jobs`。压缩包安装使用本目录随附的 `com.world.framework.jobs.tgz`。Unity Package Manager 会解析 Collections 1.2.4 和 Burst 1.8.21，首次获取这两个依赖可能需要联网。

在 Package Manager 中确认 **World-FrameWork Jobs** 与基础包版本一致。已装独立扩展时不会再加载一份程序集。使用 Git 分支的项目以后先更新基础包，再对 Jobs 点击 **Update**。卸载请在 Package Manager 中移除 Jobs，删除示例目录不会卸载扩展。

## 对照一次筛选

在安装扩展后，将下列片段放入项目的主线程方法。期限为 5 和 2 的两项已到期，结果按输入顺序返回下标 1、2。将 `useBurst` 改为 `true` 可对照 Burst 路径。

```csharp
using var scanner = new WorldFramework.Unity.Jobs.JobDueScanner(useBurst: false, batchSize: 64);
var output = new int[3];
var result = scanner.Select(new long[] { 8, 5, 2 }, 5, output);
UnityEngine.Debug.Assert(result.Ok && result.Value == 2 && output[0] == 1 && output[1] == 2);
```

## 让会话使用 Jobs

默认继续串行。要让场景驱动器使用 Jobs，在其打开会话前设置工厂，并在驱动器上勾选 **Use Registered Scanner**。每个会话应单独创建并持有一个扫描器。

```csharp
WorldFramework.Unity.WorldServices.ScannerFactory =
    () => new WorldFramework.Unity.Jobs.JobDueScanner(useBurst: false, batchSize: 64);
```

使用源码包和 asmdef 时，引用 `WorldFramework.Unity.Jobs` 和所需的框架程序集。DLL 包开启 Override References 时，添加对应的 DLL。上例只启用整数期限筛选。0.4.0 还可通过三参数构造函数 `new JobDueScanner(true, 64, 256)` 启用批量数值作业，最终确认仍由会话执行。
