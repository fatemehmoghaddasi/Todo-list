# 📝 ToDo List

A modern Android task management application built with **Kotlin** and **Jetpack Compose**. The app allows users to create, edit, organize, and manage their daily tasks with the ability to assign due dates.

The project demonstrates modern Android development practices, including MVVM architecture, dependency injection, local data persistence, and type-safe navigation.

## ✨ Features

- **Task Management:** Create, edit, and delete tasks.
- **Due Dates:** Assign dates to tasks using a date picker.
- **Task Persistence:** Store tasks locally using Room Database.
- **Reactive UI:** Automatically update the UI when task data changes.
- **Type-Safe Navigation:** Navigate between screens using type-safe routes.
- **Modern UI:** Built with Jetpack Compose and Material 3.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Programming language |
| Jetpack Compose | Declarative UI |
| Material 3 | UI components |
| MVVM | Application architecture |
| Repository Pattern | Data management |
| Hilt | Dependency injection |
| Room Database | Local data persistence |
| Kotlin Coroutines | Asynchronous programming |
| Flow & StateFlow | Reactive data and UI state |
| Navigation Compose | Type-safe navigation |
| Lifecycle | Lifecycle-aware state collection |

## 🏗️ Architecture

The application follows **MVVM architecture** combined with the Repository Pattern to separate UI, business logic, and data operations.

Main components:

- **UI Layer:** Jetpack Compose screens for displaying and managing tasks.
- **ViewModel Layer:** Handles UI state and user interactions.
- **Repository Layer:** Provides access to task data.
- **Data Layer:** Uses Room Database for local storage.
- **Dependency Injection:** Uses Hilt to manage dependencies.

## 💾 Database

The application uses Room Database to persist task information locally.

- **TaskEntity:** Represents task data.
- **TaskDao:** Provides database operations for managing tasks.
- **SecondWarDatabase:** Defines the application database.
- **Type Converters:** Handles date conversion between `LocalDate` and database-compatible values.
- **Database Migration:** Supports database schema updates while preserving existing data.

## 🚀 Getting Started

### Prerequisites

- Android Studio
- JDK 17 or compatible version
- Android SDK
- Android device or emulator

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/fatemehmoghaddasi/Todo-list.git
   ```

2. Open the project in Android Studio.

3. Wait for Gradle synchronization to complete.

4. Run the application on an Android emulator or physical device.

## 📸 Screenshots

*Screenshots of the application will be added here.*

<!-- Add application screenshots here -->

## 🎯 Learning Objectives

This project provided practical experience with:

- Building modern Android UIs using Jetpack Compose.
- Implementing MVVM architecture.
- Managing local data with Room Database.
- Implementing database migrations.
- Working with Kotlin Coroutines and Flow.
- Using Hilt for dependency injection.
- Implementing type-safe navigation.
- Handling date selection and `LocalDate`.
- Managing reactive UI state with StateFlow.

## 👩‍💻 Developer

**Fatemeh Moghaddasi**

- GitHub: [@fatemehmoghaddasi](https://github.com/fatemehmoghaddasi)

---

**Built with Kotlin and Jetpack Compose ❤️**
