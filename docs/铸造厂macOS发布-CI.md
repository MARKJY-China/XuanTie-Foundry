# 铸造厂 macOS 发布（CI 与无签名分发）

本文档回答两件事：**维护者怎么加一条 macOS 发布流水线**，以及**拿到 dmg 的人怎么装上**。
不需要 Apple 开发者账号，也不经过任何分发平台，产物只挂在 GitHub Release 上。

## 一、为什么不走 pkg / 不走公证

- **不做 pkg**：`.pkg` 的价值在于"带脚本装到系统位置、自动配 PATH"，那是命令行工具才需要的事。铸造厂是 GUI 应用，用户把它拖进 `/Applications` 就完事，pkg 只会多要一次管理员密码、多一道系统拦截。
- **不做公证**：Apple 公证需要 Developer ID 证书（99 美元/年）。不买证书也能正常分发，代价是用户首次打开要手动放行一次（见第四节），这在 Mac 上是常规做法。
- 因此签名状态是 **ad-hoc**（本地临时签名），不是"无签名"。`codesign -dv` 会显示形如 `Identifier=xuantie_foundry-<hash>`，没有团队 ID。

## 二、流水线怎么加

镜像固定写 `macos-26`，不用 `macos-latest`：`latest` 目前也是 26，但 GitHub 迁移时会跟着漂；写死 26 才可复现，也正好对上「窗口装饰新样式从 26 起」。


`.github/workflows/release.yml` 里加一个 `macos` job，并让 `release` job 等它：

```yaml
  macos:
    # 固定 26:latest 现在也是 26,但 GitHub 迁移会跟着漂,写死才可复现
    runs-on: macos-26
    timeout-minutes: 120
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: package-lock.json
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
        with:
          workspaces: src-tauri
      - name: 安装依赖
        run: npm ci
      - name: 构建铸造厂(macOS .app + .dmg)
        shell: bash
        run: |
          set -e
          npx tauri build --bundles app,dmg --features custom-protocol \
            --config '{"bundle":{"createUpdaterArtifacts":false}}'
      - name: 收拢产物
        shell: bash
        run: |
          set -e
          mkdir -p out
          cp src-tauri/target/release/bundle/dmg/*.dmg out/
          ls -lh out/
      - uses: actions/upload-artifact@v4
        with:
          name: foundry-macos
          path: out/
          if-no-files-found: error
```

三处关键点：

1. **`--bundles app,dmg`**：仓库的 `tauri.conf.json` 里 `bundle.targets` 是 `["nsis","app"]`，nsis 在 darwin 上不适用。用命令行覆盖成 `app,dmg`，不必改配置。
2. **`createUpdaterArtifacts:false`**：macOS 上开着它会额外生成 `.app.tar.gz` 并要求签名密钥。自动更新这条线在 macOS 上要单独设计（endpoint + 签名），先关掉，产物就只剩一个 dmg。
3. **不需要任何 secret**：Windows 那边要 `TAURI_SIGNING_PRIVATE_KEY`（updater 签名），macOS 这边关掉 updater 后不需要任何密钥。

触发方式与 Windows 一致：push `v*` tag，或手动 `workflow_dispatch` 预演。

## 三、产物与官网链接

tag `v1.0.0` 构建出的文件名为：

```
玄铁铸造厂_1.0.0_aarch64.dmg
```

挂在 Release 资产上，下载地址形如：

```
https://github.com/MARKJY-China/XuanTie-Foundry/releases/download/v1.0.0/%E7%8E%84%E9%93%81%E9%94%BB%E9%80%A0%E5%8E%82_1.0.0_aarch64.dmg
```

官网页面直接链到该地址即可，不需要任何 CDN 或分发平台。注意文件名含中文，链接要做 percent-encoding；如果嫌麻烦，可在 workflow 里把产物重命名成 ASCII，例如：

```bash
mv out/*.dmg "out/XuanTie-Foundry_${GITHUB_REF_NAME}_aarch64.dmg"
```

## 四、用户侧：怎么装、怎么放行

### 装

1. 下载 `玄铁铸造厂_x.y.z_aarch64.dmg`；
2. 双击挂载，把「玄铁铸造厂」拖到旁边的 Applications 快捷方式；
3. 推出磁盘映像。

### 放行（首次打开必做其一）

因为没做公证，系统会提示「无法打开，因为 Apple 无法验证此 App 是否包含恶意软件」。

- **方式 A（图形界面）**：在 Finder 里**右键**点 App → 选「打开」 → 弹窗里再点「打开」。macOS 15 起，右键打开还可能在弹窗里只给「完成」，此时要到 **系统设置 → 隐私与安全性**，在页面底部点「仍要打开」。
- **方式 B（终端，一次搞定）**：

```bash
xattr -dr com.apple.quarantine /Applications/玄铁铸造厂.app
```

之后再双击即可正常启动。这条命令只是去掉"从网上下载"的标记，不改变 App 本身。

> 提示：如果你是从别的 Mac 拷贝/解压得到的，同样适用；`xattr -l` 可以查看该 App 上是否还挂着 `com.apple.quarantine`。

## 五、已知限制

- **只有 arm64**：`runs-on: macos-26` 是 Apple Silicon 机器，产物为 arm64，Intel Mac 需要 Rosetta 转译运行；若要 Intel 原生包，得再加 `macos-26-intel`（这是 Intel 镜像能用的最后一档，macOS 27 已不支持 Intel）。
- **runner 供给紧张**（与内存无关）：GitHub 提供的 macOS 机器池长期紧张（arm64 尤甚），任务可能长时间排队，偶发出现「未被分配到 runner」而 cancelled。这不是构建失败，重跑即可。
- **无自动更新**：macOS 侧没有 updater 产物，用户升级需要重新下载 dmg。

## 六、本地复核（可选）

在 Mac 上手动出一次包，确认 CI 与本地一致：

```bash
npm ci
npx tauri build --bundles app,dmg --features custom-protocol \
  --config '{"bundle":{"createUpdaterArtifacts":false}}'
```

产物在 `src-tauri/target/release/bundle/` 下的 `macos/` 与 `dmg/`。已验证的参考数据（v1.0.0-dev.4，macOS 27.3.1，Apple M3）：`.app` 14.72 MiB、`.dmg` 8.69 MiB，dmg 内含 App 与 `Applications` 软链，App 可正常启动。
