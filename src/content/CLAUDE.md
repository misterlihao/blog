# 寫文章

文章放:`posts/<locale>/<slug>.mdx`,`<locale>` 是 `zh-tw` 或 `ja`。

## 譯本配對(重要)

中日文版用**相同檔名(slug)**互相配對:

```
posts/zh-tw/my-post.mdx   ↔   posts/ja/my-post.mdx
```

- 允許只有單一語言(部分翻譯 OK),語言切換器會自動把缺的那語言變灰。
- slug 跨語言共用,所以**日文文章網址也是英文 slug**(`/ja/posts/my-post`)。
- 加日文版 = 在 `ja/` 下建一個**同名**檔案,不用改任何設定。

## frontmatter

```yaml
---
title: 標題              # 必填
description: 一句話摘要   # 選填,用於列表與 SEO/RSS
pubDate: 2026-07-23      # 必填,YYYY-MM-DD
updatedDate: 2026-07-25  # 選填
tags: [標籤A, 標籤B]      # 選填(中日文各自的標籤,不必對應)
draft: false             # 選填;true 只在 dev 顯示,不會發布
---
```

schema 定義在 `src/content.config.ts`。標題不用寫成 `#` 一級標題(頁面模板會自動渲染)。

## 草稿

frontmatter 加 `draft: true`,這篇就是草稿。可見性全部收斂在一個開關(`import.meta.env.DEV`):

- **dev(`npm run dev`)看得到**:頁尾點「草稿區」進 `/drafts`(跨語言列出所有草稿);草稿也會出現在正常列表(`/posts`、首頁、標籤頁),**置頂**並帶「草稿」徽章。
- **production 完全排除**:不會被 build,線上站沒有這頁,也**不進 sitemap、RSS、Pagefind 搜尋**。線上零洩漏。
- **`npm run preview` 也看不到草稿**(preview 跑的是 production build,這是刻意的)。要在 production 品質下看草稿目前沒有開關——需要就用 dev。

流程:

1. 寫作:加 `draft: true`,照常放進 `posts/{zh-tw,ja}/`。
2. 檢視:`npm run dev` → 頁尾「草稿區」或直接看列表(置頂帶徽章)。
3. 發布:拿掉 `draft: true`(或設 `false`)→ 推 `main` → CI 自動上線。

草稿可安心 commit 進公開 `main`:會跨機器同步、有版本歷史,但**永遠不會出現在線上站**(原始碼在公開 repo 可見,但這是已接受的取捨)。

> 相關程式:`src/lib/posts.ts`(`getPostsByLocale` 置頂、`getDrafts`)、`src/pages/drafts/[...rest].astro`(dev-only 頁,prod `getStaticPaths` 回傳 `[]`)、`src/components/PostCard.astro`(徽章)。徽章/頁面標題文字在 `src/config.ts` 的 `ui.draft` / `ui.drafts`。

## 美化元件

`.mdx` 裡可直接用,**不用 import**(元件清單與用法見 `../components/mdx/CLAUDE.md`):
- 裝飾型:`Callout` `Figure` `Gallery` `Quote` `Columns`/`Col`
- 結構型:`Steps` `Matrix` `Scale` `Term`

**排版平衡原則**:遇到大塊純文字時問兩題——
1. 裡面藏著可列舉/可對比/可排序的結構嗎? → 有 → 用結構型元件攤開。
2. 純論述? → 用 pull-quote(`Quote`)、粗體引導句、小標留白。**別為了圖而圖。**

## 圖片

放 `public/`,引用路徑要帶 base:`/blog/images/x.jpg`。
