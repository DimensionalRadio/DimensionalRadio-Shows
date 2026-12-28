# 次元电台演出广场 · DimensionalRadio-Shows

次元电台（Dimensional Radio）的官方演出套装（`.drshow`）分发仓库，供主程序「演出 → 演出广场」在线拉取、预览与一键安装。

主程序仓库：https://github.com/DimensionalRadio/DimensionalRadio

## 目录结构

```text
DimensionalRadio-Shows/
├── shows.json      # 演出广场清单
├── shows.json.sig  # 清单签名文件
├── covers/         # 演出预览封面（推荐 16:9）
└── packages/       # .drshow 演出套装文件
```

## `shows.json` 格式

```json
{
  "items": [
    {
      "id": "demo-show",
      "name": "示例演出套装",
      "description": "一句话说明。",
      "author": "作者名",
      "version": "1.0.0",
      "date": "2026-12-27",
      "cover": "https://raw.githubusercontent.com/DimensionalRadio/DimensionalRadio-Shows/main/covers/demo-show.jpg",
      "download": "https://raw.githubusercontent.com/DimensionalRadio/DimensionalRadio-Shows/main/packages/demo-show.drshow",
      "size": 123456,
      "sha256": "小写 64 位 SHA-256（主校验字段）",
      "md5": "小写 32 位 MD5（兼容保留）",
      "tags": ["推荐"],
      "requiresPlugins": ["歌词面板", "桌面频谱"]
    }
  ]
}
```

## 投稿

通过本仓库 Issues 提交 `.drshow` 下载链接、预览封面与简介，或直接发起 PR 更新 `shows.json`。
