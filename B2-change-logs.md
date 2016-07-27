## Change Logs

### v2.5.3 一切为了偷懒

1. 开启[travis ci](https://travis-ci.org/)持续集成服务
  
  现在提交到v2分支的文章会自动通过travis进行编译发布至gh-pages分支。小伙伴们要注意文章写完并且审核后再提交哟！

2. 修复了文章内的日期与发布日期不一致的问题
  
  感觉是`hexo`的bug，在配置文件中设置了`timezone`为`Asia/Shanghai`后，本地编译出来的时间和travis服务器编译出来的时间是不一致的。

  这个bug目前还不能完全解决，同学们可避免文章中日期配置的小时数值大于0。类似`2016-07-23 00:44`的日期，需将`00`改大一点，比如改成`2016-07-23 10:44`，否则文章发布出去后日期路径会变成`2016/07/22`而不是`2016/07/23`。

3. 修复了文章详情页前一篇、后一篇文章链接放反了的问题

### v2.5.1 一切为了速度

1. 移除了原来`gulp`构建的方式，将`gulp`的任务拆分至hexo插件中去
2. 图床升级，支持http2。请用新图床[misc](https://github.com/o2team/misc)
3. 滚屏加载，利用[hexo-generator-fragments](https://github.com/mamboer/hexo-generator-fragments)实现
4. 资源自动优化（原`gulp`），利用[hexo-filter-cleanup](https://github.com/mamboer/hexo-filter-cleanup)实现
5. 搜索功能增强，基于[hexo-generator-lunr](https://github.com/o2team/hexo-generator-lunr)实现
6. SEO优化：分类页面全部静态化

### v1.0.4 - 增加hexo-generator-baidu-sitemap

拉取最新源码后，请运行`npm install`

### v1.0.3 - 排版优化＋置顶功能

1. 响应式排版优化 － 最大宽度设置成1680px
2. 增加了一个`哈迪斯的暗黑`色调 － 可以在右边侧栏菜单里切换试试
3. 增加了置顶的逻辑 － 被置顶的文章将会被排到最前面
4. 增加了将文章自动推送至百度搜索引擎的功能

麻烦各位大大`gulp pull` 更新最新源码和主题。跪谢！


### v1.0.2 - 增加 `gulp pull` 命令方便大家更新源码

1. `gulp pull` 一个命令同时更新博客和博客主题

  之前`git pull` 之后需要跑到themes/o2 目录下做一次 `git pull`，现在将这两个操作合并到了`gulp pull`命令中.
  
2. 静态资源资源优化


### v1.0.1 - 合并theme/aotu至theme/o2

1. 做了导航样式在各分辨率下的细节优化
2. 合并themes/aotu至themes/o2
  
  在根目录`git pull` 更新之后，别忘了跑`theme/o2`目录下进行`git pull`更新至最新的主题