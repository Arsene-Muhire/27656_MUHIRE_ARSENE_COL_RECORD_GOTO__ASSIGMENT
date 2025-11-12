
# Flight Booking and Management System – PL/SQL Assignment

**Student Names:** Murihira Muhire Arsene
**Student ID:**    27656

---

## 1️⃣ Assignment Overview

## Problem Statement


This project demonstrates the use of **PL/SQL advanced features** in a simple **Flight Booking and Management System**. The key concepts covered are:

- **Records:** Store flight information in a structured variable.  
- **Collections:** Store multiple flight records in memory.  
- **BULK COLLECT:** Load multiple rows from the `flights` table into a collection efficiently.  
- **GOTO:** Handle invalid flight data (e.g., negative seat count) and jump to a cleanup/error section.  
- **DBMS_OUTPUT:** Display results, warnings, and summaries.

---

## 2️⃣ Database Schema

```sql
CREATE TABLE flights (
  flight_id       NUMBER PRIMARY KEY,
  flight_name     VARCHAR2(50),
  destination     VARCHAR2(50),
  available_seats NUMBER
);
```
![alt text](<FLIGHTS TABLE CREATION.jpg>)

```sql
CREATE TABLE bookings (
  booking_id      NUMBER PRIMARY KEY,
  passenger_name  VARCHAR2(50),
  flight_id       NUMBER REFERENCES flights(flight_id),
  seats_booked    NUMBER
);
```
![alt text](<Booking table creation.jpg>)


---

## 3️⃣ Sample Data

```sql
INSERT INTO flights VALUES (1, 'RwandaAir-101', 'Nairobi', 50);
INSERT INTO flights VALUES (2, 'RwandaAir-202', 'Kigali', 40);
INSERT INTO flights VALUES (3, 'RwandaAir-303', 'Lagos', -5);


INSERT INTO bookings VALUES (1, 'Alice', 1, 2);
INSERT INTO bookings VALUES (2, 'Ben', 2, 1);

```
![alt text](<INSERTION OF DATAS.jpg>)


---

## 4️⃣ PL/SQL Script Demonstrating All Concepts

```sql
SET SERVEROUTPUT ON;

DECLARE
  TYPE flight_rec IS RECORD (
    flight_id       flights.flight_id%TYPE,
    flight_name     flights.flight_name%TYPE,
    destination     flights.destination%TYPE,
    available_seats flights.available_seats%TYPE
  );

  TYPE flight_table IS TABLE OF flight_rec;
  flight_list flight_table;

BEGIN
  SELECT flight_id, flight_name, destination, available_seats
  BULK COLLECT INTO flight_list
  FROM flights;

  DBMS_OUTPUT.PUT_LINE('--- Flight List ---');

  FOR i IN 1 .. flight_list.COUNT LOOP
    IF flight_list(i).available_seats < 0 THEN
      GOTO error_label;
    END IF;

    DBMS_OUTPUT.PUT_LINE('Flight: ' || flight_list(i).flight_name || 
                         ' | Destination: ' || flight_list(i).destination ||
                         ' | Seats: ' || flight_list(i).available_seats);
  END LOOP;

  DBMS_OUTPUT.PUT_LINE('--- All flights processed successfully ---');
  RETURN;

  <<error_label>>
  DBMS_OUTPUT.PUT_LINE('⚠ Error: Flight ' || flight_list(i).flight_name || ' has invalid seat count!');
  DBMS_OUTPUT.PUT_LINE('Process stopped due to invalid data.');
END;
/
```

## 4️⃣ PL/SQL Script Demonstrating All Concepts

```sql
SET SERVEROUTPUT ON;

DECLARE
  TYPE flight_rec IS RECORD (
    flight_id       flights.flight_id%TYPE,
    flight_name     flights.flight_name%TYPE,
    destination     flights.destination%TYPE,
    available_seats flights.available_seats%TYPE
  );

  TYPE flight_table IS TABLE OF flight_rec;
  flight_list flight_table;

BEGIN
  SELECT flight_id, flight_name, destination, available_seats
  BULK COLLECT INTO flight_list
  FROM flights;

  DBMS_OUTPUT.PUT_LINE('--- Flight List ---');

  FOR i IN 1 .. flight_list.COUNT LOOP
    IF flight_list(i).available_seats < 0 THEN
      GOTO error_label;
    END IF;

    DBMS_OUTPUT.PUT_LINE('Flight: ' || flight_list(i).flight_name || 
                         ' | Destination: ' || flight_list(i).destination ||
                         ' | Seats: ' || flight_list(i).available_seats);
  END LOOP;

  DBMS_OUTPUT.PUT_LINE('--- All flights processed successfully ---');
  RETURN;

  <<error_label>>
  DBMS_OUTPUT.PUT_LINE('⚠ Error: Flight ' || flight_list(i).flight_name || ' has invalid seat count!');
  DBMS_OUTPUT.PUT_LINE('Process stopped due to invalid data.');
END;
/
```


