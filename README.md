# Hi.Ltd.Update

此项目用于提供存放当前可用的版本信息。

## 说明

`version.json` 文件用于记录当前可用的软件版本，客户端可通过读取该文件获取最新版本号及下载地址。

## version.json 格式

```json
{
  "latest": "1.0.0",
  "versions": [
    {
      "version": "1.0.0",
      "releaseDate": "YYYY-MM-DD",
      "downloadUrl": "https://example.com/download/1.0.0",
      "changelog": "更新说明"
    }
  ]
}
```

## 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `latest` | string | 当前最新版本号 |
| `versions` | array | 所有可用版本列表 |
| `versions[].version` | string | 版本号 |
| `versions[].releaseDate` | string | 发布日期（YYYY-MM-DD） |
| `versions[].downloadUrl` | string | 下载地址（未发布时可为空字符串） |
| `versions[].changelog` | string | 更新日志 |
