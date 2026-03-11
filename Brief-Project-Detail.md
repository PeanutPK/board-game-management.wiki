# Egg Den - Board Game Management System

---

# 1. Project Description

The **Board Game Management System** is a web-based application designed to help board game stores manage their board game inventory while allowing customers to browse, book, and review board games.

The system enables customers to check board game availability, reserve time to play board games in the store, and simulate purchasing board games. At the same time, store managers and staff can manage inventory, monitor bookings, and maintain the board game catalog.

This platform aims to improve efficiency in board game stores by providing a centralized system for inventory management and customer interaction.

---

# 2. Background / Problem

Board game cafés and stores often face challenges when managing their board game inventory and customer usage. Customers frequently visit stores hoping to play specific board games, but those games may already be in use or unavailable.

This leads to several issues:

* Customers cannot easily check whether a board game is available.
* Store staff must manually track which board games are being used.
* Customers cannot reserve playtime in advance.
* Inventory management becomes difficult as the number of games grows.

The **Board Game Management System** addresses these problems by providing a digital platform where customers can browse available board games, reserve play sessions, and leave reviews.

---

# 3. Objectives

The objective of this project is to develop a **web-based system that manages board game inventory and customer bookings**.

The system aims to:

* Allow customers to view available board games and check stock availability.
* Allow customers to book time slots to play board games in the store.
* Simulate purchasing board games (simulate buying).
* Allow users to review board games with ratings and comments.
* Provide administrative tools to manage board game inventory.
* Allow store staff to manage and monitor customer bookings.

---

# 4. Scope

## Included Features

The system will include the following core functionalities.

### User Authentication

* User registration
* User login and logout
* Role-based access control

### Board Game Browsing

* View list of available board games
* View board game details
* Check board game stock availability

### Booking System

* Customers can book time slots to play board games in the store
* Customers can select a specific date and time
* Staff can manage and monitor bookings

### Simulate Purchase System

* Customers can simulate purchasing board games
* Stock quantity will be updated accordingly

### Review System

* Customers can rate board games (1–5 stars)
* Customers can leave written comments on board games

### Admin Management

Administrators can:

* Add new board games
* Update board game information
* Remove board games
* Manage stock quantities

### Staff Management

Store staff can:

* View customer bookings
* Confirm or manage booking sessions
* Monitor board game usage in the store

---

## Excluded Features

The following features are **not included** in this project:

* Real online payment system
* Online shipping or delivery system
* Community chat or forum system
* Multiplayer room creation
* Mobile application

---

# 5. Target Users and Roles

The system supports three user roles.

---

## 1. Admin (Store Manager)

### Responsibilities

* Manage board game inventory
* Maintain board game information
* Oversee system operations

### Permissions

* Add board games
* Update board game information
* Remove board games
* Update stock quantities

---

## 2. Staff (Store Employee)

### Responsibilities

* Assist in daily store operations
* Manage customer bookings
* Monitor board game usage

### Permissions

* View booking schedules
* Confirm or manage booking sessions
* Monitor board game availability

Staff members cannot modify board game data or inventory information.

---

## 3. Customer

Customers are the main users of the system.

### Responsibilities

* Browse board games
* Book play sessions
* Leave reviews

### Permissions

* View board game stock
* Book time slots to play in the store
* Simulate purchasing board games
* Submit ratings and comments for board games

---

# 6. Core Features

The key functionalities of the system include:

* Board game inventory management
* Board game browsing and searching
* Time booking system for in-store gameplay
* Simulate purchasing system
* Board game review system
* Staff booking management

---

# 7. System Workflow

The general workflow of the system is as follows:

1. A user logs into the system.
2. The system determines the user's role.

### Admin Workflow

* Access the admin dashboard
* Manage board game inventory
* Add, update, or remove board games.

### Staff Workflow

* View booking schedules
* Monitor and manage booking sessions.

### Customer Workflow

* Browse available board games
* Check board game availability
* Book a time slot to play in the store
* Simulate purchasing a board game
* Leave reviews and ratings.

4. The system updates booking and stock information accordingly.
5. The user logs out of the system.

---

# 8. System Architecture

## Frontend

* Vue.js
* TailwindCSS

## Backend

* FastAPI

## Database

* SQLite3

---

# 9. Future Improvements

Potential future improvements for the system include:

* Integration with an online payment system
* Board game recommendation system
* Community discussion features
* Reservation queue system
* Mobile application support

---

# 10. Summary

The **Board Game Management System** provides a centralized platform for managing board game inventory and improving customer interaction in board game stores.

By combining inventory management, booking functionality, and a review system, the system enhances both the operational efficiency of store staff and the experience of customers.
