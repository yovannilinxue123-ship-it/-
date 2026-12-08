# 借款利息台账 · 离线安装版

一个可安装到 iPhone 主屏幕的离线 Web App（PWA）。  
**首次通过 HTTPS 打开并安装后，可以断网启动、断网使用、断网导出；数据只保存在本机，不经过任何服务器。**

> 本版本不是 App Store 原生 App，也不是 `.ipa`。  
> 如果你需要真正的原生 iOS App（可上架 / 自动 iCloud 备份），需要 macOS + Xcode + Apple 签名；Windows 无法直接生成可安装的 `.ipa`。

---

## 1. 目录内容

```
index.html              应用主程序
manifest.webmanifest    PWA 清单（名称、图标、独立窗口）
sw.js                   Service Worker，离线缓存
icons/                  应用图标（180/192/512/maskable）
vendor/                 离线导出依赖：SheetJS / html2canvas / jsPDF
_headers                Netlify 缓存头（其他托管可忽略）
.nojekyll               GitHub Pages 忽略 Jekyll
README.md               本说明
```

**不要只上传 `index.html`。** 必须把本目录的全部内容一起上传，离线导出和安装图标才能正常工作。

---

## 2. 部署（首次需要联网）

### 方式 A：Netlify Drop（最简单，无需命令行）

1. 打开 <https://app.netlify.com/drop>。
2. 把本目录（或解压后的全部文件）拖进网页。
3. 等待生成一个 `https://xxxx.netlify.app` 网址。
4. 在 iPhone Safari 打开这个网址。
5. 等页面提示 **“离线资源已就绪，可断网从主屏启动”** 后，再做下一步安装。

### 方式 B：GitHub Pages

1. 新建一个仓库，把本目录全部文件上传到仓库根目录。
2. 仓库 Settings → Pages → 选择 `main` 分支、`/ (root)`。
3. 用 iPhone Safari 打开 Pages 给出的 HTTPS 网址。

### 方式 C：任何 HTTPS 静态托管

Vercel、Cloudflare Pages、自己的 HTTPS 静态服务器都可以。  
应用没有后端，所有文件都是静态资源。

### 重要限制

- **必须 HTTPS**（本机 `http://localhost` 调试除外）。  
  用电脑局域网 IP 的 `http://192.168.x.x` 打开时，Service Worker 无法注册，不能真正离线安装。
- 不要用微信 / QQ 内置浏览器打开；安装必须用 **Safari**。
- 更新时保持**同一个网址**；数据绑定当前网址（origin）。
- 如果部署在子目录，`index.html`、`sw.js`、`manifest.webmanifest`、`icons/`、`vendor/` 的相对位置必须保持不变。

本地调试（只用于电脑验证，不是给 iPhone 安装用的）：

```bash
cd 借款利息台账_离线版
python -m http.server 8139
# 电脑打开 http://localhost:8139/index.html
```

---

## 3. iPhone 安装步骤

1. 用 **Safari** 打开部署好的网址。
2. 点 Safari 的 **分享按钮**（方框 + 向上箭头）。
3. 向下找到 **“添加到主屏幕”**。
4. 名称保留“借款利息台账”，点“添加”。
5. 从主屏幕图标启动。之后应没有 Safari 地址栏，全屏运行。
6. **安装后第一次从主屏图标打开时保持联网几秒**，等页面提示“离线资源已就绪”；主屏 App 的缓存与数据是独立建立的，不会继承 Safari 的缓存。确认就绪后再开飞行模式测试一次。

> 建议：**先安装，再录入数据**。

### iOS 存储隔离（非常重要）

iOS 的主屏幕 Web App 与 Safari 的网站数据是**隔离**的：

- 在 Safari 里录入的数据不会自动出现在主屏幕 App；
- 主屏幕 App 里录入的数据也不会出现在 Safari；
- 如果已经在 Safari 录入，请先在 Safari 的“设置 → 导出 JSON 备份”，再安装，最后在主屏 App 的“设置 → 导入 JSON 备份”。

---

## 4. 数据保存与备份

本版本做了三层保护：

1. **localStorage**：同步主存，重启立即读取。
2. **IndexedDB**：每次保存同步写入 `latest`；并自动保留最多 30 个快照（约每 5 分钟 / 手动创建）。
3. **外部备份**：设置 → “分享备份到文件/iCloud” → 存到“文件”App / iCloud Drive；也可“导出 JSON”。

设置页可以：

- 查看保存状态、自动快照、持久化授权、已用空间；
- 立即创建快照；
- 从任意快照恢复（当前数据会先另存快照）；
- 申请持久化存储（`navigator.storage.persist`）；
- 分享/导出/导入 JSON；
- 安装说明。

### 必须知道的限制

**没有任何本地应用能保证“绝对不丢”。** 以下操作会删除 App 的本地数据：

- 删除主屏幕图标 / 卸载 App；
- 清理 Safari 网站数据 / 清除 App 数据；
- 手机丢失、损坏、恢复出厂；
- 更换域名 / 更换网址（数据按 origin 隔离）。

因此：

- 强烈建议 **每周至少做一次“分享备份到文件/iCloud”**；
- 换手机前务必导出 JSON；
- 删除主屏图标前先导出；
- 重要数据建议同时保留一份在电脑/iCloud。

---

## 5. 离线能力与导出

- 应用本体、图标、manifest、SW、SheetJS、html2canvas、jsPDF **全部在本目录**，不依赖 CDN。
- 首次联网安装后，Service Worker 缓存全部资源；断网冷启动可用。
- 断网时仍可导出 Excel / PNG / PDF / CSV / JSON。
- 在 iOS 独立模式下导出 Excel/PNG/PDF 会优先弹出系统分享面板；选择“存储到文件”即可保存。若系统不支持分享，则回退为浏览器下载。
- 首次安装/更新需要联网；更新后请再次联网打开一次，让新版本进入缓存。

---

## 6. 已验证内容（Windows + Edge 自动化，非 iPhone 真机）

- Service Worker 注册、完整资源缓存、页面被 SW 控制。
- 断网后重新打开应用仍可用，数据不丢。
- 断网导出 Excel（2 工作表、21 列、✔ 已交标记）、PNG（中文/合计）、PDF（1 页）。
- 清空 localStorage 后，从 IndexedDB 自动恢复全部数据。
- 手动快照创建、快照恢复。
- iOS UA 下显示“添加到主屏幕”提示，安装说明包含存储隔离警告。
- 390/375px 页面无横向溢出，表格容器内部滚动。

**未在 iPhone 真机上逐项验证**：iOS Safari 的分享面板、主屏图标、系统清理策略可能因 iOS 版本不同。建议先导入少量数据试运行，再正式录入。

---

## 7. 版本与更新

- 数据格式版本：`2`
- 离线缓存版本：`loan-ledger-offline-v1`
- 更新文件后，如果修改了 `sw.js` 或 vendor，请同步修改 `sw.js` 里的 `CACHE_VERSION`，否则老缓存可能继续生效。
- 更新时保持同一域名；数据不会因更新 HTML 而丢失，但仍建议先导出备份。
