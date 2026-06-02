🧠 Personal Habit Tracker App

A modern Flutter-based habit tracking application designed to help users build consistency, track progress, and develop positive routines through a clean UI and structured data tracking.

🚀 Overview

The Personal Habit Tracker App enables users to create, manage, and monitor their daily habits efficiently. It focuses on simplicity, performance, and scalability while leveraging modern Flutter architecture and backend integration.

The app is designed to:

Track daily habit completion
Store logs and progress over time
Provide insights into user consistency
Support authentication and user-based data
✨ Features

🔐 Authentication

Secure user authentication (Email / OAuth)
Session persistence
User-specific data isolation
📋 Habit Management

Create, update, and delete habits
Assign habits to specific users
Flexible habit structure (daily tracking)
✅ Habit Logs

Mark habits as completed
Store completion logs with timestamps
Track completion history
📊 Progress Tracking

Count completed logs per habit
Aggregate statistics (e.g., total completed habits)
Prepare data for charts and analytics
🔄 Real-time Data Handling

Sync habit logs with backend
Reactive UI updates
🏗️ Architecture

The project follows a clean and scalable architecture:

lib/
├── core/            # shared utilities, constants
├── data/            # models, data sources
├── domain/          # business logic (entities/use cases)
├── presentation/    # UI + controllers (GetX / Bloc)
├── services/        # API / Supabase integration
└── main.dart
🛠️ Tech Stack

Flutter – Cross-platform UI framework
Dart – Programming language
Supabase – Backend (Auth + Database + Realtime)
PostgreSQL – Relational database
GetX / Bloc – State management
📱 App Screens

WhatsApp Image 2026-04-19 at 3 14 24 AM WhatsApp Image 2026-04-19 at 3 14 25 AM WhatsApp Image 2026-04-19 at 3 14 25 AM (1) WhatsApp Image 2026-04-19 at 3 14 25 AM (2)

🗄️ Database Design

Users Table

Stores user profile data
Linked to auth.users
Habits Table

Each habit belongs to a user
Habit Logs Table

Stores completion logs
Linked to habits
🔗 Relationships

One User → Many Habits
One Habit → Many Logs
📱 Getting Started

Prerequisites

Flutter SDK
Supabase project
Android Studio / VS Code
Installation

git clone https://github.com/flutter-gg-2026/personal-habit-tracker-app-the-incredibles.git
cd personal-habit-tracker-app-the-incredibles
flutter pub get
Run the App

flutter run
🔑 Environment Setup

Create a .env file and add:

SUPABASE_URL=your_url
SUPABASE_ANON_KEY=your_key
