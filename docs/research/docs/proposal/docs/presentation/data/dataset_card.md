# Dataset Card: Hotel Booking Demand

| Item | Value |
|---|---|
| Source | Kaggle: https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand |
| Original authors | Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief, 22*, 41-49. |
| Licence | CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); confirm on the Kaggle page |
| Format | CSV, one header row, comma-separated |
| Size | 119,390 records, 32 columns (about 16.9 MB) |
| Date collected | [write the date you downloaded it] |
| Raw file | `data/raw/hotel_bookings.csv` (never edited) |
| One record | One hotel booking: who booked (as codes), when, for how long, how it was booked, and how it ended |
| Period | Arrivals from July 2015 to August 2017 |
| Hotels | Two: Resort Hotel and City Hotel (Portugal) |
| Personal data | None. The authors removed names, contacts and other identifying details; guests appear only as codes (country, customer type) |

## Quality check (counts, nothing fixed yet)

| Check | Count |
|---|---|
| Total records | 119,390 |
| Fully duplicated rows | 31,994 |
| `agent` stored as the text "NULL" | 16,340 |
| `company` stored as the text "NULL" | 112,593 |
| `country` stored as the text "NULL" | 488 |
| `children` stored as the text "NA" | 4 |
| `meal` equal to "Undefined" | 1,169 |
| `market_segment` equal to "Undefined" | 2 |
| `distribution_channel` equal to "Undefined" | 5 |
| Bookings with 0 adults, 0 children and 0 babies | 180 |
| Bookings with 0 nights (0 weekend and 0 week nights) | 715 |
| Rows with `adr` (daily rate) of 0 or less | 1,960 (1 is negative) |
| Arrival date split over 3 text/number columns (year, month name, day) | all 119,390 |
| `is_canceled` repeats information held in `reservation_status` | 119,390 |
| Different reserved and assigned room type | 14,917 (not an error; a business fact) |
| Statuses | Check-Out 75,166; Canceled 43,017; No-Show 1,207 |

These counts become the cleaning checklist in Phase IV.
