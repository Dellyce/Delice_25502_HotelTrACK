HotelTrack: Booking, Occupancy and Cancellation Monitoring System
Student: UMUTESI Delice | Student ID:25502 Course: INSY 8311 – Database Development with PL/SQL | Instructor: Eric Maniraguha
Problem Statement
Booking cancellations affect demand-management decisions in hospitality and limit the accuracy of forecasts. Rwanda's hotel capacity grew from 17,078 rooms in 2020 to 21,232 in 2024, so more properties must manage more reservations. Lodges that track bookings on paper or in spreadsheets risk overbooking, unrecorded cancellations and lost revenue, and they keep no audit trail of who changed a booking.
Objectives
Main objective: Design and build an Oracle PL/SQL database that records and monitors hotel reservations, occupancy and cancellations.
Specific objectives:
Normalise real hotel booking data into 3NF relational tables.
Enforce booking rules in the database with triggers and constraints (capacity, valid dates, audit trail).
Provide procedures, functions and a package for recording bookings, cancelling them and calculating fees.
Provide window-function analytics on cancellations and revenue.
Connect a web app and dashboard to the Oracle database.
Data Source
Hotel Booking Demand dataset (Kaggle): https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand About 119,000 booking records from a city hotel and a resort hotel in Portugal, 32 attributes. Used as a realistic stand-in for the records a Rwandan lodge would keep. Licence: https://creativecommons.org/licenses/by/4.0/.
Innovation
Option: User interface. A Python Flask web app connected to Oracle lets a receptionist record and cancel bookings by calling PL/SQL procedures, with an occupancy and cancellation dashboard. Business rules stay in PL/SQL.
Planned Tables
HOTEL, ROOM_TYPE, COUNTRY, MARKET_SEGMENT, DISTRIBUTION_CHANNEL, MEAL_PLAN, CUSTOMER_TYPE, BOOKING, BOOKING_AUDIT
Planned PL/SQL Features
Procedures: record_booking, cancel_booking, update_booking_status
Functions: calc_stay_nights, calc_cancellation_fee, is_room_available
Explicit cursor with BULK COLLECT for daily arrivals; one package with a private helper
Window functions: RANK, LAG, running totals
Triggers: block overbooked or invalid-date bookings; audit every change
Exception handling and SAVEPOINT/ROLLBACK in every subprogram
References
Antonio, N., de Almeida, A., & Nunes, L. (2017). Predicting hotel booking cancellations to decrease uncertainty and increase revenue. Tourism & Management Studies, 13(2), 25–39. https://doi.org/10.18089/tms.2017.13203
Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. Data in Brief, 22, 41–49.
Mostipak, J. (n.d.). Hotel booking demand [Data set]. Kaggle. https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand
New Times. (2025, January 6). Rwanda records over 21,000 hotel rooms. https://www.newtimes.co.rw/article/23052/news/tourism/rwanda-records-over-21000-hotel-rooms
Full list with findings and gaps: docs/research/research_log.md
