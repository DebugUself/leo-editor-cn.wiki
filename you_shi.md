# 幼狮模式

欢迎, 幼狮!

## 预告
如果你想先以非 Leo 编辑器翻译文档, 请继续阅读.

如果你已掌握 Leo 的 rst3 命令, 请前往 [宗师模式](https://github.com/DebugUself/leo-editor-cn/wiki/zong_shi).

## 定文
- 在 [Leo 文档](http://leoeditor.com/leo_toc.html), 找寻你想翻译的文章
- 在 [issue](https://github.com/DebugUself/leo-editor-cn/issues) 和 [中文文档](http://du.zoomquiet.io/leo-editor-cn/) 中, 搜索是否已有人翻译
- 如果没有, 新建一个 issue (title 为文档标题. 如 ``A Brief Summary of Leo``)

## 翻译
- Fork 此仓库, 从 master 分支上 git checkout -b translate 一个新的 translate 分支来翻译文章.
- 选择 ``/docs`` 文件夹对应 .md 文件翻译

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