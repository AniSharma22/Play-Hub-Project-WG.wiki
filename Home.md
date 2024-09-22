# PLAY-HUB

## Introduction
Welcome to the **Play-Hub**, designed to manage and enhance the gaming experience in our office game room. The application allows users to book 20-minute slots for various games like **table tennis** and **air hockey**. Users can invite friends to join their slots, update game results, and contribute to a **leaderboard** for each game. This wiki serves as a guide for understanding the project, its features, and how to use it effectively.

---

## Features

### 1. Slot Booking
- **Time Slots**: The game room operates from **9 AM to 6 PM** with **20-minute intervals**.
- **Games**: Currently, the application supports **table tennis** and **air hockey**.
- **Booking Slots**: Users can book a slot for the day, view available slots, and manage their bookings.
- **Inviting Friends**: Once a slot is booked, users can send invites to other players.

### 2. Game Results and Leaderboards
- **Update Results**: After completing a game, users can update the match results.
- **Leaderboard**: The application generates a leaderboard for each game, tracking wins, losses, and performance stats for all players.
  
### 3. Slot Management
- **Automatic Slot Creation**: Every day, the application creates time slots for both games (if not already created). Users can only book slots for the current day.
- **Slot Viewing**: Users can view all slots for a specific day and see which ones have been booked and by whom.

### 4. User Management
- **Login/Signup**: Users must log in or sign up to use the game room system.
- **Admin Role**: Admins have special privileges, such as managing user accounts, viewing user reports and managing games.

---

## Architecture

### Technology Stack
- **Backend**: Written in **Go**, with clean architecture principles.
- **Database**: Uses **Postgres DB** to store user profiles, game results, and slot details.

### Code Structure
- **cmd/**: Entry points for commands or applications.
- **internal/**: Private application code, including services and repositories.
- **pkg/**: Utility packages such as logging, error handling, and validation.
- **configs/**: Configuration files for setting up the application.
- **migrations/**: Database migration scripts.
- **tests/**: Unit and integration tests.


## Future Enhancements

- **Additional Games**: More games will be added to the system.
- **Tournaments**: Feature to create tournaments and participate in them will be added.
- **Push Notifications**: Players will be notified when they are invited to a game or when their slot is coming up.
- **Mobile App**: A mobile-friendly version of the application will be developed for easier access.


---

This wiki provides a comprehensive guide to the **Game Room Application**. For more details on the code and technical documentation, check out the **GitHub repository**.
