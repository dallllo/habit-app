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

📸 Screenshots
<img width="1080" height="2340" alt="580379667-377b25ff-90ec-49b8-aa4c-3c76225bc16c" src="https://github.com/user-attachments/assets/3f948222-f0a2-467b-9abe-4bd69d4cbd09" />
<img width="1080" height="2340" alt="580379666-905e6701-fb8a-48ec-bb25-156fadcd9821" src="https://github.com/user-attachments/assets/48f3f822-68b4-415c-b874-255e25448bde" />
<img width="738" height="1600" alt="580379661-2f8a0a36-1824-4d73-a242-080eb4db69ee" src="https://github.com/user-attachments/assets/cd0b9520-af7d-4dc5-b4f5-578def793559" />
<img width="738" height="1600" alt="580379664-b5116421-b623-453c-942a-bebcf00189a6" src="https://github.com/user-attachments/assets/ff7d1850-54b1-4606-b619-d33b8d6dfa8c" />


🗄️ Database Design

Users Table

Stores user profile data
Linked to auth.users
Habits Tableصور شاشة

Each habit belongs to a user
Habit Logs Table

Stores completion logs
Linked to habits
🔗 Relationships

One User → Many Habits
One Habit → Many Logs
📱 Getting Started

flutter run
🔑 Environment Setup

Create a .env file and add:

SUPABASE_URL=your_url
SUPABASE_ANON_KEY=your_key

👩🏻‍💻 Developed by: dalal faleh, jalnar alharthi, hattem batayah
