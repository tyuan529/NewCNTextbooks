# NewCNTextbooks

NewCNTextbooks 是一个面向中文教材的开放资源索引项目。当前版本先聚焦 **小学数学** 和 **初中数学**，目标是帮助国内学生、海外华人家庭、自学者、教师，以及数学教育研究者更方便地找到可靠的教材入口。

项目维护者：[tyuan529](https://github.com/tyuan529)

## 当前范围

| 学段 | 学科 | 状态 |
| --- | --- | --- |
| 小学 | 数学 | 建设中 |
| 初中 | 数学 | 建设中 |

V1 暂不收录：

- 高中教材
- 大学教材
- 非数学学科
- 来源不明的第三方 PDF 搬运链接
- 未确认授权的扫描版、网盘版、论坛版教材

## 收录原则

本项目优先做 **资源索引**，不默认搬运 PDF 文件。

每条资源尽量记录：

- 教材名称
- 学段、年级、册别
- 学科
- 版本或教材系列
- 出版社
- 出版或修订年份
- 官方页面
- 官方下载链接
- 是否已在本仓库归档
- 版权与再分发状态

PDF 文件只有在来源可靠、文件大小合适，并且确认允许再分发时，才考虑放入仓库或 GitHub Releases。权限不明确时，只保留官方来源链接。

## 数据文件

主要资源表：

- [`data/textbooks.csv`](data/textbooks.csv)
- [`data/textbooks.json`](data/textbooks.json)
- [`data/schema.json`](data/schema.json)

字段说明见 [`data/schema.json`](data/schema.json)。

当前已收录索引：

- 人教版小学数学：一年级至六年级，上册/下册
- 人教版初中数学：七年级至九年级，上册/下册
- 小学四、五、六年级上册已按本地文件夹中的 2026 秋季新版进行标记

本仓库不归档教材 PDF 文件，只保留资源索引、来源说明和本地校验信息。

## 项目结构

```text
NewCNTextbooks/
  data/
    textbooks.csv
    textbooks.json
    schema.json
  docs/
    resource-criteria.md
    copyright-and-takedown.md
    contributing.md
    resource-submission-template.md
```

## 如何贡献

贡献新资源时，请先提供来源信息，不要直接上传教材 PDF。详见 [`docs/contributing.md`](docs/contributing.md)。

如果只是想快速提交一条教材线索，可以使用 [`docs/resource-submission-template.md`](docs/resource-submission-template.md)。

## 版权说明

教材内容版权归原作者、出版社及相关权利人所有。本项目不主张拥有第三方教材内容的版权。

如果你是权利人或授权代表，认为某条资源需要删除、修正或补充说明，请参考 [`docs/copyright-and-takedown.md`](docs/copyright-and-takedown.md)。

## English Summary

NewCNTextbooks is a curated index of publicly accessible Chinese mathematics textbook resources. The first stage focuses on primary and junior secondary mathematics. The project prioritizes official source links and does not archive PDF files unless redistribution is clearly permitted.
