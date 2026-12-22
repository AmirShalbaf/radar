# خطای تقویم رویداد — 2026-12-22

تقویم رویداد کامل ساخته نشد. ته گزارش خطا:

```
�اقعی از تقویم دستی — متن ۳۹.

| رویداد | زمان (UTC) | انتظار | عدد واقعی | واکنش ۳۰ دقیقه |
|---|---|---|---|---|
| `nfp:2026-11-06` | 2026-11-06 13:30 | 65 هزار شغل — نظرسنجی Reuters به نقل Yahoo Finance، ۶ نوامبر ۲۰۲۶ | 165 هزار شغل؛ بیکاری 4.1٪ از 4.2٪؛ دستمزد ساعتی 0.4٪ ماهانه و 3.1٪ سالانه؛ اوت و سپتامبر جمعاً 84 هزار بالاتر اصلاح شد — اطلاعیه رسمی BLS، ۶ نوامبر ۲۰۲۶ | -0.18٪ — 76040.6 به 75899.9 |
| `cpi:2026-11-10` | 2026-11-10 13:30 | ماهانه 0.3٪، پایه ماهانه 0.2٪ — میانه بلومبرگ به نقل MUFG، ۱۰ نوامبر، و Business Standard، ۸ نوامبر ۲۰۲۶؛ تقویم babypips هر دو را 0.2٪ نوشت. عدد سالانه پیشین، 3.9٪ از forexfundamentals، کنار رفت: BLS نرخ سالانه اکتبر را منتشر نکرد | ماهانه 0.4٪، پایه ماهانه 0.3٪؛ نرخ سالانه منتشر نشد — BLS، ۱۰ نوامبر ۲۰۲۶ | -0.88٪ — 74404.8 به 73748.6 |
| | | درس: هر دو ماهانه یک پله بالاتر از میانه آمد و بیت‌کوین در ۳۰ دقیقه -0.88٪ رفت، دامنه 1.67٪. تقویم تک‌منبع عددی داده بود که اصلاً منتشر نشد؛ انتظار بازار را از دو منبع وارسی کن. یک نمونه است، نه قاعده | | |
| `nfp:2026-12-04` | 2026-12-04 13:30 | — | — | -0.43٪ — 52108.7 به 51883.4 |
| `fomc:2026-12-09` | 2026-12-09 19:00 | — | — | -2.73٪ — 50921.1 به 49530.6 |
| `cpi:2026-12-10` | 2026-12-10 13:30 | — | — | -0.72٪ — 48499.9 به 48150 |

## ۶ — اطلاعیه‌های فدرال‌رزرو، ۷ روز گذشته

قاعده ساده واژه: دسته سیاست پولی، یا واژه‌هایی مثل FOMC، نرخ تنزیل و صورت‌جلسه در عنوان — فرضیه آزمون‌نشده، ک۸۹.

| زمان (UTC) | عنوان | برچسب |
|---|---|---|
| 2026-12-21 21:00 | [Federal Reserve Board announces that its additional capital requirement for the largest and most complex banks will be maintained at 2026 levels through December 31, 2027, until its final rule revising the requirement takes effect](https://www.federalreserve.gov/newsevents/pressreleases/bcreg20261221a.htm) | دیگر |
| 2026-12-17 20:30 | [Federal Reserve Board invites comment on proposal to update more than 20 fixed-dollar thresholds across its banking regulations to reflect changes in the economy](https://www.federalreserve.gov/newsevents/pressreleases/bcreg20261217a.htm) | دیگر |
| 2026-12-17 16:00 | [Federal Reserve Board issues enforcement action with former employee of Heritage State Bank](https://www.federalreserve.gov/newsevents/pressreleases/enforcement20261217a.htm) | دیگر |
| 2026-12-17 16:00 | [Federal Reserve Board announces termination of enforcement action with Peoples-Marion Bancorp, Inc. and The Peoples Bank](https://www.federalreserve.gov/newsevents/pressreleases/enforcement20261217b.htm) | دیگر |

## ۷ — منبع‌ها

| منبع | وضعیت |
|---|---|
| federalreserve.gov — جلسه و صورت‌جلسه | ✅ |
| FRED — تورم مصرف‌کننده (CPI) | ⛔ FRED rid=10: هیچ تاریخی در پنجره — شکل صفحه عوض شده؟ |
| FRED — اشتغال (Employment Situation) | ⛔ FRED rid=50: هیچ تاریخی در پنجره — شکل صفحه عوض شده؟ |
| FRED — تورم مصرف شخصی (PCE) | ✅ |
| FRED — شاخص قیمت تولیدکننده (PPI) | ✅ |
| bea.gov — وارسی متقاطع PCE | ✅ همخوان |
| DefiLlama — شاخص آزادسازی | ✅ |
| CoinGecko — عرضه در گردش | ✅ |
| DefiLlama — پرونده هر نماد | ✅ |
| federalreserve.gov — اطلاعیه‌ها | ✅ |

```
