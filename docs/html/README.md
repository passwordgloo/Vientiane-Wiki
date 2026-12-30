---
title: html介绍
permalink: /html/
createTime: 2026/07/14 12:22:21
---

>[!NOTE]
> Vibe Coding时代，简单了解一下HTML语法、构成，方便自己修改AI生成的代码

## 浏览器

浏览器是显示页面效果、输出内容的开发工具。

目前主流浏览器是Chrome，没有之一。Edge、360浏览器都是基于Chrome内核开发的；Safari紧密绑定苹果设备；Firefox全靠谷歌广告活下去。

访问[statcounter](https://gs.statcounter.com)了解现在浏览器各家市场份额

浏览器地址栏输入地址后，会在服务器或者本地请求站点文档，接收到文档后，从上而下解析代码，构建DOM的结构树[+树]，每个节点反映了文档元素之间的层级关系。

*[DOM]: Document Object Model

[+树]: 树是一种非线性递归数据结构，由节点组成，具有层次关系和一对多的父子关系。

解析完成后，浏览器根据DOM树、样式、脚本渲染页面。

## Web标准

W3C 组织负责制定 Web 全球广域网标准，标准通常包含三个方面：

*[W3C]: World Wide Web Consortium

1. 结构标准：HTML（超文本标记语言）
2. 表现标准：CSS（层叠样式表）
3. 行为标准（JS）

*[HTML]: HyperText Markup Language

*[CSS]: Cascading Style Sheets

*[JS]: JavaScript

## 文件后缀名

HTML文件名后缀html、htm[+htm]、shtml[+shtml]、xhtml（HTML的更严格、基于 XML 的版本）

[+htm]:dos等老旧系统限制文件后缀名为3字符，现在弃用。

[+shtml]:引入动态内容脚本的HTML，需要服务器配合

*[XML]: eXtensible Markup Language

## 专有名词

- 标记： 比如 `<p>` 称为开始标记 ， `</p>` 称为结束标记，也叫标签。每个标签都规定好了特殊的含义。
- 元素：比如 `<p>内容</p>` 称为元素.
- 属性：给每一个标签所做的辅助信息。
- HTTP：超文本传输协议。用来规定客户端浏览器和服务端交互时数据的一个格式。
- HTTPS：超文本传输安全协议，在 HTTP 基础上通过 SSL/TLS 协议实现加密传输的安全协议。
- SMTP：邮件传输协议
- FTP：文件传输协议。

*[HTTPS]: Hypertext Transfer Protocol Secure
*[SSL]: Secure Sockets Layer
*[TLS]: Transport Layer Security

## 推荐插件

使用Visual Studio Code（VS Code)，安装下列插件提高效率

- live server：启动本地开发服务器，实时预览效果

- Prettier：自动格式化代码

## 学习方法

守[+守]、破[+破]、离[+离]

[+守]:学习期间，严格按照规范来，不做创新
[+破]:结合实际，开始突破，构建自己的知识体系
[+离]:形成自己体系
