# Korea travel guide — 4 languages

Static, single-page cheat sheets for travelling in Korea, built from the numbers on
[K-TripKit](https://ktripkit.com/?utm_source=github_guide&utm_medium=referral&utm_campaign=ktripkit_launch_202612) and published with GitHub Pages.

**Live:** https://hsangwoo84.github.io/korea-travel-toolkit-guide/

| Language | Page |
| --- | --- |
| English | [/](https://hsangwoo84.github.io/korea-travel-toolkit-guide/) · [/en/](https://hsangwoo84.github.io/korea-travel-toolkit-guide/en/) |
| 日本語 | [/ja/](https://hsangwoo84.github.io/korea-travel-toolkit-guide/ja/) |
| 繁體中文 | [/zh-tw/](https://hsangwoo84.github.io/korea-travel-toolkit-guide/zh-tw/) |
| 简体中文 | [/zh-cn/](https://hsangwoo84.github.io/korea-travel-toolkit-guide/zh-cn/) |

## What is on the page

Four numbers that decide a trip, each checked against the operator's published table
(December 2026):

1. **Tax refund** — a fixed amount per bracket, not 10%. ₩15,000–29,999 returns ₩1,000.
2. **Incheon Airport** — last all-stop AREX train: T1 23:38, T2 23:32; express ends 22:48.
3. **Taxi** — Seoul meter ₩4,800 for the first 1.6 km, ₩100 per 131 m, +40% 23:00–02:00.
4. **Climate Card** — break-even at 4 rides (1 day), 7 (3 days), 13 (7 days).

Every outbound link to K-TripKit carries
`?utm_source=github_guide&utm_medium=referral&utm_campaign=ktripkit_launch_202612`,
so traffic from this guide is attributable in GA4.

## 日本語

韓国旅行で実際に効く4つの数字（免税還付の段階表、仁川空港の終電、タクシー運賃、
気候同行カードの損益分岐）を、事業者の公表資料を基に1ページにまとめました。
ツール8種・ガイド6本・5言語、会員登録は不要です。

## 繁體中文 / 简体中文

韓國／韩国旅行最實用的四個數字：退稅級距、仁川機場末班車、計程車跳表、氣候同行卡回本點。
8 個工具、6 篇指南、5 種語言，免註冊。

## Structure

```
index.html            English (canonical)
en/index.html         English (same page, canonical → /)
ja/index.html         日本語
zh-tw/index.html      繁體中文
zh-cn/index.html      简体中文
assets/site.css       one stylesheet, no framework, no JS
assets/              screenshots and favicon
sitemap.xml · robots.txt · .nojekyll
```

No build step and no dependencies: the pages are plain HTML and CSS. Numbers are
maintained by hand; the source of every figure is linked on the corresponding
K-TripKit tool page.

## Field notes (updated 9 December 2026)

Each language page now links this week's K-TripKit field notes — the numbers behind the queues:

- Last trains after a concert: Jamsil, KSPO DOME, Gocheok — `/blog/jamsil-indoor-stadium-concert-guide-2026/`, `/blog/kspo-dome-gocheok-last-train-after-concert-2026/`
- Gimpo Airport to Seoul: three lines, three fares — `/blog/gimpo-airport-to-seoul-arrival-guide-2026/`
- Olive Young instant refund vs the airport — `/blog/olive-young-tax-refund-instant-vs-airport-2026/`
- Myeongdong vs Hongdae: where to stay — `/blog/myeongdong-vs-hongdae-where-to-stay-2026/`
- Climate Card break-even — `/blog/climate-card-1-3-7-day-breakeven-2026/`

All links carry `utm_source=github_guide`.
