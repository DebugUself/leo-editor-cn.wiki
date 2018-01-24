# 如何翻译

## 定文
- 在 Leo 文档 页, 找寻你想翻译的文章
- 在 issue 中, 查看是否已有人翻译
- 如果没有, 新建一个 issue (title 为文档标题. 如 ``A Brief Summary of Leo``)

## 翻译
- Fork 此仓库, 从 master 分支上 git checkout -b translate 一个新的 translate 分支来翻译文章.
- Leo 用户
    - 打开主文件: leo-editor-zh/LeoDocs.leo
    - 选择对应文章翻译
    - 输入 rst3 命令
- 未熟练使用 Leo 用户
    - 选择 ``/docs`` 文件夹对应 .md 文件翻译

## 本地启动
- 安装 Fabric
- 编译 ``fab build``
- 预览 ``fab serve``

## 发布
- ``fab pub``
- 发 PR
    - 翻译完成，把 translate 分支发送 Pull Request，PR 的标题为所翻译文章的中文标题，内容请注明对应的 Issue 链接，方便进行管理。: ) 注意：发 PR 的时候请注意检查，一个 PR 只能有一篇文章，切勿两篇或多篇 合并到一个 PR。