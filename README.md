# tuban-workbench-releases

图斑审核工作台（`@local/tuban-workbench`）的发布仓：只放安装包与更新清单，源码不在这里。

## 安装 / 升级

下载最新的 `tuban-workbench-*.tgz`，然后：

```bash
dsh plugin --profile desktop add /path/to/tuban-workbench-X.Y.Z.tgz
```

重启 DeepSeek Harness 生效。

## 更新清单

`latest.json` 含版本、下载地址、sha256 与变更说明；插件「检查更新」读取：

https://github.com/domiboy/tuban-workbench-releases/releases/latest/download/latest.json
