# 马来西亚能源 3D 地图

各州用电、发电厂、数据中心和碳排放，还有电费估算。

纯静态网页（约 4 MB），没有后端、没有构建步骤，也不需要密钥。要上线的只有 `public/`，做法见 [DEPLOY.md](DEPLOY.md)。

## 在自己电脑上看

```sh
npx wrangler pages dev
```

或者 `python3 -m http.server 8000 -d public`。不能直接双击 html 打开，地图要读旁边的资料文件。

## 资料的日期

上线后资料不会自己更新：

- 用电（`public/data.json`）：到 2026 年 6 月，2026-12-24 整理
- 数据中心清单：2026 年 12 月

## 授权

资料来自别人，公开时必须保留网页里的「数据来源」文字。详细见 [DATA-LICENSES.md](DATA-LICENSES.md)。
