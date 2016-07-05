### 创建文章

有两种方法创建文章，可任选其一：

> 注意：文件名不要出现中文!!!

1. 使用`hexo new` 命令
  
  ``` bash
  $ hexo new "My New Post"
  ```

2. 拷贝现有的文章进行修改
  
  hexo使用markdown来编辑文章，在source目录下，拷贝任意md文件进行创建新的文章。具体可参考下hexo的官方说明

### 文章规范

1. 使用markdown写博文 
2. 博文图片统一位置：`source/img/post/[你的github帐号名]/`
    在博客内容中可以使用 `pimg` 自定义标签来引用图片。

    其语法格式为：
    
    `{% pimg imageName [alt text] [JSONImageAttibutes] %}`
    
    例如： 
    
    `{% pimg post-aotu.jpg "空格请用%20来区分" '{"title":"hello","class":"test_img"}' %}`
    需要注意的是：`pimg` 利用空格来划分字段属性，如果一个属性的值需要空格，请将空格用`%20`代替!!!    

3. 2张标准配图

   - 公众号推广长图: 900x500，命名：xxx_900x500
   - 公众号推广方图：200x200，命名：xxx_200x200

4. 指明文章的副标题、作者信息、封面图片地址

    ```
    subtitle: "凹凸实验室博客是一个托管于Github的静态博客，基于HEXO搭建..."
    date: 2015-11-20 00:24:35
    cover: "封面图片地址"
    tags:
    - Hexo
    author:
        nick: LV主唱大人
        github_name: mamboer

    ```
5. 利用`<!-- more --> `设置文章的摘要

    示例：
    ```
	title: 文章标题
	---
	这部分是文章摘要，这部分是文章摘要。在hexo模版里可通过 {% raw %}{{ post.excerpt }}{% endraw %} 来引用。
	<!-- more --> 
	这里是文章的剩余部分。在hexo模版里可通过{% raw %}{{ post.more }}{% endraw %} 来引用。
    ```

    实际使用请参考[本文]({{ raw_link('_post/2015-11-20-aotu-blog-v1.md') }})。