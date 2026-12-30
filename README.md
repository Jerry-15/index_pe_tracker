# H30533 / 指数 PE Tracker - 数据库快照

压缩包：`chunks/index_pe.db.zst.part-*`（zstd，约 758MB，解压后约 2.6GB）
内容：SQLite `data/cache/index_pe.db`，含 1990-12-19 ~ 2026-12-02 全量行情/财报/PE 数据。

## 恢复方法

```bash
# 1) 取到本分支的 chunks 目录后（任选其一）
git clone -b db-snapshot --single-branch git@github.com:Jerry-15/index_pe_tracker.git db-snapshot

# 2) 合并分片并解压
cat db-snapshot/chunks/index_pe.db.zst.part-* | zstd -d -o data/cache/index_pe.db

# 3) 校验
ls -lh data/cache/index_pe.db
sha256sum data/cache/index_pe.db   # 可与下面解压后的值比对
```

## 校验

- zstd 压缩包 sha256: 见 `SHA256SUMS` 文件
- 解压方法需要 zstd 工具：`brew install zstd` / `winget install zstd` / `apt install zstd`
- Windows PowerShell 可用 `Get-Content chunks/* -AsByteStream | zstd -d -o index_pe.db`

## 说明

- 主仓库 `main` 分支只含代码与静态导出数据（`static/data`），不含数据库（`.gitignore` 排除）
- 该分支仅存放数据库分片，可单独 clone 或直接下载 raw 文件
