| **Method** | **Path**                             | **Summary**                           | **Tags**        | **Description**                                               |
|------------|--------------------------------------|---------------------------------------|----------------|---------------------------------------------------------------|
| POST       | /auth/login                          | Admin and User Login                  | Auth           | Allows both admin and users to log in.                         |
| POST       | /auth/signup                         | User Signup                           | Auth           | Allows users to sign up with email, password, phone, and gender.|
| POST       | /auth/logout                         | User Logout                           | Auth           | Logs out the user.                                              |
| GET        | /users                               | Get All Users                         | User           | Retrieves a list of all users. Requires admin privileges.       |
| GET        | /users/{user_ID}                     | Get A Specific User                   | User           | Retrieves a specific user by ID.                                |
| GET        | /games                               | Get All Games                         | Game           | Retrieves a list of all games, or a specific game by query.     |
| POST       | /games                               | Create a Game (Admin Only)            | Game           | Allows admin to create a new game.                              |
| PUT        | /games/{id}                          | Update Game (Admin Only)              | Game           | Allows admin to update a game by ID.                            |
| DELETE     | /games/{id}                          | Delete a Game (Admin Only)            | Game           | Allows admin to delete a game by ID.                            |
| GET        | /slots/games/{gameID}                | Get Today's Slots for Game            | Slot           | Retrieves today's slots for a specific game.                    |
| GET        | /slots/{id}                          | Get Slot by ID                        | Slot           | Retrieves slot details by slot ID.                              |
| POST       | /bookings                            | Make a Booking                        | Booking        | Allows a user to book a slot.                                   |
| GET        | /bookings                            | Get User's Bookings                   | Booking        | Retrieves user's bookings based on booking type.                |
| GET        | /leaderboards/games/{game_ID}        | Get Game Leaderboard                  | Leaderboard    | Retrieves leaderboard details for a specific game.              |
| POST       | /leaderboards/record-result          | Record a game result for the user     | Leaderboard    | Records a game result (win/loss) for a user.                    |
| POST       | /invitation                          | Create an Invitation                  | Invitation     | Creates an invitation to a game for another user.               |
| PATCH      | /invitations/{id}                    | Update Invitation Status              | Invitation     | Updates the status of an invitation (accept/reject).            |
| GET        | /invitations                         | Get User pending Invitations          | Invitation     | Retrieves pending invitations for a user.                       |
| GET        | /notifications                       | Get User Notifications                | Notification   | Retrieves user notifications.                                   |
