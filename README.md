# Cross-Platform To-Do List App

A simple and elegant cross-platform to-do list application built with Flutter.

## Framework Used
**Flutter** - Google's UI toolkit for building natively compiled applications for mobile, web, and desktop from a single codebase.

## Native vs Cross-Platform Development

### Native Development
- **Pros:**
  - Best performance and access to all platform-specific features
  - Full control over platform UI/UX patterns
  - Direct access to native APIs
- **Cons:**
  - Requires separate codebases for iOS (Swift/Objective-C) and Android (Kotlin/Java)
  - Higher development and maintenance costs
  - Longer development time
  - Need multiple teams with different skill sets

### Cross-Platform Development (Flutter)
- **Pros:**
  - Single codebase for all platforms (iOS, Android, Web, Desktop)
  - Faster development and time-to-market
  - Lower development and maintenance costs
  - Hot reload for rapid iteration
  - Consistent UI across platforms
  - Single team with one skill set needed
- **Cons:**
  - Slightly larger app size
  - May not have immediate access to newest platform-specific features
  - Requires platform-specific code for some advanced native features

**Why Flutter for this project:** Flutter provides excellent performance with its compiled-to-native approach, has a rich widget library, and allows us to deploy to multiple platforms from a single codebase - perfect for a to-do list app.

## App Features

### Core Functionality
1. **Add Tasks** - Text input field with an "Add" button to create new tasks
2. **Task List Display** - Scrollable list showing all tasks with numbered indicators
3. **Delete Tasks** - Each task has a delete button (trash icon) for easy removal
4. **Empty State** - Friendly empty state message when no tasks exist
5. **Single Screen UI** - Clean, intuitive interface on a single screen
