# Gaza International Airport Management System

An Object-Oriented Java application designed to manage airport operations, including flight scheduling, passenger bookings, crew assignments, and daily reporting.

## System Architecture & Classes
- **`Person` (Base Class):** Stores shared attributes for passengers and staff.
- **`Employee` (Extends `Person`):** Base class for airport personnel, extended by **`Pilot`** and **`FlightAttendant`** for role-specific data.
- **`Passenger` (Extends `Person`):** Manages passenger details, passport information, and destinations.
- **`Flight`:** Handles flight numbers, capacity, crew assignments, passenger lists, and `enum`-based flight statuses.
- **`AirportManagementSystem`:** Core controller managing bookings, status updates, daily reports, and file operations.

## Key Concepts Applied
- **Object-Oriented Programming (OOP):** Multi-level inheritance, polymorphism, encapsulation, and `enum` types.
- **Data Structures & Storage:** Dynamic collections (`ArrayList`) and persistent file handling (`File I/O` via `flight_log.txt` and `passengers.txt`).
- **Error Handling:** Custom exceptions for validation and operational reliability.