![alt text](<DBMS_OUTPUT – Display results.jpg>)

---

## 5️⃣ Concepts Demonstrated

### 1️⃣ Record – To hold flight info
A **record** groups related fields into one variable, like a row in memory.  
**Usage:** Store all flight details in one variable.

```sql
DECLARE
  TYPE flight_rec IS RECORD (
    flight_id       flights.flight_id%TYPE,
    flight_name     flights.flight_name%TYPE,
    destination     flights.destination%TYPE,
    available_seats flights.available_seats%TYPE
  );
  
  v_flight flight_rec;
BEGIN
  v_flight.flight_id := 1;
  v_flight.flight_name := 'RwandaAir-101';
  v_flight.destination := 'Nairobi';
  v_flight.available_seats := 50;
END;
/
```
![alt text](RECORD.jpg)




### 2️⃣ Collection – To store many records
A **collection** is like an array that can store multiple records for processing.  
**Usage:** Store all flights from the table in memory.

```sql
TYPE flight_table IS TABLE OF flight_rec;
flight_list flight_table := flight_table();

flight_list.EXTEND;
flight_list(1) := v_flight; -- Add a flight record to the collection
```
![alt text](COLLECTION.jpg)


### 3️⃣ BULK COLLECT – Load multiple rows
`BULK COLLECT` fetches all rows from a table into a collection at once, improving performance.  

```sql
SELECT flight_id, flight_name, destination, available_seats
BULK COLLECT INTO flight_list
FROM flights;
```

![alt text](<BULK COLLECT.jpg>)



### 4️⃣ GOTO – Handle invalid data
`GOTO` jumps to a labeled section in the PL/SQL block for error handling.  

```sql
FOR i IN 1 .. flight_list.COUNT LOOP
  IF flight_list(i).available_seats < 0 THEN
    GOTO error_label;
  END IF;
END LOOP;

<<error_label>>
DBMS_OUTPUT.PUT_LINE('⚠ Error: Flight has invalid seats!');
```

![alt text](GOTO.jpg)

### 5️⃣ DBMS_OUTPUT – Display results
`DBMS_OUTPUT.PUT_LINE` prints messages, flight information, or errors to the console.  

```plsql
DBMS_OUTPUT.PUT_LINE('Flight: ' || flight_list(i).flight_name || 
                     ' | Destination: ' || flight_list(i).destination ||
                     ' | Seats: ' || flight_list(i).available_seats);
```


![alt text](<DBMS_OUTPUT – Display results.jpg>)
---

---

## 5️⃣ Key Features Demonstrated

| Concept       | Used For                   | Example |
|---------------|---------------------------|---------|
| Record        | To hold flight info       | `TYPE flight_rec IS RECORD(...)` |
| Collection    | To store many records     | `TYPE flight_table IS TABLE OF flight_rec` |
| BULK COLLECT  | Load multiple rows        | `SELECT ... BULK COLLECT INTO flight_list` |
| GOTO          | Handle invalid data       | `GOTO error_label` when seats < 0 |
| DBMS_OUTPUT   | Display results           | `DBMS_OUTPUT.PUT_LINE` prints flight info |

---

## 6️⃣ SQL Queries for Testing

```sql
SELECT * FROM flights;
SELECT * FROM bookings;
SELECT flight_id, COUNT(*) AS booked_seats
FROM bookings
GROUP BY flight_id;
```

---

---

## 8️⃣ Notes

- Always enable `SET SERVEROUTPUT ON` to see DBMS output.  
- The invalid seat count (-5) in `RwandaAir-303` demonstrates GOTO error handling.  
- The code can be extended to add **booking processing, total seats, and passenger summaries**.
