# Anime Watchlist Application

This project is a cross-platform (Windows, Android, iOS) application for managing your personal anime watchlist. It is built with a Python FastAPI backend and a Flutter frontend.

## Features

- **Watchlist Management**: View your entire watchlist in a filterable, sortable list.
- **Search**: Search for new anime using the Jikan API.
- **Add to List**: Add anime to your list with a specific status (e.g., 'Watching', 'Completed').
- **Recommendations**: Get personalized anime recommendations based on your favorite, high-rated shows.
- **Filter & Sort**: Filter your watchlist by status and minimum score.
- **Export**: Export your entire watchlist to a MyAnimeList-compatible `export.xml` file.

## How to Run

### 1. Backend (FastAPI)

The backend server is required for the application to function.

1.  **Navigate to the backend directory:**
    ```bash
    cd backend
    ```

2.  **Activate the Python virtual environment:**
    - On Windows:
      ```bash
      .\.venv\Scripts\activate
      ```
    - On macOS/Linux:
      ```bash
      source .venv/bin/activate
      ```

3.  **Install dependencies:**
    If you are setting this up for the first time, install the required packages.
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the server:**
    ```bash
    uvicorn main:app --reload
    ```
    The server will start on `http://127.0.0.1:8000`.

### 2. Frontend (Flutter)

The Flutter application is the user interface.

1.  **Ensure you have the Flutter SDK installed.**

2.  **Navigate to the frontend directory:**
    ```bash
    cd frontend
    ```

3.  **Get dependencies:**
    ```bash
    flutter pub get
    ```

4.  **Run the application:**
    - Open a simulator or connect a device.
    - Select the target device (e.g., Windows, Android, iOS).
    - Run the app:
      ```bash
      flutter run
      ```
    - Or, to run on a specific platform:
      ```bash
      flutter run -d windows
      # flutter run -d chrome
      # flutter run
      ```

## How to Use the Application

- **Home Screen**: Your current watchlist is displayed here. Use the icons in the app bar to:
    - **Filter**: Filter by status and score.
    - **Recommendations**: View suggested anime.
    - **Refresh**: Reload the watchlist.
- **Add Anime**: Click the `+` button to go to the Search screen.
- **Search Screen**: Type a title and hit search. Tap the `+` on any result to add it to your list.
- **Side Menu**: Open the side menu (drawer) to find options like **"Export to XML"** and **"About"**.
