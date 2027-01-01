# 2027 通書節氣與逐月明細｜Chinese almanac data

八字奇門網公開資料的 2027 年快照，適合製作節氣月曆、按月查詢通書或練習資料視覺化。收錄公曆 2027 年 12 個月、24 個節氣，以及黃道日與天赦日合併去重後的 185 條日期明細。其中 182 條為黃道日，全年 6 個天赦日中有 3 天同為黃道日。

An open snapshot of BaziWiki's Gregorian 2027 Chinese almanac for calendar widgets, monthly lookups, and data visualization. It contains 24 solar terms and 185 distinct dates selected under the almanac's Yellow Path and Tian-She (Heavenly Pardon) rules. Of the 185 dates, 182 are Yellow Path days. Three of the six Tian-She dates also meet that rule.

| 檔案 / File | 資料 / Contents |
|---|---|
| [2027-almanac.json](data/2027-almanac.json) | 公開 API 的原欄位與值，包括逐月明細、節氣、天赦日。Same fields and values as the public API, including monthly entries, solar terms, and Tian-She dates. |
| [2027-solar-terms.csv](data/2027-solar-terms.csv) | 從 JSON 的節氣欄位整理出來的 UTF-8 日期、時刻和繁體名稱。UTF-8 table of dates, times, and Traditional Chinese term names derived from the JSON. |

## 查詢與口徑 / How to use the data

- **節氣**用 UTC+8。JSON 的 `jieQi[].time` 和 CSV 的 `time_utc_plus_8` 需按該時區解讀。兩者都按公曆月份與時間排序。
- **月份**用公曆，`days[].d` 是月內日期，`monthGz` 是每月 15 日的月干支。月令以交節為界。四柱排盤的丁未年界採立春，JSON 的 `liChun` 帶有時區偏移。
- **宜項**在 `days[].yi` 每日最多列六個重點事項。空陣列表示這份摘要未列出宜項。婚禮或搬家等事情請查看當日明細，並與親友及當地登記機關核對。這份資料供民俗與曆法參考。
- Treat the JSON solar term timestamps and the CSV `time_utc_plus_8` column as UTC+8. The tables are grouped by Gregorian month and ordered chronologically.
- For a monthly lookup, combine the month's `month` and the row's `d` to construct a Gregorian date. `monthGz` gives the stem and branch for the 15th. A solar term can change the traditional month mid-month. BaziWiki's Four Pillars calculator uses the `liChun` instant as the year boundary.
- `days[].yi` contains up to six selected activity labels per day. An empty list means this summary provides no selected activity. The entries document traditional practices for reference. Confirm actual schedules and registration requirements locally.

Try the [interactive 2027 overview](https://baziwiki.com/zeri-2027?utm_source=github&utm_medium=referral&utm_campaign=almanac2027) or open [May 15 in the day calendar](https://baziwiki.com/wannianli?utm_source=github&utm_medium=referral&utm_campaign=almanac2027#date=2027-05-15). 日曆連結使用 `#date=YYYY-MM-DD`，開啟時會直接選中當天。

[實例：從五個週末看婚期，讀懂「未列」和「忌」的差別](examples/wedding-2027/) · 內附兩張原圖。

## 來源與授權 / Source and license

引用時請標示「八字奇門網（BaziWiki）2027 通書公開資料」。附上[原始資料連結](https://baziwiki.com/api/public/2027-almanac.json)、[CC BY 4.0 授權連結](https://creativecommons.org/licenses/by/4.0/)並註明改動。此處 JSON 只重新排版，CSV 則抽出並拆分原有節氣的日期、時刻與名稱。

Please credit “BaziWiki (八字奇門網), 2027 Chinese Almanac Open Data,” link to the [source API](https://baziwiki.com/api/public/2027-almanac.json) and the [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/), and indicate modifications. This snapshot reformats the JSON and extracts the existing term dates, times, and names into CSV. See the [license notice](LICENSE) for attribution details.
