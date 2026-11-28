# mp4zip-extract-android

> 本项目代码由 AI 辅助生成，功能设计、测试与校验均由作者完成。

从伪装成 mp4 的文件中提取内嵌 zip 的 Android 工具。

## 项目来源

该项目企划与来源来自于我的另一个仓库 是一个面向linux或手机上Termux的教程[文档](https://github.com/Mo-QianQian/gitcode/blob/main/%E5%AE%89%E5%8D%93%E6%89%8B%E6%9C%BA%E9%80%9A%E8%BF%87termux%E6%8F%90%E5%8F%96%E6%B7%B7%E6%B7%86mp4%E5%86%85%E5%B5%8Czip%E6%96%B9%E6%B3%95.txt)

## 用途

- 从 mp4 文件中提取内嵌的 zip 压缩包
- 支持 10GB+ 大文件流式提取
- 提取结果自动保存到系统 Download 目录
- 附 Termux 命令行提取方案

## 下载

前往 [Releases](https://github.com/Mo-QianQian/mp4zip-extract-android/releases/tag/v1.0.0) 下载 APK。

> 当前为 debug 签名，安装时可能需要允许"未知来源"。

## 使用

1. 安装 APK
2. 打开应用，选择伪装成 mp4 的源文件
3. 等待提取完成，结果在 Download 目录

## 说明

提取出的 zip 与原始 zip 的 SHA256 对不上属于正常现象——文件尾部带有 mp4 垃圾数据，不影响解压与正常使用。

目前明确支持提取 zip，对于 tar.gz / 7z / rar 等格式支持性未知。

## 许可证

MIT
