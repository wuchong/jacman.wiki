Jacman 是一款为 Hexo 打造的一款扁平化，有着响应式设计的主题。本主题基于 [Pacman](https://github.com/A-limon/pacman) ，添加了一些新特性，修改了一些颜色、布局和展示。

#安装指南

##安装

```
$ git clone https://github.com/wuchong/jacman.git themes/jacman
```

Jacman需要安装Hexo 2.5 或以上版本能获得更好的体验效果，请先升级您的 Hexo 程序，再启用此主题。

##启用

修改你的博客根目录下的`_config.yml`配置文件中的`theme`属性，将其设置为`jacman`。同时请设置`stylus`属性中的`compress`值为`true`，会自动压缩 CSS 文件。

##更新

```
cd themes/jacman
git pull
```
请先备份您主题目录下的 `_config.yml` 文件后再升级

#配置指南

Jacman主题提供了丰富的配置属性，配置文件_config.yml位于主题根目录下。配置文件中已经包含了详细的英文注释，所以下面就用中文进行说明。

##属性

```
##### Menu
menu:
  Home: /
  Archives: /archives 

#### Widgets
widgets: 
- category
- tag
- rss

#### RSS
rss: 

#### Image
imglogo:
  enable: true
  src: /img/logo.svg 
  favicon: /img/favicon.ico 
  apple_icon: /img/pacman.jpg

#### Author Avatar Picture
author_img_enable: true
dataURI: false
author_img_data: 
author_img: /img/author.jpg

#### Font
ShowCustomFont: true  

#### Toc
toc:
  article: true 
  aside: true 

#### Fancybox
fancybox: true 

### Scroll to top
totop: true

#### Author information
author:
  google_plus: 
  intro_line1: 
  intro_line2: 
  weibo: 
  twitter: 
  github: 
  facebook: 
  tsina: 
  
#### Comment
duoshuo: 
  enable: false        
  short_name: 

disqus: 
  enable: false
  short_name: 

#### Share button
jiathis:
  enable: false  
  id: 
  tsina:

#### Analytics
google_analytics:
  enable: false
  id:
  site:

#### Custom Search
google_cse: 
  enable: false
  cx:
```

##功能

- menu 默认没有启用 `/tags` 和 `/categories` 页面，如果需要启用请在博客目录下的`source`文件夹中分别建立`tags` 和 `categories`文件夹每个文件夹中分别包含一个`index.md`文件。内容为：

	```
	layout: tags (或categories)
	title: tags (或categories)
	---
	```

	因为主题中已经内置了这两个页面的模板，所以他们会被正确的解析出来。

- widgets: 提供了7种小工具。包括标签、标签云、分类、归档、RSS、友情链接、微博秀。
- rss：请填写你博客的 RSS 地址。
- imglogo: 建议启用图片`logo`，格式建议为`.svg`或`.png`格式。同时建议提供配套的 favicon 以及在苹果设备上的图标（背景不要透明）。
- author_img_enable: 是否显示底部的作者头像。主题支持头像使用`dataURI`格式，若使用请修改`dataURI`的值为`true`并在下面的`author_img_data`后填上图片的值，确保它是一行而且被引号包住如果还是想用传统的`jpg`格式那么就把图片路径放在`author_img`后，同时把`dataURI`设置成`false`。
- ShowCustomFont: 启用自定义字体，如果你有一定前端基础可以修改font.styl替换为你喜欢的字体。
- toc: 是否启用在文章中或侧边栏中的目录功能。二者可以都为`true`或都为`false`。同时，如果你希望在特定的某一篇文章中关闭目录功能你可以在文章文件开头中的`front-matter`中加上一行`toc: false`。如果希望在某一篇文章中关闭目录自动编号功能你可以在文章文件开头的`list_number: false`。另外 hexo 2.5.2 开始支持中文目录，想获得更好的体验请升级你的 Hexo 版本。
- fancybox: 默认关闭，如果你使用 Hexo 经常发表 Gallery 类型的文章，那么请设置为`true`。
- totop：右下角`返回顶部`按钮，默认关闭。
- author: 作者信息，建议尽量填写完整。其中`tsina`是你的新浪微博ID，不同于用户名或微博主页地址。启用这个属性后，其他用户在微博上分享你文章的同时会自动@你。
- duoshuo: [多说](http://duoshuo.com/)评论系统。在大陆地区更好用的评论系统。
- disqus: [disqus](http://disqus.com/)评论系统。国际上更广泛使用的评论系统。设置博客根目录下的`_config.yml`文件中的`disqus_shortname`同样也能开启该功能。
- jiathis: [加网](http://www.jiathis.com/)分享系统。默认关闭，因为主题已经内置了原生的分享功能。
- google_analytics: Google Analytics追踪代码。请注意：**Google Analytics已经升级到了Universal Analytics。请先前往后台升级你的Google Analytics版本后再启用追踪代码** 更多信息请[点击这里](https://developers.google.com/analytics/devguides/collection/upgrade/?hl=zh_CN)了解。
- google_cse: Google自定义搜索。如果开启自定义搜索需要先登录 [Google CSE](https://www.google.com/cse/)，配置好你的站点，并获得此自定义搜索的ID。此外你需要在博客目录下的`source`文件夹中建立`search`文件夹并包含一个`index.md`文件。内容为：

	```
	layout: search
	title: search
	---
	```
- 建立自我介绍页面。首先在主目录找到_config.yml,打开找到url添加about_dir: about到这个板块。
然后在`/source`里面建立about文件夹。在about文件夹里建立index.md。编辑index.md就和发布其他的文章一样，格式都一样。
- 写LaTex数学公式。首先在文章文件的开头，加上`mathjax: true`，即可在文中写 LaTex 公式。

#鸣谢
[Pacman](https://github.com/A-limon/pacman)

#参与进来
希望你能添加更多有意思的特性到这个主题里来！  
也可以参与写 wiki 文档，比如将这篇 wiki 翻译成 英文。