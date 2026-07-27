# URL Seeker

URL Seeker 是一款先进的 dorking 工具，用于发现与目标域名相关的 URL，同时还包含 SQL 注入扫描功能。这允许用户识别潜在的漏洞，在传统的 URL 发现之外提供全面的安全评估。

![Url_SeekerB](https://github.com/0MeMo07/URL-Seeker/assets/103096364/51af6ded-e410-4d50-9b57-89bc6551eb7e)

## 目录

- [简介](#简介)
- [特性](#特性)
- [安装](#安装)
- [使用](#使用)
- [选项](#选项)
- [输出](#输出)
- [贡献](#贡献)
- [许可证](#许可证)
- [免责声明](#免责声明)

## 简介

URL Seeker 是一款基于 Python 的工具，旨在简化发现与目标域名相关 URL 的过程。它利用增强的 dorking 技术并支持多线程以获得更快的执行结果。

## 特性

- 增强的 dorking，支持随机选择 dorks。
- 提供将排序后或未排序的 URL 保存到文件的输出选项。
- 用户友好的命令行界面。

## 安装

1. 克隆仓库：

    ```bash
    git clone https://github.com/0MeMo07/URL-Seeker.git
    ```

2. 进入项目目录：

    ```bash
    cd URL-Seeker
    ```

3. 安装必要的依赖项：

    ```bash
    pip install -r requirements.txt
    ```

## 使用

要使用 URL Seeker，请运行以下命令：

```bash
python url_seeker.py
```
## 按照屏幕提示操作

按照屏幕上的提示配置扫描参数并启动扫描。

## 选项

URL Seeker 使用 `argparse` 进行命令行参数解析。可用选项如下：

- `--sites`: 目标域名（例如 .com, .org, .net）
- `--dorks`: Dorks 数量（0 表示全部，默认值: 0）
- `--threads`: 线程数（推荐范围: 50-500）
- `--pages`: 每个 Dork 的页数（25 到 100 之间，以 25 为增量）
- `--rdork`: 如果希望随机选择 dorks 则输入 'Y'，否则输入 'N'
- `--S`: URL 或 .txt 文件
- `--O`: 自动执行 SQL 注入扫描

**使用示例：**

### Dork 搜索
```bash
python url_seeker.py --sites .com --dorks 10 --threads 50 --pages 50 --rdork Y
```
### 在 dork 扫描完成后自动进行 SQL 注入扫描 --O

```bash
python url_seeker.py --sites .com --dorks 10 --threads 50 --pages 50 --rdork Y --O
```
或者

```bash
python url_seeker.py --O
```
### SQL 注入扫描
如果您输入 `--S` 后面接 url 或 .txt 文件，它将扫描 SQL 注入

```bash
python url_seeker.py --S url or .txt
```
## 如果您想通过交互式输入运行：

```bash
python url_seeker.py
```
## 输出

扫描完成后，您可以从以下输出选项中选择：

1. 将当前排序后的 URL 保存到文件。
2. 将当前未排序的 URL 保存到文件。
3. 打印所有未排序的 URL。
4. 打印所有排序后的 URL。
5. 对排序后的 URL 进行 SQL 注入扫描。
6. 对未排序的 URL 进行 SQL 注入扫描。

输入相应的数字来选择选项。

## 贡献

欢迎贡献！如果您有任何想法、增强功能或 bug 修复，请提交 pull request。

## 许可证

本项目基于 MIT 许可证授权。

## 免责声明

请负责任地使用此工具，并遵守相关法律法规。作者不对因使用此工具而造成的任何误用或损害负责。
