# Normalization: UNF to 3NF

Source: `data/raw/hotel_bookings.csv` (119,390 rows, 32 columns). The sample rows below are real rows from the file (columns shortened).

## Entities identified

HOTEL, ROOM_TYPE, MEAL_PLAN, COUNTRY, MARKET_SEGMENT, DISTRIBUTION_CHANNEL, CUSTOMER_TYPE, DEPOSIT_TYPE, BOOKING_STATUS, BOOKING (10 related tables), plus BOOKING_AUDIT created by the system. The file has no nested objects or lists, so no many-to-many relationship appears in the data; none needs a junction table.

## UNF: the raw file

| hotel | arrival | meal | country | market_segment | channel | room (reserved/assigned) | status | status_date |
|---|---|---|---|---|---|---|---|---|
| Resort Hotel | 2015 / July / 1 | BB | PRT | Direct | Direct | C / C | Check-Out | 2015-07-01 |
| Resort Hotel | 2015 / July / 1 | BB | GBR | Direct | Direct | A / C | Check-Out | 2015-07-02 |
| Resort Hotel | 2017 / August / 29 | BB | GBR | Offline TA/TO | TA/TO | D / D | Check-Out | 2017-09-05 |

Problems: no column identifies a booking; the arrival date is split over three columns with the month as text; the same text (hotel name, meal code, country, segment) repeats on thousands of rows; missing values are stored as the text "NULL" and "NA"; 31,994 rows are exact duplicates.

## 1NF: atomic values and a key

Every column already holds one value, so there is no repeating group to remove. What is missing is a key. The file has no booking number, and 31,994 rows are exact copies, so no combination of columns can identify a row. Fix: add a surrogate key `booking_id`, and combine year, month and day into one `arrival_date`.

| booking_id | hotel | arrival_date | meal | country | market_segment | adults | adr |
|---|---|---|---|---|---|---|---|
| 1 | Resort Hotel | 2015-07-01 | BB | PRT | Direct | 2 | 0 |
| 3 | Resort Hotel | 2015-07-01 | BB | GBR | Direct | 1 | 75 |
| 40001 | Resort Hotel | 2017-08-29 | BB | GBR | Offline TA/TO | 2 | 135 |

Dependency removed: none of the three kinds; this step creates the key and makes the arrival date atomic.

## 2NF: partial dependencies

The key `booking_id` is a single column, so no column can depend on only part of it. The table is already in 2NF.

## 3NF: transitive dependencies

| Change | Dependency removed |
|---|---|
| `meal` code with its description goes to MEAL_PLAN | Transitive: booking_id -> meal -> meal description |
| `hotel` goes to HOTEL | Transitive: booking_id -> hotel -> hotel name and type of property |
| `country` goes to COUNTRY | Transitive: booking_id -> country code -> country details |
| `market_segment` goes to MARKET_SEGMENT | Repeated text; the code defines the segment |
| `distribution_channel` goes to DISTRIBUTION_CHANNEL | Repeated text; the code defines the channel |
| `customer_type` goes to CUSTOMER_TYPE | Repeated text |
| `deposit_type` goes to DEPOSIT_TYPE | Repeated text |
| `reservation_status` goes to BOOKING_STATUS | Repeated text |
| Reserved and assigned room codes become two FKs to ROOM_TYPE | One room type table serves both roles |
| `is_canceled` is dropped | Transitive: it depends on `reservation_status` (Canceled and No-Show both give 1) |
| `arrival_date_week_number` is dropped | Transitive: it depends on `arrival_date` |

Result:

| BOOKING row (id 3) | Lookup tables |
|---|---|
| hotel_id -> Resort Hotel; meal_code -> BB | MEAL_PLAN: BB = Bed and Breakfast |
| country_code -> GBR; segment_id -> Direct | COUNTRY: GBR |
| reserved_room A, assigned_room C | ROOM_TYPE: A, C |
