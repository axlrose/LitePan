# LitePan feature request：FUSE 读缓存路径独立可配（LITEPAN_FUSE_READ_CACHE_DIR）

> 起草 2026-12-17；上游 Ponphil/LitePan 的 Issues/Discussions 均关闭（has_issues:false），
> 已 fork 至 [axlrose/LitePan](https://github.com/axlrose/LitePan) 并推本文档（`docs/feature-request-fuse-read-cache-dir.md`）
> 作为留痕渠道，待人工转交作者。
> 背景：本仓（chezetc host repo）以 systemd/quadlet 纳管 litepan，数据根落 `/storage/persistent/<host>/litepan/data`。

## 提议

新增一个环境变量（或 settings 路径键）：`LITEPAN_FUSE_READ_CACHE_DIR`，让 **FUSE 读缓存**（`fuse_read_cache_enabled`）的落盘目录可独立于 `LITEPAN_DATA_DIR` 指定；缺省维持现行为（`<DataDir>/fuse_read_cache`），零破坏。

## 为什么

FUSE 读缓存与业务数据的备份语义相反：

- `<DataDir>/litepan.db`、`secret.key` 是**不可再生状态**（身份/配置/房间），必须进备份；
- `fuse_read_cache/` 是**纯可再生块缓存**（默认上限 10GB，LRU 淘汰，删了下次读时重建）——进备份圈只会白白放大快照体积与备份时长。

而两者的落盘位置在当前实现里焊死：`internal/app/wire_fuse_read_cache.go` 把全局 `cfg.DataDir` 直传给 `fusereadcache.New`，`internal/fusereadcache/service.go:28` 固定 `filepath.Join(opts.DataDir, SubdirName)`；`internal/settings/registry.go` 的 `fuse_read_cache_*` 四键（enabled/max_gb/retention_days/eviction_policy）全是行为参数、无路径键；`LITEPAN_*` env 全集也没有 cache 路径。

部署侧的常见形态（如本仓）恰好把「可再生缓存」和「状态」分在不同桶：状态 → `/storage/persistent`（进备份），缓存 → `/storage/volatile/cache`（不备份）。有独立旋钮后一行 env 就能对齐；没有则只能靠备份工具按路径排除，而该路径在 persistent 子树深处、每个备份工具（restic/kopia/duplicati…）都要各配一遍，还容易漏（我们已在 backrest 4 个 plan 里手工加过，另有第二备份圈工具待启用的同型清单）。

## 改动量评估（很小）

`wire_fuse_read_cache.go` 处加一个字段即可：

```go
// internal/config/config.go —— Config 加 FuserReadCacheDir 字段
if v := os.Getenv("LITEPAN_FUSE_READ_CACHE_DIR"); v != "" {
    c.FuseReadCacheDir = v
}
// Default(): 留空 = 回退现行为

// internal/app/wire_fuse_read_cache.go
svc, err := fusereadcache.New(ctx, fusereadcache.Options{
    DataDir: cfg.DataDir,
    // 新增：空则由 fusereadcache 内部回退 Join(DataDir, SubdirName)
    Dir:     cfg.FuseReadCacheDir,
    ...
})

// internal/fusereadcache/service.go
if opts.Dir == "" { opts.Dir = filepath.Join(opts.DataDir, SubdirName) }
root := opts.Dir
```

`spacecleanup/scan.go` 的 `fuse_read_cache` 扫描项同步用同一解析（建议抽一个小函数 `fusereadcache.ResolveDir(opts)` 两处共用）。UI「文件共享 → 本地挂载」页可顺带展示实际路径（`RootPath` 字段已有）。

## 版本核对

- 起草基于 `v1.0.0`（commit `97cfbe90`，2026-12-12）；
- 该功能自 Go 版首提交 `6313ef7e` 即随附（v0.5.8-beta 已含，v1.0.0 无改动）。

## 附：本仓的临时对策（供参考，非替代）

功能默认关；若开启，在备份工具排除该路径（restic excludes / kopia policy / duplicati Filter）。
有了独立旋钮后，这条人工纪律即可退役。
