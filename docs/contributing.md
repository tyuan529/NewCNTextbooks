# 贡献指南

感谢你帮助改进 OpenCNTextbooks。

项目当前只聚焦小学和初中数学教材。

## 可以提交什么

每条教材资源尽量提供：

- 学段：小学或初中
- 年级
- 学科：数学
- 册别
- 版本或教材系列
- 出版社
- 出版或修订年份
- 官方页面链接
- 官方下载链接，如果有
- 版权或再分发状态
- 来源可靠性说明

## 元数据格式

资源记录放在：

- `data/textbooks.csv`
- `data/textbooks.json`

建议使用稳定 ID，例如：

```text
primary-math-pep-grade-1-first-volume-2024
junior-secondary-math-bnu-grade-7-first-volume-2024
```

## 关于 PDF 文件

请不要上传版权状态不明确的教材 PDF。

如果某个 PDF 明确允许再分发，且文件大小合适，可以考虑归档到本仓库。较大的文件应使用 GitHub Releases 或其他经过确认的存储方式。

如果权限不明确，只添加官方来源页面，并将 `archived_in_repo` 设为 `false`。

## 提交前检查

提交新资源前，请确认：

- 来源链接可以打开
- 来源是官方或可靠来源
- 年级、册别、出版社、版本清楚
- 没有猜测版权状态
- 资源属于当前范围
