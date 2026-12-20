# EventHive - Database Design & SQL Queries

## About the Project

This is my EventHive database assignment. I used PostgreSQL to design a
database for an event and ticket booking platform.

The database has three main tables: `users`, `events`, and `bookings`.
These tables store user information, event details, and ticket booking
information.

## Tools Used

-   PostgreSQL
-   Beekeeper Studio
-   SQL

## Database Tables

### 1. Users

The `users` table stores information about people using the platform. A
user can have either an `attendee` or an `organizer` role.

Main columns:

-   `id` - Primary key
-   `name` - User's name
-   `email` - User's email address (unique)
-   `password` - Hashed password
-   `role` - `attendee` or `organizer`
-   `created_at` - Record creation time
-   `updated_at` - Last update time

### 2. Events

The `events` table stores the events created by organizers.

Main columns:

-   `id` - Primary key
-   `title` - Event title
-   `description` - Event description
-   `category` - Event category
-   `date` - Event date and time
-   `location` - Event location
-   `total_seats` - Total number of seats
-   `available_seats` - Number of available seats
-   `price` - Price per ticket
-   `organizer_id` - Foreign key referencing `users(id)`
-   `created_at` - Record creation time
-   `updated_at` - Last update time

### 3. Bookings

The `bookings` table stores the tickets booked by users.

Main columns:

-   `id` - Primary key
-   `event_id` - Foreign key referencing `events(id)`
-   `attendee_id` - Foreign key referencing `users(id)`
-   `tickets_booked` - Number of tickets booked
-   `total_price` - Total price at the time of booking
-   `status` - `confirmed` or `cancelled`
-   `created_at` - Record creation time
-   `updated_at` - Last update time

## Table Relationships

-   One user with the organizer role can create multiple events.
-   Each event has one organizer.
-   One user can make multiple bookings.
-   One event can have multiple bookings.
-   Users and events have a many-to-many relationship through the
    `bookings` table.

## Constraints and Business Rules

I added primary keys and foreign keys to connect the tables. I also used
constraints to keep the data valid.

Some rules included in the database:

-   Email addresses must be unique.
-   A user's role must be either `attendee` or `organizer`.
-   An event must have at least one seat.
-   Available seats cannot be less than zero or greater than total
    seats.
-   Ticket price cannot be negative.
-   A booking must contain at least one ticket.
-   Booking status can be `confirmed` or `cancelled`.
-   A new event starts with all seats available.
-   Only a user with the organizer role can create an event.
-   An organizer cannot book their own event.
-   A confirmed booking reduces the available seats.
-   Cancelling a confirmed booking returns the seats.
-   The booking keeps the ticket price that was used when the booking
    was made.
-   The `updated_at` value is updated automatically when a record
    changes.

I used PostgreSQL triggers for the automatic seat updates, booking
rules, and `updated_at` values.

## SQL Queries

I added the required queries in the `queries.sql` file.

1.  **Booking History:** Shows booking details with the user's name and
    event information. It uses `INNER JOIN` and includes cancelled
    bookings.
2.  **Events Never Booked:** Finds events that do not have any booking
    records. It uses `NOT EXISTS`.
3.  **Available Tech Events:** Finds tech events that still have
    available seats and meet the given date condition.
4.  **Event Sales and Revenue:** Shows confirmed booking count, tickets
    sold, and revenue for events with more than two confirmed bookings.
    It uses `GROUP BY`, `HAVING`, `COUNT()` and `SUM()`.

## Project Files

``` text
EventHive-Assignment3/
├── README.md
├── queries.sql
└── ERD.png
```

The ERD file should show the three tables, their columns, primary keys,
foreign keys, and relationships.

## How to Run

1.  Create a PostgreSQL database.
2.  Connect to the database using Beekeeper Studio.
3.  Run the SQL statements to create the three tables.
4.  Run the functions and triggers.
5.  Insert the sample users, events, and bookings.
6.  Run the queries from `queries.sql` to check the results.

## Sample Data

The assignment sample data includes:

-   5 users
-   7 events
-   15 bookings

Expected query result counts:

-   Query 1: 15 rows
-   Query 2: 2 rows
-   Query 3: 2 rows
-   Query 4: 3 rows
------------------------------------------------------------------------

**Project:** EventHive - Database Design & SQL Queries\
**Database:** PostgreSQL
<!-- -- GitHub link -->
https://github.com/Kamal-Hossain52625/eventhive-database

<!-- video link -->
https://drive.google.com/drive/folders/1Yt6wuwvZ2ae3qdmelMNGbkb99SYDoWdz?usp=drive_link
# eventhive-database
