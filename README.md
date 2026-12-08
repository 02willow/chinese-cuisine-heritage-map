# 非遗中餐名录地图
## Chinese Cuisine Heritage Map

按地域探索中餐非遗档案，收藏感兴趣的条目，记录自己的美食足迹。

Explore Chinese culinary heritage through an interactive regional map, save entries, and keep a personal record of the traditions you have experienced.

**[访问网站 · Live Website](https://02willow.github.io/chinese-cuisine-heritage-map/)**  
[中文说明](#中文说明) · [English](#english) · [功能预览 · Screenshots](#screenshots)

![首页：全国地图与档案条目列表 · Homepage: national map and archive entries](homepage.jpg)

---

## 中文说明

### 项目介绍

非遗中餐名录地图是一个面向中文用户的个人网站项目，将中餐申遗档案中的清单条目整理为可按地区浏览、搜索和记录的交互式地图。

本站依据 UNESCO 第 02444 号申报档案所附 ICH inventory（附件 70212）第 2–28 页，收录其中的 **76 个编号条目**。条目涵盖烹饪技艺、食品制作技艺与相关食俗，并非只是一份菜名清单。网站为个人整理与展示项目。

### 主要功能

- **地域浏览** — 使用省级方格示意图（tile grid map），结合省、市、县区筛选查看条目。
- **关键词搜索** — 按地名、菜名或技艺名称查找相关条目。
- **档案阅读** — 查看项目简介、地理分布、相关社区与团体，以及档案出处。
- **个人记录** — 收藏条目、标记打卡，查看最近浏览记录。
- **图片分享** — 生成网站推荐图片、打卡清单图片或收藏清单图片，保留站名与网址。
- **记录备份** — 导出、导入打卡和收藏，导入时合并去重。

<a id="screenshots"></a>

### 功能预览 · Feature Preview

**搜索地名，查看相关条目 · Search by place**

搜索「西安」，联动查看地图中的地区与对应档案条目。  
Search for “西安” (Xi’an) to see the region and matching archive entries.

![搜索西安的地图与条目列表 · Search results for Xi’an](search-xian.jpg)

**点开条目，查看介绍与出处 · Read entry details and sources**

以「天津狗不理包子制作技艺」为例，查看简介、地图归类、相关社区与档案出处，也可以收藏或标记打卡。  
Open an entry to read its summary, geographic classification, associated communities, and source reference, then save it or mark a check-in.

![天津狗不理包子条目详情 · Tianjin Goubuli steamed bun entry details](entry-detail.jpg)

### 数据整理与实现

项目将档案阅读、地域索引和个人记录整合在同一页面中。

- 以档案条目编号作为稳定标识，同一条目涉及多个地区时保留其关联关系。
- 根据档案中的地域与社区信息建立省、市、县区索引，让地区筛选与条目列表联动。
- 采用响应式布局，随窗口宽度调整地图与条目列表的排列。
- 使用原生 HTML、CSS 和 JavaScript 实现，使用 Canvas 生成分享图片。
- 以单个 `index.html` 提供页面、样式、脚本与数据，通过 GitHub Pages 发布。

### 使用与本地运行

直接访问上方网站即可使用，无需注册。

也可以下载本仓库的 `index.html`，用浏览器打开，无需安装依赖或执行构建命令。本地文件可以浏览和生成图片；分享公开网站链接时，请使用线上版本。

打卡、收藏和最近 50 条浏览记录保存在当前浏览器中，不会自动跨浏览器或跨设备同步。换设备或清理网站数据前，可在页面底部的「个人记录与备份」中导出 JSON 文件，再到新浏览器导入。**备份只包含打卡和收藏，浏览记录不参与导出或导入。**

### 收录口径与反馈

本项目按附件第一部分的编号条目计数，同一条目可对应多个地区。地图中的地域关联用于浏览和检索，不表示相关传统仅存在于该地区。档案资料与本站整理内容的来源信息可在网站内查看。

欢迎通过 [GitHub Issues](https://github.com/02willow/chinese-cuisine-heritage-map/issues) 反馈问题或建议。涉及条目内容或地域归类时，附上条目名称、问题描述和可核对的资料，有助于后续修正。

### 原创声明

分享、引用或借鉴请注明站名与网址。全文转载、改编发布或商用本站原创内容，请先征得作者同意。第三方资料请遵循原出处要求。

---

## English

### Overview

Chinese Cuisine Heritage Map is a personal website project designed for Chinese-speaking users. It turns entries from the Chinese cuisine nomination dossier into an interactive resource for regional exploration, search, and personal collections.

The website covers **76 numbered entries** from pages 2–28 of the ICH inventory attachment (70212) to UNESCO nomination file 02444. These entries include culinary techniques, food-making practices, and related food traditions, rather than dishes alone. This is an independently organized presentation of the source material.

### Features

- **Regional browsing** — Explore a province-level tile grid map and filter entries by province, city or prefecture, and county or district.
- **Keyword search** — Find entries by place, dish, or technique name.
- **Archive details** — Read summaries, geographic information, associated communities and organizations, and source references.
- **Personal records** — Save favorites, mark check-ins, and revisit recently viewed entries.
- **Shareable images** — Generate website, check-in, and favorites images that include the website name and URL.
- **Backup and restore** — Export and import check-ins and favorites, merging records and removing duplicates.

[View feature screenshots](#screenshots)

### Data Organization and Implementation

The project brings archive exploration, regional indexing, and personal records together in one interface.

- Stable archive entry identifiers preserve the identity of entries associated with multiple regions.
- Province, city or prefecture, and county or district indexes connect geographic filters to the entry list.
- A responsive layout adapts the map and entry list to the available screen width.
- Vanilla HTML, CSS, and JavaScript power the interface; Canvas generates shareable images.
- A single `index.html` contains the page, styles, scripts, and data, with deployment through GitHub Pages.

### Usage and Local Preview

Open the live website above to get started. No account is required.

For a local preview, download `index.html` and open it in a browser. No dependency installation or build step is required. Local previews support browsing and image generation; use the live version to share the public website URL.

Check-ins, favorites, and the 50 most recently viewed entries are stored in the current browser and do not automatically sync across browsers or devices. Before switching devices or clearing site data, export a JSON backup from the backup section at the bottom of the page, then import it in the other browser. **Backups include check-ins and favorites only; browsing history is excluded.**

### Scope and Feedback

The entry count follows the numbered entries in the first section of the inventory attachment. An entry may be associated with more than one region. Geographic associations support browsing and search and do not imply that a tradition exists exclusively in the listed locations. Source information is available within the website.

Questions, corrections, and suggestions are welcome through [GitHub Issues](https://github.com/02willow/chinese-cuisine-heritage-map/issues). For content or geographic corrections, please include the entry name, a description of the issue, and a source that can be checked.

### Attribution and Reuse

Please credit the website name and URL when sharing, quoting, or drawing on this project. Please obtain the author's permission before republishing original content in full, publishing adaptations, or using original content commercially. Third-party materials remain subject to their original attribution and usage requirements.
