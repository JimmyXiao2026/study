# Study

一个用于收纳学习辅助工具的小仓库：把平时用得上的互动课件、公式演示、练习页面集中在一起，随开随用。

目前上线的内容包括数学「二次函数」互动课件，后续会陆续补充更多学科的知识点演示与练习工具。

## 入口

- **在线使用（page 分支）**：<https://03456789.xyz/study/>
  所有可直接打开的 HTML 工具页面都在这里，打开链接即可使用，无需下载。

- **资料库（librarys 分支）**：<https://github.com/JimmyXiao2026/study/tree/librarys>
  存放页面所需的素材与数据（字体、图片、脚本、JSON 配置等），供 page 分支按需引用。

## 分支说明

| 分支 | 用途 |
| --- | --- |
| `main` | 仓库说明（本文件） |
| `page` | 线上页面，GitHub Pages 的发布源 |
| `librarys` | 页面素材与数据，供 `page` 调用 |

## 在页面中引用资料

`page` 分支里的页面可通过 CDN 直接读取 `librarys` 分支的文件，无需构建：

```js
// jsDelivr（按分支取文件，适合小体积资源）
const url = "https://cdn.jsdelivr.net/gh/JimmyXiao2026/study@librarys/example.json";

// GitHub 原始文件（Raw）
const raw = "https://raw.githubusercontent.com/JimmyXiao2026/study/librarys/example.json";
```

新增资料时，把文件放进 `librarys` 分支对应目录，页面里按上面的路径引用即可生效。
