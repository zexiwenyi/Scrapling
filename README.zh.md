# Scrapling · 中文使用说明

> 自适应网页抓取框架：从单次请求到整站爬取一体化，支持隐身抓取、动态浏览器、Spider 并发与 AI/MCP 集成。
>
> 来源仓库：https://github.com/zexiwenyi/Scrapling ｜ 可见性：公开 ｜ 主分支：main
> 最后同步：2026-06-21 ｜ 文件数：276

## 一、这是什么

`Scrapling` 是一个自适应的 Web Scraping 框架，覆盖从单次请求到全规模爬取的各种场景。它提供类 Scrapy 的 Spider API、多种 Fetcher（HTTP、隐身、动态浏览器）、智能元素重定位、会话管理与内置 MCP Server，便于与 AI 助手配合做数据提取。本仓库为上游项目的 fork/镜像副本，原 README 提供多语言版本，含详细特性、基准与免责声明。

## 二、核心机制

- **Spiders 全爬虫框架**：`start_urls` + 异步 `parse` + `Request`/`Response`；支持并发限制、每域限速、下载延迟、多会话路由、断点续爬（Ctrl+C 暂停、`crawldir` 恢复）、流式 `async for item in spider.stream()`、被封请求检测重试、`robots_txt_obey` 合规开关与开发模式（首次缓存、后续回放）。
- **三类 Fetcher**：`Fetcher`（HTTP，可伪造 TLS 指纹/请求头、支持 HTTP/3）、`StealthyFetcher`（隐身与指纹伪装，处理 Cloudflare Turnstile/Interstitial）、`DynamicFetcher`（Playwright Chromium / Chrome 完整浏览器自动化）。
- **会话管理**：`FetcherSession` / `StealthySession` / `DynamicSession` 管理 cookie 与状态；`ProxyRotator` 支持轮换代理与按请求覆盖；可选 DoH 防 DNS 泄漏；支持域名/广告屏蔽。
- **自适应解析**：网站改版后用相似度算法重新定位元素；支持 CSS、XPath、文本、正则、`find_all`、`find_by_text`，以及 `find_similar()`、父子兄弟导航与自动选择器生成。
- **性能设计**：懒加载与优化数据结构降低内存占用，JSON 序列化比标准库快约 10 倍；官方称 92% 测试覆盖率与完整类型标注。
- **AI 集成**：内置 MCP Server，先由 Scrapling 定向抽取内容再交给 AI（Claude/Cursor 等），减少 token 消耗；提供 IPython 交互 Shell 与 `extract` 命令、curl 转 Scrapling 请求等工具。

## 三、目录结构

```
Scrapling/
├── .github/          # CI 工作流与模板
├── agent-skill/      # AI Agent / OpenClaw 技能定义
├── docs/ / images/   # 文档（含多语言 README）与图片资源
├── scrapling/        # 核心库（fetchers / spiders / parser / cli 等）
├── tests/            # 测试代码
├── benchmarks.py / Dockerfile  # 性能基准与容器镜像
├── pyproject.toml    # 项目与依赖定义
├── server.json       # MCP Server 配置
└── README.md         # 原说明（多语言特性与免责声明）
```

## 四、快速开始

### 安装（需 Python >= 3.10）

```bash
pip install scrapling
```

基础安装只含解析引擎；使用 fetchers/spiders 需装额外依赖与浏览器：

```bash
pip install "scrapling[fetchers]"
scrapling install           # 安装浏览器与系统依赖
scrapling install --force   # 强制重装
```

可选扩展：`scrapling[ai]`（MCP Server）、`scrapling[shell]`（交互 Shell 与 `extract`）、`scrapling[all]`（全部）。Docker 镜像：

```bash
docker pull pyd4vinci/scrapling
```

### HTTP 请求与解析

```python
from scrapling.fetchers import Fetcher, FetcherSession
with FetcherSession(impersonate='chrome') as session:
    page = session.get('https://quotes.toscrape.com/', stealthy_headers=True)
    quotes = page.css('.quote .text::text').getall()
# 一次性请求
page = Fetcher.get('https://quotes.toscrape.com/')
quotes = page.css('.quote .text::text').getall()
```

### 隐身与动态浏览器

```python
from scrapling.fetchers import StealthyFetcher, DynamicFetcher

page = StealthyFetcher.fetch('https://nopecha.com/demo/cloudflare')
data = page.css('#padded_content a').getall()

page = DynamicFetcher.fetch('https://quotes.toscrape.com/')
data = page.css('.quote .text::text').getall()
```

### Spider 爬取并导出

```python
from scrapling.spiders import Spider, Response

class QuotesSpider(Spider):
    name = "quotes"
    start_urls = ["https://quotes.toscrape.com/"]
    concurrent_requests = 10

    async def parse(self, response: Response):
        for quote in response.css('.quote'):
            yield {
                "text": quote.css('.text::text').get(),
                "author": quote.css('.author::text').get(),
            }
        next_page = response.css('.next a')
        if next_page:
            yield response.follow(next_page[0].attrib['href'])

result = QuotesSpider().start()
result.items.to_json("quotes.json")
```

断点续爬：`QuotesSpider(crawldir="./crawl_data").start()`，Ctrl+C 暂停后再次传入相同 `crawldir` 即恢复。

## 五、注意事项

- **上游关系**：本仓库为 fork/镜像，上游为 `D4Vinci/Scrapling`（https://github.com/D4Vinci/Scrapling）；原 README 有官方简体中文版，引用请遵循上游 LICENSE 并保留原作者署名。
- **合规边界**：原 README 明确声明仅供教育与研究用途，使用者需遵守当地及国际数据抓取与隐私法律，尊重网站服务条款与 `robots.txt`；作者与贡献者不对滥用负责。
- **反检测能力**：`StealthyFetcher`、指纹伪装与 Cloudflare 绕过属敏感能力，请勿用于规避访问控制、批量滥用或侵犯隐私的场景。
- **安装易错点**：未装 `[fetchers]` 或未运行 `scrapling install` 就导入 `scrapling.fetchers` / `scrapling.spiders` 会报 `ModuleNotFoundError`。
- **文档完整性**：原 README 约 31 KB，含赞助、基准、多语言链接与大量示例；本说明基于核心特性、入门、安装与免责声明章节提炼，完整 API 请查阅官方文档。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/Scrapling
- 上游项目：https://github.com/D4Vinci/Scrapling
- 官方文档：https://scrapling.readthedocs.io
