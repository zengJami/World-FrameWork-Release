# World-FrameWork Jobs · Unity DLL 版

在 Unity Package Manager 选中 **World-FrameWork (DLL)**，点击 **Samples → Jobs 扩展 → Import**，确认安装。若已关闭提示，可从 **World → Jobs 扩展** 重新打开。已有同版本扩展时沿用原包。样例中的 `com.world.framework.jobs.tgz` 也可用于本地安装。

扩展依赖 Collections 和 Burst。使用 Git `#main` 时，先更新基础包，再对 Jobs 扩展点击 **Update**。使用固定标签时，两包需同步更换标签。

默认串行，安装和更新不会覆盖已有的 `WorldServices.ScannerFactory`。需要并行筛选整数期限时，在会话打开前设置 `WorldServices.ScannerFactory = () => new JobDueScanner()`，并在 `WorldSessionDriver` 勾选 **Use Registered Scanner**。相关命名空间为 `WorldFramework.Unity` 和 `WorldFramework.Unity.Jobs`。每个会话独立持有并释放扫描器。

当基础包与扩展均含 `IWorldJobBackend` 接口时，可显式使用 `new JobDueScanner(useBurst: true, batchSize: 64, minimumBatchSize: 256)` 启用批量计量、速率、分配及独立收支。按宿主实测设置门槛和 `Kinds`。旧的零至两参数用法继续用于期限筛选。
