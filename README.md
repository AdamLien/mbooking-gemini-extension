# mBooking for Gemini CLI

Find beauty and wellness stores in Taiwan from Gemini CLI with [mBooking](https://mbooking.tw), the store directory by metabiz Co., Ltd. 用益網路科技股份有限公司.

**[Browse stores on mBooking](https://mbooking.tw/beauty/?utm_source=github&utm_medium=referral&utm_campaign=mbooking_gemini_cli&utm_content=store_directory)** · [Visit metabiz](https://metabiz.ai/?utm_source=github&utm_medium=referral&utm_campaign=mbooking_gemini_cli&utm_content=company_website)

This repository contains public client configuration only. The hosted MCP service and store directory are operated by metabiz.

**繁體中文：**在 Gemini CLI 用對話查詢台灣的美髮、美甲、美睫、醫美、按摩、健身房與瑜伽店家，取得電話、LINE 和店家原本的預約連結。

## What you can ask

- List the cities, categories, shopping areas and features the directory covers.
- Search stores by keyword, city, district, tags, service language, or features such as online booking, LINE contact and first-visit offers.
- Look up one store's public details: address, phone, LINE and its own booking link.
- Prepare a booking inquiry for one or more stores. Gemini returns an mBooking link; you review and send the inquiry yourself.

mBooking does not take bookings or payments. Every result points to the store's own phone, LINE or booking page.

## Install

Install [Gemini CLI](https://geminicli.com/docs/get-started/installation/), then run:

```sh
gemini extensions install https://github.com/AdamLien/mbooking-gemini-extension
```

No account or API key is needed. Start `gemini` and use `/mcp` to check the connection.

## Try it

```text
板橋府中附近有哪些可以線上預約的美睫店？
Find a nail salon in Taipei's Da'an District that serves customers in English.
台中西屯有首訪優惠的染髮店，幫我列三家和預約方式。
```

## Data and support

Gemini CLI sends your search requests to the hosted endpoint `https://mbooking.tw/mcp`. The connector uses them only to answer the request and does not write them to a database. It does not ask for personal data; a booking inquiry is only sent after you confirm it on mbooking.tw.

- [Privacy policy](https://mbooking.tw/beauty/ai/privacy/)
- [Terms of use](https://mbooking.tw/beauty/ai/terms/)
- [Support](https://mbooking.tw/beauty/ai/) or metabiz@metabiz.tw
- [Gemini CLI terms and privacy](https://geminicli.com/docs/tos-privacy/)

Store information comes from public sources and store owners. Opening hours, prices and services can change; confirm with the store before visiting. This integration does not imply Google endorsement.

## Public discovery

The [official gallery crawler](https://geminicli.com/docs/extensions/releasing/) discovers public repositories tagged `gemini-cli-extension` with a root-level `gemini-extension.json`. The MIT license covers this client package, not the hosted mBooking service or its data.

