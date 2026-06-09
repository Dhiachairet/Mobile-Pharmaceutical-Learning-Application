# Mobile Pharmaceutical Learning Application

A Flutter-based mobile quiz app designed for medical professionals to refresh and reinforce their knowledge.

## Features
- Browse and play quizzes across 10+ medical/pharmaceutical categories
- Instant feedback after each answer
- Detailed explanations for every question to reinforce learning
- Clean, responsive UI optimized for mobile

## Tech Stack
- **Frontend:** Flutter, Dart
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **API Testing:** Postman

## Getting Started

### Prerequisites
- Flutter SDK 3.0+
- Node.js 18+
- MongoDB

### Setup — Backend
1. Navigate to the backend folder
```bash
   cd backend
```
2. Install dependencies
```bash
   npm install
```
3. Create a `.env` file:
```
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
```
4. Start the server
```bash
   npm run dev
```

### Setup — Flutter App
1. Install dependencies
```bash
   flutter pub get
```
2. Update the API base URL in the config file to point to your backend
3. Run the app
```bash
   flutter run
```
