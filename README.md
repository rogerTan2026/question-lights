# 問題五燈獎

數位創意創業思維 W1–W15 的課堂問題匿名點燈投票頁。

- 網址：https://rogertan2026.github.io/question-lights/
- 每位同學每題可點 1–5 盞燈，不記名；題目依全班燈數由高到低排列，即時更新。
- 票數存在 Supabase 專案 `question-lights`：`lamps` 表存每個匿名編號的燈數（不公開），`tally` 表存每題總數（公開、透過 Realtime 推送）。寫入只能透過 `set_lamp`、讀自己的燈只能透過 `my_lamps`。
- 頁面裡的 publishable key 是公開金鑰，可以放在前端。
