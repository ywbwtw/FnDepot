# FnDepot 源（ywbwtw）

飞牛 fnOS 第三方应用源，遵循 [FnDepot 外部应用源 V2 规范](https://github.com/EWEDLCM/FnDepot/blob/main/README.md)。

## 添加源

FnDepot → 源管理 → 添加源，填入：

```text
https://github.com/ywbwtw/FnDepot
```

## 应用列表

| appname | 名称 | 版本 | 架构 |
| --- | --- | --- | --- |
| `wallpaper` | 视频壁纸 | 1.0.16 | all |

## 目录结构

```text
FnDepot/
├── fnpack.json                      # 源索引（V2）
└── wallpaper/
    ├── ICON.PNG  ICON_256.PNG
    ├── README.md
    ├── Preview/                     # 截图（可选）
    └── fpk/
        └── wallpaper_1.0.16_all.fpk
```

FPK 通过 `sha256` + `size` 校验，客户端下载后会强制比对。
