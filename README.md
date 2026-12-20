# 巨商全能百科

巨商（Gersang）百科網站：怪物、傭兵、技能、道具、地點、NPC、任務、計算工具，同國際服拍賣所每日價錢。

- 網站：https://canwtw.github.io/gersang-wiki/
- 共享編輯（怪物組合、修改內容）存喺 Supabase。
- `prices.json` 由電腦上嘅 `auction_prices.py` 自動讀拍賣所截圖後更新。

## 國際服官方商城（GP）

`official-mall.json` 記錄國際服官方商城公開商品標價、分類、來源分頁及查核時間，與 `prices.json` 分開。比率只使用可確認同款、單位相同的國際服拍賣單價，不使用 NPC 代價。無拍賣資料或無法確定品項及包裝時只列 GP。過期的拍賣紀錄顯示為歷史參考，並非即時收入或實際成交價。
