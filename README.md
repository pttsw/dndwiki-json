# dndwiki-json

在 GitHub 存储 dndwiki 上使用的数据。

数据来自 [wiki-dnd-parser](https://github.com/pttsw/wiki-dnd-parser) 的 `output/` 目录，只收录其中的 `.json` 文件，目录结构与 `output/` 保持一致：

- `collection/`、`namelist/`、`contents/`、`generated/`、`tables/`：汇总、名单与目录数据
- `spell/`、`item/`、`bestiary/`、`class/`、`race/`、`adventure/`、`book/` 等：各类型的图鉴/内容数据（按来源分目录）
- 根目录的 `idMgr.json`、`tags.json`、`json-page.json`、`_json-page-wiki.json` 等：ID 对照、标签统计与页面映射

`*.xlsx`、日志与其他非 JSON 文件不在此仓库中。
