# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Test Commands

```bash
# Build the project
./gradlew build

# Run unit tests (JVM, no device needed)
./gradlew test

# Run lint checks
./gradlew lint

# Run a single unit test class
./gradlew test --tests "com.example.shivansh.to_dolist.ExampleUnitTest"

# Run instrumented tests (requires connected Android device/emulator)
./gradlew connectedAndroidTest

# Clean build artifacts
./gradlew clean

# Download all dependencies (useful before going offline)
./gradlew androidDependencies
```

CI runs `./gradlew lint test` on every push (CircleCI, Android API 25).

## Architecture

This is a single-module Android app (API 15–27) using the Support Library (not AndroidX). The package name is `com.example.shivansh.to_dolist`.

**Three Java classes, two screens:**

- `MainActivity` — launcher activity. Renders a hardcoded `String[]` of task names in a `RecyclerView` via `ToDoTaskAdapter`. A FloatingActionButton navigates to `NewToDoActivity`.
- `NewToDoActivity` — "create task" form with fields for task name, description, deadline date (via `DatePickerDialog`), notification toggle, and priority (1–5). **The form fields are not wired to any data layer** — no persistence, no in-memory model update, no navigation back with results.
- `ToDoTaskAdapter` — standard `RecyclerView.Adapter` backed by `String[]`. Each row inflates `item_todo.xml` which only shows a `TextView` for the task name.

**There is no data persistence layer.** The task list in `MainActivity` is a hardcoded array; tasks entered in `NewToDoActivity` are never saved. Adding persistence (SQLite/Room, SharedPreferences, etc.) is the primary missing feature.

## Key Conventions

- Uses Android Support Library (`com.android.support:*:27.0.0`), **not** AndroidX. Do not migrate to AndroidX without updating all imports and the manifest.
- Layout IDs referenced in Java: `R.id.todoList` (RecyclerView in `MainActivity`), `R.id.fab` (FAB), `R.id.date` (deadline `EditText` in `NewToDoActivity`), `R.id.txt` (task name `TextView` in `item_todo.xml`).
- The `NewToDoActivity` layout (`activity_newtodoactivity.xml`) has unbound `EditText` views for task name, description, and priority — they have no `android:id`, so they cannot be referenced from Java without adding IDs first.

## PR Guidelines

PRs must reference an issue number (`Fixes #<issue>`), include one commit per PR, and describe how to test the change. See `.github/PULL_REQUEST_TEMPLATE.md` for the required checklist.
