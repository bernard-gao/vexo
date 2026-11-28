# Vexo = Vue.js Style + Hexo 

> Fork自 [hexo-theme-vexo](https://github.com/yanm1ng/hexo-theme-vexo)

因原仓库作者不再维护，进行fork和定制


## 安装

1. 下载

   ```bash
   cd your-hexo-folder

   git clone https://github.com/yanm1ng/hexo-theme-vexo.git themes/vexo
   ```

2. 复制配置

  ```bash
  cp themes/vexo/_config.yml _config.vexo.yml
  ```

3. 把 `_config.yml` 中的`theme`配置替换为vexo

   ```
   themes: vexo
   ```

   Here theme's name must same as the theme folder name.

4. 根据你的需求编辑`_config.vexo.yml`

5. 更新

  ```
  cd themes/vexo
  git pull
  ```

## 发表文章
markdown 开头实例
```
---
title: "Hello World"
date: 2016-06-10 23:00
banner: your-banner-link.jpg
tags:
 - Movies
 - Life
---
```

Add this to the top of your article markdown file. 

## About

- Give a star if you like , fork or just clone to use , and also you can help me fix bugs and add new feature :)
- If you have any problem or requirement , just open an issue here and i will help you.
- Thanks to [@imsun](https://github.com/imsun) , [@Evan You](https://github.com/yyx990803) and [@Hexo](https://hexo.io).

## LICENSE
MIT