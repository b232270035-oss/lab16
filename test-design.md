# Тасалбарын үнэ · Тестийн дизайн

Хүлээгдэх үнийг TicketPricing-ийн Javadoc дахь дүрмээр төгрөгөөр тооцов. IAE нь IllegalArgumentException.

## 1. Эквивалент ангиуд (EP)

| ID | Оролт | Муж | Үр дүн |
|---|---|---|---|
| E1 | Нас | < 0 | IAE |
| E2 | Бага нас | 0–5 | 0 |
| E3 | Хүүхэд | 6–17 | 5000 |
| E4 | Том хүн | 18–64 | 10000 |
| E5 | Ахмад | 65–120 | 4000 |
| E6 | Нас | > 120 | IAE |
| F1 | weekend | false | Суурь үнэ хэвээр |
| F2 | weekend | true | Суурь үнэ × 120 / 100 |
| F3 | groupSize | < 1 | IAE |
| F4 | groupSize | 1–9 | Хөнгөлөлтгүй |
| F5 | groupSize | ≥ 10 | Өдрийн үнийг × 85 / 100 |

## 2. Зааг утгууд (BVA)

| Зааг | Оролтууд | Шалгах өөрчлөлт |
|---|---|---|
| −1 / 0 | −2, −1, 0, 1 | Зөвшөөрөх хамгийн бага нас |
| 5 / 6 | 4, 5, 6, 7 | Үнэгүйгээс 5000 |
| 17 / 18 | 16, 17, 18, 19 | 5000-аас 10000 |
| 64 / 65 | 63, 64, 65, 66 | 10000-аас 4000 |
| 120 / 121 | 119, 120, 121, 122 | Зөвшөөрөх хамгийн их нас |
| Бүлэг 0 / 1 | −1, 0, 1, 2 | Нэг хүнээс эхэлж зөвшөөрнө |
| Бүлэг 9 / 10 | 8, 9, 10, 11 | 10 дахь хүнээс 15% хасна |

## 3. JUnit төлөвлөгөө

Эхний 8 тестийг хадгална. Доорх мөр бүр параметртэй тестийн нэг дуудлага.

| Тест | Нас | weekend | groupSize | Хүлээх утга |
|---|---:|---|---:|---:|
| invalidAge | -2 | — | — | IAE |
| invalidAge | -1 | — | — | IAE |
| invalidAge | 121 | — | — | IAE |
| invalidAge | 122 | — | — | IAE |
| basePriceAtBoundaries | 0 | — | — | 0 |
| basePriceAtBoundaries | 1 | — | — | 0 |
| basePriceAtBoundaries | 4 | — | — | 0 |
| basePriceAtBoundaries | 5 | — | — | 0 |
| basePriceAtBoundaries | 6 | — | — | 5000 |
| basePriceAtBoundaries | 7 | — | — | 5000 |
| basePriceAtBoundaries | 16 | — | — | 5000 |
| basePriceAtBoundaries | 17 | — | — | 5000 |
| basePriceAtBoundaries | 18 | — | — | 10000 |
| basePriceAtBoundaries | 19 | — | — | 10000 |
| basePriceAtBoundaries | 63 | — | — | 10000 |
| basePriceAtBoundaries | 64 | — | — | 10000 |
| basePriceAtBoundaries | 65 | — | — | 4000 |
| basePriceAtBoundaries | 66 | — | — | 4000 |
| basePriceAtBoundaries | 119 | — | — | 4000 |
| basePriceAtBoundaries | 120 | — | — | 4000 |
| invalidGroup | 30 | false | -1 | IAE |
| invalidGroup | 30 | false | 0 | IAE |
| finalPriceByGroup | 30 | false | 1 | 10000 |
| finalPriceByGroup | 30 | false | 2 | 10000 |
| finalPriceByGroup | 30 | false | 8 | 10000 |
| finalPriceByGroup | 30 | false | 9 | 10000 |
| finalPriceByGroup | 30 | false | 10 | 8500 |
| finalPriceByGroup | 30 | false | 11 | 8500 |
| finalPriceByGroup | 30 | true | 1 | 12000 |
| finalPriceByGroup | 30 | true | 9 | 12000 |
| finalPriceByGroup | 30 | true | 10 | 10200 |
| finalPriceByGroup | 30 | true | 11 | 10200 |
| finalPriceByGroup | 5 | true | 10 | 0 |
| finalPriceByGroup | 6 | true | 10 | 5100 |
| finalPriceByGroup | 65 | true | 10 | 4080 |
