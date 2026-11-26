---
title: '视频号直播定时助手（Wxtimer）'
description: '直播定时助手的视频号版本，调用 Windows 底层 API 实现自动化点击，支持直播带货、循环直播与多组定时。'
pubDate: 2025-05-21
updatedDate: 2026-11-26
tags: ['Windows', '自动化', '视频号', '直播']
featured: true
coverImage: '/projects/wxtimer/cover.png'
download: 'https://cnb.cool/yuzhiblue/Releases'
purchase: 'https://e.tb.cn/h.SfGc1V9iEPHfcYD?tk=lvSM4y3IhbT'
draft: false
---

## 软件简介

欢迎使用视频号直播定时助手！本软件是直播定时助手的视频号版本。

最新版本 0.5.1，简洁稳定，欢迎试用。

通过调用 Windows 底层 API 接口，实现自动化点击功能。本软件旨在提高个人直播效率，请勿用于违法违规用途。

本软件执行任务期间不要求视频号直播伴侣一定要在最上层，您可以根据您的需求，将直播伴侣最小化，或者放在桌面底部，均可以照常运行。

小贴士：因为每个人的直播方式不同，电脑系统环境不同，电脑操作水平不同，本软件无法保证一定可以在您的电脑上正常使用，建议购买后先进行测试。

## 功能特性

- 支持直播带货
- 支持循环直播
- 支持多组定时
- 邮件通知功能
- 支持多种定时方式

## 最新版 0.5.1

真机测试修复：线程收尾、授权缓存v2、诊断包版本与窗口歧义
- 线程/退出：修复锁获取失败及带货下播早退漏发 finished 导致 QThread 不退出/UI 卡死；退出时保存配置；托盘退出改走 closeEvent；迟到 finished 信号判空并按来源过滤；closeEvent 防重入，统一线程等待后 deleteLater，消除双击关闭 QThread 警告
- 授权：缓存签名升级为 v2（duration_days 入签）并兼容旧 v1 缓存；网络失败且本地缓存有效时保留解锁；WMI 采集失败写日志；durationDays 字符串/坏值安全转换
- 带货下播：微信窗口未响应/未找到改为跳过微信步骤、继续执行关播流程
- UIA：窗口查找加 found_index=0，避免多窗口歧义异常；失败截图路径改为 exe 基准目录
- 诊断包：邮件标题/正文/zip 内 diag_info.txt 增加软件版本号
- 其他：info_changed 补 @slot(str)，修复邮件失败回调失效

## 界面截图

![软件主界面：常用定时](/projects/wxtimer/1.png)

![软件主界面：多组定时](/projects/wxtimer/2.png)

![软件主界面：循环定时](/projects/wxtimer/3.png)

### 下载地址

- 蓝奏云下载：
https://wwbqm.lanzouv.com/itk054datoqh
密码:8hb0

- 百度网盘：
通过网盘分享的文件：wx_0.5.0.exe
链接: https://pan.baidu.com/s/13KYJ5hJTkhsgCB1dk2cz7g?pwd=rh2u 提取码: rh2u 复制这段内容后打开百度网盘手机App，操作更方便哦

### 购买地址

- 淘宝：https://e.tb.cn/h.SfGc1V9iEPHfcYD?tk=lvSM4y3IhbT （视频号直播伴侣定时开播定时下播助手 无人直播助手激活码卡密）

## 使用说明

- 调用 Windows 底层 API 实现自动化点击。
- 任务执行时，视频号直播伴侣无需处于窗口最上层，可最小化或置于桌面底部。
- 购买后建议先测试，因个人环境 / 系统 / 操作水平差异，不保证所有电脑正常可用。

## 系统要求

- 操作系统：Win10 / Win11 64 位 专业版
- 支持环境：本地电脑、云电脑
- 不支持多开
