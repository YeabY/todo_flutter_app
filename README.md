# Todo App

A Flutter application for managing tasks with persistent data storage.

## Features

- **Add Tasks**: Create new todos with title and optional description
- **Edit Tasks**: Modify existing todos
- **Delete Tasks**: Remove todos with confirmation dialog
- **Mark as Complete**: Toggle task completion status
- **Persistent Storage**: Data is saved locally using SharedPreferences
- **Modern UI**: Material Design 3 with beautiful animations
- **Empty State**: Friendly message when no todos exist

## Screenshots

The app features:
- Clean, modern interface with Material Design 3
- Card-based todo items with checkboxes
- Edit and delete buttons for each todo
- Floating action button to add new todos
- Timestamps for creation and completion
- Responsive design that works on all screen sizes

## Getting Started

### Prerequisites

- Flutter SDK (3.7.2 or higher)
- Dart SDK
- Android Studio / VS Code with Flutter extensions

### Installation

1. Clone the repository
2. Navigate to the project directory
3. Install dependencies:
   ```bash
   flutter pub get
   ```
4. Run the app:
   ```bash
   flutter run
   ```

## Dependencies

- `flutter`: The Flutter framework
- `shared_preferences`: For persistent data storage
- `uuid`: For generating unique IDs for todos
- `cupertino_icons`: For iOS-style icons

## Project Structure

```
lib/
├── main.dart          # Main application entry point
```

The app is organized into several key classes:

- **TodoApp**: The main app widget with theme configuration
- **Todo**: Data model for todo items with JSON serialization
- **TodoListScreen**: Main screen displaying the list of todos
- **TodoDialog**: Dialog for adding/editing todos

## Data Model

Each todo item contains:
- `id`: Unique identifier
- `title`: Task title (required)
- `description`: Task description (optional)
- `isCompleted`: Completion status
- `createdAt`: Creation timestamp
- `completedAt`: Completion timestamp (null if not completed)

## Storage

The app uses SharedPreferences to store todo data locally. Data is serialized as JSON and persists between app sessions.

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is open source and available under the [MIT License](LICENSE).
