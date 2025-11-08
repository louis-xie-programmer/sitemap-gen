# Sitemap Generator

## 项目简介
本项目是一个高性能的站点地图（Sitemap）生成工具，专为大型网站设计，支持增量更新、GZIP压缩及自动分片功能。适用于需要定期生成符合搜索引擎规范的站点地图的Golang项目。
详细的内容介绍全在微信公众号中。干货持续更新，敬请关注「代码扳手」微信公众号：
<img width="430" height="430" alt="image" src="wx.jpg" />

## 主要特性
- ✅ **增量更新**：仅处理变更的URL，减少重复生成
- ✅ **GZIP压缩**：输出标准`.xml.gz`格式，节省存储空间
- ✅ **自动分片**：单个文件URL数量/大小超限时自动分割
- ✅ **状态管理**：通过`state.json`记录URL最后修改时间
- ✅ **搜索引擎通知**：自动生成后可自动Ping谷歌/Bing

## 安装与构建
```bash
go build -o sitemap-gen
```

## 配置说明
通过命令行参数配置（无需配置文件）：
```
-out        string    输出目录 (默认 "out")
-n          int       总URL数量 (演示用，默认 50000)
-workers    int       并发工作协程数 (默认 4)
-base       string    网站基础URL (默认 "https://example.com")
-chunk      int       每个增量文件URL分块大小 (默认 50000)
-index      string    主索引文件名 (默认 "sitemap-index.xml")
-keep       int       主索引保留的条目数量 (默认 50)
-ping       bool      是否启用搜索引擎Ping (默认 true)
```

## 使用示例
生成包含10万URL的站点地图：
```bash
./sitemap-gen -n 100000 -base "https://yourdomain.com" -out "./public/sitemaps"
```

## 输出结构
```
out/
├── delta-20251108-152736-001-part001.xml.gz  # 增量更新文件
├── sitemap-index.xml                         # 主索引文件
└── state.json                                # URL状态记录
```

## 注意事项
1. **GZIP文件验证**：请使用具体文件名解压（PowerShell示例）：
   ```powershell
   [System.IO.Compression.GZipStream]::new(
     [System.IO.File]::OpenRead("out/delta-20251108-152736-001-part001.xml.gz"),
     [System.IO.Compression.CompressionMode]::Decompress
   )
   ```
   ⚠️ **禁止使用通配符**（如 `delta-*.xml.gz`），Windows路径不支持通配符

2. **增量更新原理**：通过对比`state.json`中的LastMod字段检测变更

## 技术亮点（适合技术文章）
- **原子写入保障**：使用`.tmp`临时文件确保写入完整性
- **流式处理设计**：通过channel实现URL流式处理，内存占用恒定
- **GZIP规范实现**：严格遵循RFC1952标准，避免头部明文写入问题
- **优雅退出机制**：支持SIGINT/SIGTERM信号处理

## 常见问题
Q: 为什么生成的`.xml.gz`无法解压？  
A: 请确认是否使用具体文件名操作（非通配符），并验证文件头部是否为`0x1F 0x8B`

Q: 如何批量解压所有文件？  
A: 使用以下PowerShell脚本：
```powershell
Get-ChildItem "out/*.xml.gz" | ForEach-Object {
  $outFile = $_.FullName -replace '\.gz$'
  [System.IO.File]::Create($outFile).Close()
  $gzip = [System.IO.Compression.GZipStream]::new(
    [System.IO.File]::OpenRead($_.FullName),
    [System.IO.Compression.CompressionMode]::Decompress
  )
  $gzip.CopyTo([System.IO.File]::Create($outFile))
  $gzip.Close()
}
```