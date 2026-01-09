# Flash Chat (Flutter)

Flash Chat is a real-time messaging application built with **Flutter** and **Firebase**.

This project was developed as part of a guided Flutter bootcamp and served as a hands-on exercise to understand authentication, real-time databases, and reactive UI patterns in Flutter. I implemented the full application and integrated Firebase.

## Screenshots

<p float="left">
  <img src="screenshots/welcome_screen.jpeg" width="180"  alt="Welcome screen"/>
  <img src="screenshots/login_screen.jpeg" width="180" alt = "Login Screen"/>
  <img src="screenshots/register_screen.jpeg" width="180" alt = "Register Screen"/>
  <img src="screenshots/chat_screen.jpeg" width="180" alt = "Chat Screen"/>  
</p>


## What the app does

- Allows users to register and log in using email and password
- Supports real-time messaging backed by Cloud Firestore
- Automatically updates the chat interface when new messages are sent
- Displays messages differently depending on the sender

## How it works

The frontend is written entirely in Flutter using Material components and named route navigation.

Firebase Authentication is used to manage user sessions, while messages are stored in a Firestore collection and streamed to the UI using `StreamBuilder`. This allows the chat feed to update in real time without manual refresh logic.


## Main screens

- **Welcome screen**  
  Entry point with animated text and navigation to authentication screens

- **Login & registration**  
  Email/password authentication using Firebase Auth

- **Chat screen**  
  Real-time message stream with sender-aware layout and styling
## Tech stack

- **Flutter / Dart** – application logic and UI
- **Firebase Authentication** – user registration and login
- **Cloud Firestore** – real-time message storage

Additional packages:
- Animated Text Kit (welcome animation)
- Modal Progress HUD (loading indicator)

## What I learned

Working on this project helped me gain practical experience with:
- Integrating Firebase Authentication into a Flutter app
- Using Firestore streams for real-time UI updates
- Managing asynchronous data and application state
- Structuring a multi-screen Flutter application cleanly

