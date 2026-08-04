# Setayesh | ستایش — Multi-Platform Print Shop Ordering System

A full ordering platform built for **Setayesh**, an Iranian print & advertising shop — spanning a Telegram bot, a Bale bot, a Telegram Mini App, and a full e-commerce website, all sharing one product catalog.

> Source code is private (client project). This repo is a showcase of the architecture and features.

🔗 Live site: [3tayesh.ir](https://3tayesh.ir)
🤖 Telegram bot: [@setayesh_order_bot](https://t.me/setayesh_order_bot)

## What it does

Customers browse a catalog of print products (business cards, banners, stamps, brochures, envelopes, flags, memorial notices, and more), pick a sample design, and get guided through spec selection by an AI assistant — conversationally, in Persian — on whichever platform they prefer. Every sample image is watermarked with the shop's own branding.

## Highlights

- **AI-driven ordering** — an LLM (Qwen3.5 via ArvanCloud AI Gateway) collects product specs conversationally and is reachable from anywhere in the flow with a trigger word.
- **Cross-platform bot code reuse** — the same aiogram v3 handlers power both the Telegram bot and the Bale bot, by pointing the HTTP session at Bale's Telegram-compatible API.
- **Shared catalog, single source of truth** — a SQLite database backs the bots, the Mini App, and the Django website simultaneously.
- **Telegram Mini App** — a FastAPI-backed in-app ordering experience.
- **Full storefront** — Django site with accounts, cart, checkout, order history, price list, price inquiry, download center, news, and a floating AI chat widget.
- **Automated watermarking pipeline** — sample images are watermarked with the shop's logo, with tooling to detect and strip out third-party marks from source designs.

## Stack

`Python` · `aiogram v3` · `FastAPI` · `Django` · `SQLite` · `Pillow` · `nginx` + `gunicorn` on Ubuntu

## Author

[Navid Haghpanah](https://github.com/navidhaghpanah)
