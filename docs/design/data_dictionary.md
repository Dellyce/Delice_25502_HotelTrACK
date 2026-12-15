# Data Dictionary (Phase II, logical design)

Data types and sizes are added in Phase IV.

## Relationships (for the crow's-foot ERD)

| Parent (one) | Child (many) | Child FK | Optional? |
|---|---|---|---|
| HOTEL | BOOKING | hotel_id | Mandatory |
| ROOM_TYPE | BOOKING | reserved_room_type | Mandatory |
| ROOM_TYPE | BOOKING | assigned_room_type | Optional (a room may not be assigned) |
| MEAL_PLAN | BOOKING | meal_code | Optional ("Undefined" becomes empty) |
| COUNTRY | BOOKING | country_code | Optional (488 missing) |
| MARKET_SEGMENT | BOOKING | segment_id | Optional |
| DISTRIBUTION_CHANNEL | BOOKING | channel_id | Optional |
| CUSTOMER_TYPE | BOOKING | customer_type_id | Mandatory |
| DEPOSIT_TYPE | BOOKING | deposit_type_id | Mandatory |
| BOOKING_STATUS | BOOKING | status_id | Mandatory |
| BOOKING | BOOKING_AUDIT | booking_id | Mandatory |

## Lookup tables

| Table | Columns | Meaning |
|---|---|---|
| HOTEL | hotel_id (PK), hotel_name (required, unique) | The two hotels |
| ROOM_TYPE | room_type_code (PK) | Room type letters A to L and P |
| MEAL_PLAN | meal_code (PK), description (required) | BB, HB, FB, SC |
| COUNTRY | country_code (PK) | Three-letter guest country code |
| MARKET_SEGMENT | segment_id (PK), segment_name (required, unique) | How the booking was sold |
| DISTRIBUTION_CHANNEL | channel_id (PK), channel_name (required, unique) | Booking route |
| CUSTOMER_TYPE | customer_type_id (PK), type_name (required, unique) | Transient, Contract, Group, Transient-Party |
| DEPOSIT_TYPE | deposit_type_id (PK), type_name (required, unique) | No Deposit, Non Refund, Refundable |
| BOOKING_STATUS | status_id (PK), status_name (required, unique) | Check-Out, Canceled, No-Show, plus Booked and Checked-In for live use |

## BOOKING

| Column | Meaning | Required / unique |
|---|---|---|
| booking_id | Surrogate key (the file has no booking number) | PK, required, unique |
| hotel_id | Hotel booked | Required, FK |
| arrival_date | Date of arrival (from year, month, day) | Required |
| lead_time | Days between booking and arrival | Required |
| stays_weekend_nights, stays_week_nights | Nights stayed | Required |
| adults, children, babies | Guests by group | Required |
| meal_code | Meal plan | Optional, FK |
| country_code | Guest country | Optional, FK |
| segment_id, channel_id | Market segment and booking channel | Optional, FK |
| customer_type_id, deposit_type_id | Customer and deposit type | Required, FK |
| reserved_room_type, assigned_room_type | Room asked for and room given | Reserved required; assigned optional |
| status_id, status_date | Final status and the date it was set | Required, FK |
| adr | Average daily rate | Required |
| is_repeated_guest | 1 if the guest has stayed before | Required |
| previous_cancellations, previous_bookings_not_canceled | Guest history counts | Required |
| booking_changes, days_in_waiting_list | Changes made; days waiting | Required |
| required_parking_spaces, special_requests | Extras | Required |
| agent_id, company_id | Agent or company that booked (numbers only; no details in the data) | Optional |

## BOOKING_AUDIT (not in the raw file)

| Column | Meaning | Required / unique |
|---|---|---|
| audit_id | Audit record number | PK |
| booking_id | Booking changed | Required, FK |
| action | INSERT, UPDATE or DELETE | Required |
| old_status, new_status | Status before and after | Optional |
| changed_by, changed_at | Database user and time | Required |

## Raw field mapping and cleaning checklist

| Raw field | Target | Conversion or reason dropped |
|---|---|---|
| hotel | HOTEL.hotel_name | None |
| is_canceled | Dropped | Derived from reservation_status |
| lead_time | BOOKING.lead_time | Text to NUMBER |
| arrival_date_year, _month, _day_of_month | BOOKING.arrival_date | Combine; month name to number; text to DATE |
| arrival_date_week_number | Dropped | Derived from arrival_date |
| stays_in_weekend_nights, stays_in_week_nights | BOOKING | Text to NUMBER |
| adults, children, babies | BOOKING | Text to NUMBER; "NA" in children (4 rows) to 0 |
| meal | BOOKING.meal_code | "Undefined" (1,169) to empty |
| country | BOOKING.country_code | "NULL" (488) to empty |
| market_segment, distribution_channel | FKs | "Undefined" to empty |
| is_repeated_guest, previous_*, booking_changes, days_in_waiting_list | BOOKING | Text to NUMBER |
| reserved_room_type, assigned_room_type | BOOKING FKs | Trim spaces |
| deposit_type, customer_type | FKs | None |
| agent, company | BOOKING.agent_id, company_id | "NULL" text to empty; text to NUMBER |
| adr | BOOKING.adr | Text to NUMBER; review 1,960 rows with 0 or less |
| required_car_parking_spaces, total_of_special_requests | BOOKING | Text to NUMBER |
| reservation_status | BOOKING_STATUS | None |
| reservation_status_date | BOOKING.status_date | Text to DATE |
| (whole row) | | Remove 31,994 exact duplicate rows |
