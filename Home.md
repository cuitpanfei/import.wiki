# 介绍
通用的excel文件转换工具，根据文件网络地址，下载文件到服务器地址，然后解析文件，转换为你给出的对象集合（list）


# 下载

1、[0.0.1-SNAPSHOT](https://github.com/cuitpanfei/import/releases/download/pf-v1.1/import-0.0.1-SNAPSHOT.jar)

基础批量导入，需要严格要求实体类使用注解`@ImportModel` 、`@ModelField`。
如果在每一行转换过程出现问题，将会跳过当前行，转换下一行。

2、[0.0.2-SNAPSHOT](https://github.com/cuitpanfei/import/releases/download/pf-v1.1/import-0.0.2-SNAPSHOT.jar)

基础批量导入，需要严格要求实体类使用注解`@ImportModel` 、`@ModelField`
如果在每一行转换过程出现问题，将会直接抛出异常，终止转换。


# 文档

- [快速开始](QuickStart.md)
