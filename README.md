# librarys

`page` 分支的专用资料库：存放页面运行所需的素材与数据，由 `page` 按需远程引用，便于统一维护、避免重复上传。

## 目录约定

| 目录 | 内容 |
| --- | --- |
| `fonts/` | 字体文件（woff2 优先） |
| `images/` | 图片素材 |
| `js/` | 页面脚本、可视化组件 |
| `data/` | JSON 数据、题目与配置 |
| `css/` | 通用样式 |

## 在 page 中引用

```js
// jsDelivr（推荐，缓存在 CDN 上）
const data = await fetch("https://cdn.jsdelivr.net/gh/JimmyXiao2026/study@librarys/data/example.json");

// GitHub Raw
const raw = "https://raw.githubusercontent.com/JimmyXiao2026/study/librarys/data/example.json";
```

新增或更新资料后，推送 `librarys` 分支即可；jsDelivr 有缓存延迟，需要立即生效时改用 Raw 地址。
