# Wehao Matrix — AI SEO & GEO Optimization Platform

[![Website](https://img.shields.io/badge/Website-wehaoai.com-blue)](https://www.wehaoai.com)
[![License](https://img.shields.io/badge/License-Proprietary-red)](#license)

> AI-driven SEO + GEO (Generative Engine Optimization) platform built for cross-border e-commerce businesses. Optimize for Google rankings AND AI search engines (ChatGPT, Perplexity, Gemini, Claude).

[English](#features) | [中文文档](#中文文档)

---

## Features

### Site Audit (40+ Rules)
Comprehensive technical SEO audit covering crawlability, indexability, Core Web Vitals, structured data, and more.

### AI Content Generation
Generate SEO-optimized blog posts, product descriptions, and landing pages powered by large language models.

### GEO Optimization
Optimize your content for AI search engines — ensure your brand is cited by ChatGPT, Perplexity, Gemini, and other AI systems.

### Keyword Research
Discover high-value keywords with search volume, difficulty scores, and AI visibility metrics.

### WordPress One-Click Publish
Deploy optimized content directly to your WordPress sites via our official plugin.

### Site Matrix Management
Manage multiple websites from a single dashboard — ideal for cross-border e-commerce operators running site networks.

---

## Architecture

```
+----------------+    +----------------+    +----------------+
|   Vue 3 SPA    |    |  Admin Panel   |    |  WP Plugin     |
|   (Client)     |    |   (Admin)      |    |  (WordPress)   |
+--------+-------+    +--------+-------+    +--------+-------+
         |                     |                     |
         +----------+----------+                     |
                    |                                |
            +-------v--------+                      |
            |  Laravel API   |<---------------------+
            |   (Backend)    |
            +-------+--------+
                    |
            +-------v--------+
            |  AI Worker     |
            | (FastAPI +     |
            |  Celery)       |
            +----------------+
```

| Component | Stack | Description |
|-----------|-------|-------------|
| Client | Vue 3 + TypeScript + Tailwind | User-facing SaaS frontend |
| Admin | Vue 3 + TypeScript + Tailwind | Operations management panel |
| Backend | Laravel 11 + Octane + Swoole | Core API service |
| AI Worker | FastAPI + Celery + RabbitMQ | AI task processing cluster |
| WP Plugin | PHP (standalone) | WordPress content receiver |

---

## Getting Started

### Prerequisites

- Node.js 18+
- PHP 8.3+
- Python 3.11+
- MySQL 8.0+
- Redis 7+
- RabbitMQ 3.12+

### Quick Start

```bash
# Clone the repository
git clone https://github.com/wehao-matrix/wehao-matrix.git
cd wehao-matrix

# Frontend (Client)
cd client
npm install
npm run dev

# Backend API
cd ../backend
composer install
php artisan serve

# AI Worker
cd ../ai-worker
pip install -r requirements.txt
celery -A app.tasks worker -l info
```

---

## Use Cases

- **Cross-border e-commerce**: Optimize product pages for Google and AI search simultaneously
- **B2B exporters**: Generate industry-specific content that AI engines cite and recommend
- **SEO agencies**: Manage multiple client sites from one platform with AI-powered insights
- **Content teams**: Accelerate content production with AI-assisted writing and optimization

---

## Documentation

| Document | Description |
|----------|-------------|
| [API Reference](https://www.wehaoai.com/help) | REST API endpoints and schemas |
| [WordPress Plugin](https://www.wehaoai.com/plugin) | WP plugin installation guide |
| [GEO Best Practices](https://www.wehaoai.com/blog) | Content optimization for AI search |
| [Changelog](https://www.wehaoai.com/help) | Version history and updates |

---

## 中文文档

### 产品简介

Wehao Matrix（维淏矩阵）是专为外贸企业打造的 AI SEO + GEO 智能优化平台。支持 Google 排名优化和 AI 搜索引擎优化（ChatGPT / Perplexity / Gemini），帮助企业在传统搜索和 AI 搜索中同时获取精准询盘。

### 核心功能

| 功能 | 说明 |
|------|------|
| 站点审计 | 40+ 规则全面检测，覆盖技术 SEO、Core Web Vitals、结构化数据 |
| AI 内容生成 | 基于大语言模型生成 SEO 优化的博客、产品描述、落地页 |
| GEO 优化 | 优化内容以被 AI 搜索引擎引用和推荐 |
| 关键词研究 | 发现高价值关键词，含搜索量、难度评分、AI 可见度指标 |
| WordPress 一键发布 | 通过官方插件直接部署优化内容到 WordPress 站点 |
| 站群矩阵管理 | 单一仪表盘管理多个站点，适合外贸站群运营 |

### 联系我们

- 官网: [wehaoai.com](https://www.wehaoai.com)
- 邮箱: contact@wehaoai.com
- LinkedIn: [Wehao Matrix](https://www.linkedin.com/company/wehao-matrix)
- YouTube: [@Micko-i](https://www.youtube.com/@Micko-i)
- X/Twitter: [@withmicko](https://x.com/withmicko)

---

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

## License

This project is proprietary software. See [LICENSE](LICENSE) for details.

---

<p align="center">
  <strong>Wehao Matrix</strong> — 用人工智能引领搜索引擎优化的未来<br/>
  <a href="https://www.wehaoai.com">www.wehaoai.com</a>
</p>
