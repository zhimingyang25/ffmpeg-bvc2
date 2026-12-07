# 为什么 fork 里没能编出 libx265

目标：给 wxyzh/ffmpeg-bvc2 的 Windows 产物加上 libx265 / libmp3lame，
让短剧库合并下载合集时不必回退主 FFmpeg。

结论：**没做到**。MSYS2 CLANG64 下这两个包的静态链接探测始终不通过，
产物检查的反向断言每次都把它挡下来（这是好事，没有静默产出废件）。

## 试过并失败的六种写法

| # | 写法 | 结果 |
|---|---|---|
| 1 | `--extra-ldflags=-static -lc++ -lc++abi` | `Unknown option "-lc++"`（整串被当一个参数） |
| 2 | `--extra-libs=-lc++ --extra-libs=-lc++abi` | configure 过，探测仍失败 |
| 3 | `--pkg-config-flags=-lc++ --pkg-config-flags=-lc++abi` | `pkgconf: unknown option -- lc++abi` |
| 4 | `export EXTRA_LIBS="-lc++ -lc++abi"` | 探测仍失败 |
| 5 | `-stdlib=libc++`（cflags/cxxflags/ldflags 三处） | 探测仍失败 |
| 6 | 上面 5 的组合 | 探测仍失败 |

## 现象

```
libx265: 4.3          <- pkg-config --modversion 能查到
libmp3lame: 4.0
WARNING: Disabled libx265_encoder because not all dependencies are satisfied: libx265
WARNING: Disabled libmp3lame_encoder because not all dependencies are satisfied: libmp3lame
```

包确实装上了（`mingw-w64-clang-x86_64-x265-4.3-1`、`-lame-4.0-1`），
pkg-config 也能查到，但 FFmpeg 的 `require_pkg_config` 真编真链探测失败。

已知 libx264（纯 C）能过，libass 的 C 依赖也能过，**只有这两个 C++ 库不过**，
所以方向没错（C++ 运行时），但上述六种注入点都没作用到探测命令上。

## 下一步建议

1. 看 CI 里 `checking for libx265` 那段完整输出（当前日志被 configure
   的输出缓冲吞掉了，需要 `make V=1` 或加 `--enable-debug` 重跑）
2. 或在本地 MSYS2 CLANG64 里直接手工跑一次：
   ```
   pkg-config --libs --static x265
   clang -stdlib=libc++ probe.c $(pkg-config --cflags --libs --static x265) -o /tmp/p
   ```
   看真实报错，比在 CI 里猜快
3. 若确认是 x265 的 .pc 里缺少 `-lc++`，可以直接改 pkg-config 文件

## 这不影响功能

主 FFmpeg（`bin/windows-amd64/verified-b6.1.1/ffmpeg.exe`，6.1.1）
本来就带 libx265 + libmp3lame。短剧库的合并路径会按需要的编码器
自动选择 ffmpeg（`mergeFFmpegPath`），所以**合并功能是完整的**。
bvc2 版只负责解码 bvc2，两者分工，不需要合体。
