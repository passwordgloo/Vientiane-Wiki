---
title: css介绍
permalink: /css/
createTime: 2026/07/19 16:33:07
---
## CSS定义

层叠样式表是一种样式表语言，用来描述HTML文档的呈现

## 书写位置

### 行内样式

> [!note]
>
> 键值对：key(属性)：value（值）

```html
<p style="color:red">
  红色文字
</p>
```

### 内联样式

```html{3-5}
<html>
  <head>
    <style>
      /* css 样式书写处 */
    </style>
  </head>
</html>
```

### 外链样式

::: code-tree title="外部样式表引入"  entry="index.html"

```html title="index.html"{3}
<html>
  <head>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <p>
      测试文字
    </p>
  </body>
</html>
```

```css title="style.css"
p {
  color: red;
}
```

:::

## 项目

>[!TIP]
> `.min` 是压缩版的（去掉多余的注释、空格等）CSS文件，文件较小，易于加载
>生产环境用 `.min.css` （加载速度快，提升体验）

::: file-tree

- images 存放固定使用的图片素材
- upload 存放非固定使用的图片素材
- iconfont 字体图标素材
- css
  - base.css 基础公共样式
  - common.css 相同模块的重复样式
  - index.css 首页css样式
- index.html 首页

:::
