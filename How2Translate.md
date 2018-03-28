# 翻译指北

为了更好的参与翻译, 请参照如下流程

## 流程概述
1. [建立工程基础](https://github.com/DebugUself/leo-editor-cn/wiki/How2Translate#建立工程基础)
    - Fork 仓库 并 Clone 到本地
    - 与原始仓库保持同步
    - 新建翻译分支
2. [翻译](https://github.com/DebugUself/leo-editor-cn/wiki/How2Translate#%E7%BF%BB%E8%AF%91)
3. [编译](https://github.com/DebugUself/leo-editor-cn/wiki/How2Translate#%E7%BC%96%E8%AF%91)
4. [提交 PR](https://github.com/DebugUself/leo-editor-cn/wiki/How2Translate#%E6%8F%90%E4%BA%A4-pr)

## 流程详述

### 建立工程基础

#### Fork 仓库 并 Clone 到本地

- Fork 本仓库
    - 在 [仓库主界面](https://github.com/DebugUself/leo-editor-cn) 上，点击 `Fork`
- 获取你 Fork 后的仓库地址 
    - 打开你自己 Fork 后的仓库界面，点击 `Clone or download`, 复制仓库地址
- 将仓库 Clone 到本地
    - 克隆仓库至本地, 如 `git clone https://github.com/OMlalala/leo-editor-cn.git`
        - `https://github.com/OMlalala/leo-editor-cn.git` 替换成 你 Fork 后的仓库地址 
    - 切换至仓库目录下 `cd leo-editor-cn`

#### 与原始仓库保持同步

- 前往 [官方仓库](https://github.com/DebugUself/leo-editor-cn) 主页，点击 `Clone or download`, 复制仓库地址
- 添加远程仓库 `git remote add upstream https://github.com/DebugUself/leo-editor-cn.git`
- 获取远程仓库信息 `git fetch upstream`
- 将本地仓库的主分支(master)代码与远程仓库保持更新 `git branch --set-upstream-to=upstream/master master` 
     - `git branch —set-upstream-to=<远程仓库名称>/<远程分支名称> <本地分支名称>`
     - 完成后，你会看见提示 `Branch master set up to track remote branch master from upstream.`

#### 新建翻译分支
- 新建翻译分支, 在翻译分支中, 翻译文章
	- ``git checkout -b translate-doc-name``
- 分支名称, 取对应章节的关键字. 
	- 举例, 若想翻译文章 [Creating Documents from Outlines — Leo 5.7 documentation](http://leoeditor.com/tutorial-rst3.html), 可观察文章网址: `http://leoeditor.com/tutorial-rst3.html`, 其中包含网址名称关键字 `tutorial-rst3`
    - 或观察 `.leo` 翻译文件, 找到要翻译的节点 `@rst docs\tutorial-rst3.html`，其中包含节点名称关键字 `tutorial-rst3`
    - 故分支名称为: `tutorial-rst3`

### 翻译
- 建立自己的翻译文档, 如: ``mv LeoDocs.leo LeoDocs_OM.leo``
- 打开自己的翻译文档, 即对应的 ``.leo``文件, 选择对应文章节点翻译
- 打开协同文档 ``OBP.leo``, 翻译过程中可能随时参考更新: 译文词典及章节词典
	- 详见 wiki: [译文词典](https://github.com/DebugUself/leo-editor-cn/wiki/translate-check)
- 翻译规范
    - 替换原英文翻译, 不保留原英文
    - 排版参考: [排版指北](https://github.com/DebugUself/leo-editor-cn/wiki/ChineseCopywritingGuidelines)
    - 关键词译法参考: [译文词典](https://github.com/DebugUself/leo-editor-cn/wiki/translate-check)
- 翻译时, 可通过 ``alt + 0``, 即时预览.

### 编译
- 选中所翻译的文章节点, 输入 rst3 命令: ``<Alt-X>rst3<Return>``
- 安装 [Fabric](http://www.fabfile.org/)
- 编译: ``fab build``
- 预览: ``fab serve``

### 提交 PR
#### 修订
- 将修改提交到自己的仓库中
    - `git add file-name` , 需提交的文件包括 
        - ``LeoDocs_OM.leo``, 自己的翻译文档
        - ``OBP.leo``, 协同文档, 记录了自己的翻译进展
        - ``html/file_name.html``, 对应的 html 文件
        - ``docs/file_name.html.rst``, 对应的中间文件
    - 可以随时用 `git status` 检查仓库的状态
    - `git commit -m '...'` 
        - 写上你具体修订的内容，引号里面 `...` 部分就是你的 commit message, 比如 ``finish #2``
        - commit message 可以用 `<type>(<scope>): <subject>` 的形式)
- 合并最近的原始仓库的主分支内容
    - `git fetch upstream`
    - `git merge upstream/master`
- 将代码更新至我们自己 Fork 的仓库中 `git push -u origin tutorial-rst3` 
    - `-u` 告诉 Git 记得我们的参数
    - 这样以后只要用 `git push` 命令就可以将 `tutorial-rst3` 分支中的代码直接更新到我们的仓库中
    - 你可以看到提示 `Branch tutorial-rst3 set up to track remote branch tutorial-rst3 from origin.`

#### 提交 Pull Request
- 在原始代码仓库，点击白色的 `New pull request` 按钮
- 点击蓝色的 `compare across forks` 链接
- 将 `head fork` 改成你自己的 fork 仓库，并将 `compare` 后的分支改成你自己刚刚修订的分支 `tutorial-rst3`
- 系统会为你自动生成一个 Pull Request 界面
	- 标题: 改为 所翻译文章的中文标题
	- 内容: 请注明对应的 Issue 链接，方便进行管理。: )
- 等待原始仓库维护者的反馈和确认，代码合并。
- 代码合并成功后，你会看到一段提示 `Pull request successfully merged and closed. You’re all set—the OMlalala:tutorial-rst3 branch can be safely deleted.` 这时，你可以放心的删除修订分支`tutorial-rst3`啦。

## ChangeLog
- 180310 OMlalala 增补 流程概述
- 180307 OMlalala init
