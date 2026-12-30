---
title: StableDiffusion
createTime: 2026/12/30 22:29:49
permalink: /aigc/stablediffusion/
icon: material-icon-theme:lolcode
---
# Stable Diffusion安装

## 本地安装

### 查看电脑配置

> [!note]
>
> 请先看一下电脑配置

1. 英伟达20系以上，内存8G及以上
2. Windows 10或者Windows 11
3. 固态硬盘500G以上，最好1T-2T

::: steps

1. `win`+`R`运行，输入dxdiag
![](https://file.iglooblog.top/aigc/stablediffusion/%E6%88%AA%E5%B1%8F2026-11-14%2010.29.34.avif)

2. 查看显卡信息。英伟达30系以上显卡比较好，如果是A卡（Amd)和苹果电脑，默认使用CPU渲染，会很慢的

:::

### 性能配置

这里以绘世启动器为例

![](https://file.iglooblog.top/aigc/stablediffusion/20261230184338183.avif)

#### 显存优化

显卡内存12G以上选择无优化

显卡8G仅markdownXL中等显存

#### 优化方案

尝试使用xFormers或者auto

#### 计算精度设置

请关闭第三个设置

![](https://file.iglooblog.top/aigc/stablediffusion/20261230184354723.avif)

### 安装插件

推荐安装提示词、双语插件

#### 搜索安装

进入Stable Diffusion界面

::: steps

1. 扩展-可下载-加载列表，搜索插件名称
2. 点击安装
3. 安装成功后，点击应用更新并重启

:::

#### 手动安装

将插件放到:open_file_folder: `extensions`

#### 网址安装

Stable Diffusion支持GitHub插件，请复制仓库地址

![](https://file.iglooblog.top/aigc/stablediffusion/20261230184401766.avif)

## 云端部署

使用云电脑部署AIGC服务器，比如青椒云

服务器配置可参考

A4000性能与3080不相上下，显卡内存比3080高

> [!caution]
>
> 不使用请点击关机，不要直接关闭浏览器或者软件
