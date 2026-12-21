<p align="center">
  <img src="assets/journal-logo-home-288.webp" alt="Journal Scout" width="112">
</p>

<div align="center">

# Journal Scout Site

**简体中文** · [English](./README.md)

**[打开 Journal Scout](https://journal.scansci.com/)**，用刊名、会议名、缩写或 ISSN 查询期刊指标与会议等级。需要直接筛选文献库时，可使用 [Zotero 插件](https://github.com/Rimagination/journal-scout-zotero)。

[高校与自定义目录](https://journal.scansci.com/catalogs.html) · [插件安装](https://journal.scansci.com/extension-install.html) · [更新记录](https://journal.scansci.com/updates.html)

</div>

## 快速开始

用一篇论文上的 ISSN 搜索期刊，打开结果页，核对刊名、刊号和指标年份。只有缩写时，先对照完整名称，避免把同名刊物或不同会议混在一起。

## 使用场景

| 任务 | 操作 | 结果 |
| --- | --- | --- |
| 核对投稿期刊 | 在网页按刊名或 ISSN 查询 | 查看影响因子、JCR 分区等已收录指标 |
| 按学校目录匹配等级 | 打开[高校与自定义目录](https://journal.scansci.com/catalogs.html)，按学校或分类查找 | 下载可用的标准 Excel 文件，或在本机预览自己的表格 |
| 浏览论文网页时查看指标 | 从[安装页](https://journal.scansci.com/extension-install.html)选浏览器与安装渠道 | 在已支持的网站上显示期刊或会议标签 |
| 筛选 Zotero 文献 | 安装独立的 [Journal Scout for Zotero](https://github.com/Rimagination/journal-scout-zotero) | 在条目列表和侧栏查看指标，用高级搜索筛选已归档记录 |

## 文件与使用边界

目录页无需登录。本地表格使用名称、等级和类型三列，最多 5,000 行、1 MB。先删掉或替换模板示例，再检查、预览并下载标准 Excel。表格在本机处理。页面未启用在线投稿、审核与订阅，不请求目录 API。校徽来自 ScanSci Logo 库已发布的 WebP 素材。目录格式及发布步骤见[操作说明](docs/catalogs.md)。

浏览器扩展和 Zotero 插件各自发布。Edge 与 Chrome 用户可从 [Edge 加载项](https://microsoftedge.microsoft.com/addons/detail/journal-scout-%E6%9C%9F%E5%88%8A%E5%88%86%E5%8C%BA%E4%B8%8E%E5%BD%B1%E5%93%8D%E5%9B%A0%E5%AD%90/jehpajedcihlfkcichdodghfigadcmbk)、[Chrome 应用商店](https://chromewebstore.google.com/detail/journal-scout-%E6%9C%9F%E5%88%8A%E5%88%86%E5%8C%BA%E4%B8%8E%E5%BD%B1%E5%93%8D%E5%9B%A0%E5%AD%90/mnoflinhlbochdphhmjogjfnokncpoec)安装，或选官网的离线包。商店审核通过后才会推送更新。切换渠道时先停用旧扩展，避免标签重复。不同扩展 ID 间的设置不会自动迁移。

本仓库安装页列出的发行文件包括 Chromium 离线包和 Safari Mac 临时测试包 v0.1.14、Firefox 签名包 v0.1.11 和 Zotero 插件 v0.1.3.1。Safari 测试包适用于 macOS Safari 18.4 及以上，尚未实机验证。请以安装页各渠道标注为准。

## 网站与数据维护

此仓库发布静态网页、安装文件和公开汇总。完整期刊库、私有来源及其构建流程由私有仓库 `Rimagination/journal-scout` 和 ScanSci 的 D1 服务维护。请勿提交 `data/journals.json`、`data/search_index.json`、`data/related_index.json`、`data/journal_chunks/` 等逐条数据或完整维护表 `data/official_apc_prices.json`。

线上数据库主要通过以下接口提供检索、详情与指标。

- `GET https://www.scansci.com/api/journals/search`
- `GET https://www.scansci.com/api/journals/detail?id=...`
- `GET https://www.scansci.com/api/journals/metrics?issn=...`

文章处理费（APC）公开索引包括 `data/official_apc_issns.json`、`data/official_apc_lookup_index.json` 和 `data/official_apc_records/`。[更新工作流](.github/workflows/update-apc.yml)每周一从出版商价目表刷新数据，变更提交后触发 GitHub Pages 部署。

## 插件发布指南

### 浏览器扩展

1. 在 [安装页源码](extension-install.html) 与 `downloads/` 同步更新真实发布的包、下载链接、显示版本及 `journal-scout-manual-version`。扩展用该元标签检查新版。保留历史版本，浏览器与 Zotero 的记录分开。只在 [updates.html](updates.html) 加入已发布且带日期的重要更新。
2. 核对实际商店页面后，再同步卡片的 `data-channel-version` 与可见版本号。待审核版本不能当作已发布版本。脚本分段比较版本号，只给较新的渠道标注 NEW。相同或未知时均不显示。
3. 安装页按需读取 [网站覆盖列表](data/extension-site-coverage.json)。用实际发布包的清单和实现核对中英文网站、列表适配与元数据识别，更新覆盖版本及缓存键，避免提前列出未发布的功能。
4. 运行以下检查。

```bash
node --test tests/extension-version.test.mjs
node --test tests/browser-install-options.test.mjs
```

### Zotero 插件与数据更新

[Zotero 安装入口](zotero.html)跳到安装页的独立分区。只发布不含私人分级表的普通构建。同步更新 XPI、链接、兼容范围和版本号。`assets/zotero-icon.png` 为 Zotero 桌面端提取的 256 像素原图标，用于标识目标应用。

[更新信号](data/zotero-data-release.json)包含数据修订号、已发布插件版本和可选的精确标签映射，不含完整期刊库或可执行代码。客户端约每 24–36 小时随机检查。先更新当前条目，其他条目查看时再更新，不会触发全库扫描。

检索 API 上线新数据后，按任务选择下列命令之一。第二条为添加 API `tags` 返回值的精确映射，第三条移除该映射。将示例字段替换为实际值，核对生成的 JSON 后按网站流程发布。

```bash
python scripts/zotero_release.py --data
python scripts/zotero_release.py --data --tag-match "Example raw tag" --tag-label "Example label" --tag-kind hq
python scripts/zotero_release.py --data --remove-tag "Example raw tag"
```

脚本将激活时间设在 65 分钟后，以等待一小时 API 缓存过期。客户端另加最多 30 分钟的随机延迟。新增 API 字段需要相应代码支持，内置商科目录更新需要重新发布插件。

发布新版插件时，先上架 XPI 并更新安装页，再用 `python scripts/zotero_release.py --plugin-version 0.1.3.1` 更新信号。请将示例版本替换为已发布版本。该信号会提示用户下载，不会自行安装。

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fjournal-scout-site&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fjournal-scout-site&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fjournal-scout-site&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/journal-scout-site">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fjournal-scout-site&type=date&legend=top-left)
