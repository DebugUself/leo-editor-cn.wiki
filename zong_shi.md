# 宗狮模式

欢迎, 宗狮!

## 预告

想必你已知道, 如何使用 Leo 翻译文档~

如果已忘记, 请移步: [Creating Documents from Outlines](http://leoeditor.com/tutorial-rst3.html)

宗狮模式, 只有翻译环节与幼狮模式不同.

## 定文
- 在 [Leo 文档](http://leoeditor.com/leo_toc.html), 找寻你想翻译的文章
- 在 [issue](https://github.com/DebugUself/leo-editor-cn/issues) 和 [中文文档](http://du.zoomquiet.io/leo-editor-cn/) 中, 搜索是否已有人翻译
- 如果没有, 新建一个 issue (title 为文档标题. 如 ``A Brief Summary of Leo``)

## 翻译
- 打开主文件: leo-editor-cn/LeoDocs.leo
- 选择对应文章翻译
- 输入 rst3 命令

## 本地启动
- 安装 [Fabric](http://www.fabfile.org/)
- 编译: ``fab build``
- 预览: ``fab serve``

## 发布
- ``fab pub``
- 发 PR
    - 翻译完成，把 translate 分支发送 Pull Request，PR 的标题为所翻译文章的中文标题，内容请注明对应的 Issue 链接，方便进行管理。: ) 注意：发 PR 的时候请注意检查，一个 PR 只能有一篇文章，切勿两篇或多篇 合并到一个 PR。

## 校对
[校对模式](https://github.com/DebugUself/leo-editor-cn/wiki/how2proof)