Jacman is a flat and responsive design theme based on [Pacman][1].[Wuchong][2], The author of Jacman theme.has added some useful features in it.modified some colors,layout and display.

# Install Guide

## Install

```
$ git clone https://github.com/wuchong/jacman.git themes/jacman
```

To get a better look,Jacman depends on Hexo 2.5 and above.Please upgrade your hexo before you enable this theme.

## Enable

Modify `theme` setting in blog folder `_config.yml` to `jacman`.

## Update

```
cd themes/jacman
git pull
```

please backup your `_config.yml` file before update.

# Configuration guide

jacman theme provides many configuration properties.And the configuration file(_config.yml) located in the root directory of the jacman.

## Property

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

## Functional Interpretation











[1]: https://github.com/A-limon/pacman

[2]: http://wuchong.me/