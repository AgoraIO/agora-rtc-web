## 插件与其他 npm 包发布

`websdk-npm` 分支提供插件、小游戏 SDK 和其他预构建 npm 包的独立发布线。它与 WebSDK 的 `npm` 发布线共用校验代码，但使用独立的 `publish-extensions.yml`、Environment 和并发组。

研发/Jenkins 负责生成并校验 `.tgz`。发布分支只接收 GitHub Release 中的 `.tgz` 与 `SHA256SUMS`，执行 npm 元数据、依赖顺序、重复版本和 dist-tag 检查，然后通过 npm Trusted Publisher 发布；当前策略固定为 `provenance=false`。

本地准备 Jenkins 产物后，使用 extensions profile：

```bash
NPM_RELEASE_PROFILE=extensions node scripts/npm-release/release.mjs upload ./npm-tgz extensions-<version>-<build>
NPM_RELEASE_PROFILE=extensions node scripts/npm-release/release.mjs start ./npm-tgz extensions-<version>-<build> special --dry-run
```

`upload` 创建 GitHub Release 并上传所有 `.tgz` 与 `SHA256SUMS`；`start` 根据同一份校验文件触发 `publish-extensions.yml`。真实发布时等待 `npm-extensions-production` Environment 审批。需要配置 `websdk-npm` 分支保护、Environment，以及每个 npm 包对应的 Trusted Publisher。
