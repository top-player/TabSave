# TabSave

一键将当前窗口所有标签页批量保存到书签的 Chrome 扩展。

## 功能特性

- **一键批量保存** — 将当前窗口所有标签页（http/https）保存到指定书签文件夹
- **文件夹管理** — 选择已有书签文件夹或新建文件夹
- **重复检测** — 自动检测重复 URL，支持跳过或覆盖（更新标题）
- **深色模式** — 自动跟随系统主题，支持亮色/深色模式
- **多语言支持** — 支持 9 种语言：简体中文、English、日本語、한국어、Français、Deutsch、Español、Português、Русский

## 安装

1. 下载或克隆本仓库
2. 打开 Chrome，进入 `chrome://extensions/`
3. 开启右上角「开发者模式」
4. 点击「加载已解压的扩展程序」，选择本项目文件夹

## 使用方法

1. 点击浏览器工具栏中的 TabSave 图标
2. 选择目标书签文件夹（或新建一个）
3. 点击「保存所有标签页」

## 技术栈

- Chrome Extension Manifest V3
- 纯原生 HTML / CSS / JavaScript，无需构建工具
- Chrome `chrome.i18n` API 实现国际化
- CSS 变量 + `prefers-color-scheme` 实现主题适配

## 项目结构

```
tabsave/
├── manifest.json          # 扩展配置
├── popup.html             # 弹出页面
├── popup.css              # 样式（含深色模式）
├── popup.js               # 逻辑
├── icons/                 # 扩展图标
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
└── _locales/              # 多语言文件
    ├── zh_CN/
    ├── en/
    ├── ja/
    ├── ko/
    ├── fr/
    ├── de/
    ├── es/
    ├── pt/
    └── ru/
```

## 许可证

MIT
