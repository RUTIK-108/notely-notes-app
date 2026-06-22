# Notely - Comprehensive Project Guide for Interviews

## 1. What is Notely?
Notely is a modern, responsive, offline-first notes management web application built using **React** and **Vite**. It provides users with a seamless interface to create, edit, organize, and manage personal notes. 

Key features include:
- **Local Authentication:** Sign up and log in without needing a backend server.
- **Auto-save:** Notes automatically save as you type.
- **Organization:** Add custom tags, search through notes, and filter by tags.
- **Soft Deletion:** A "Trash" bin to temporarily hold deleted notes before permanent deletion or restoration.
- **Theming:** A toggleable light/dark mode.

## 2. Why was it built & What problem does it solve?
Notely was built to provide a fast, distraction-free environment for jotting down thoughts and ideas. 
- **The Problem:** Many note-taking apps require constant internet connectivity, account setups with third parties, and store user data on remote servers (raising privacy concerns).
- **The Solution:** Notely relies entirely on the user's browser storage (`localStorage` and `sessionStorage`). It works instantly, keeps data completely private (stored locally on the device), and functions without any backend API.

## 3. Tech Stack & Architecture

### Technologies Used:
- **Frontend Framework:** React 19 (bootstrapped with Vite for extremely fast Hot Module Replacement and optimized builds).
- **Styling:** Tailwind CSS (for rapid, utility-first UI styling) alongside custom CSS.
- **Routing:** `react-router-dom` (specifically `HashRouter` to ensure compatibility with static file hosting like GitHub Pages).
- **State Management:** React Context API (to avoid prop drilling without the overhead of Redux).

### Architecture / Folder Structure:
The application is structured logically to separate concerns:
- `src/components/`: Reusable UI elements (e.g., `NoteCard`, `Navbar`, `SearchBar`, `TagInput`, Modals).
- `src/context/`: Global state providers (`AuthContext`, `NotesContext`, `ThemeContext`).
- `src/hooks/`: Custom React hooks (e.g., `useDebouncedSave` for auto-saving).
- `src/pages/`: Main route views (`Dashboard`, `Login`, `Signup`, `Trash`, `Landing`).
- `src/utils/`: Helper functions, specifically `storage.js` to abstract `localStorage` and `sessionStorage` logic.

## 4. How the System Works (Data Flow & Logic)

The core interactions in Notely happen between the UI Components, the Context Providers (Global State), and the Browser Storage.

### A. Authentication & Sessions
1. **Signup/Login:** When a user signs up, their credentials are saved as an object in an array in `localStorage` under the key `"users"`.
2. **Session Persistence:** Upon successful login, the app generates a session token (using the user's ID) and stores it in `sessionStorage` (under `"session"`). `sessionStorage` is cleared when the tab is closed, requiring the user to log in again on their next visit, which provides a basic level of security.
3. **Global State:** `AuthContext` initializes by checking `sessionStorage`. If a session exists, it retrieves the user from `localStorage` and provides the `user` object to the rest of the application.
4. **Protected Routes:** A component named `ProtectedRoute` wraps internal pages (like `Dashboard` and `Trash`). If `AuthContext` returns no user, it redirects them to the `/login` page.

### B. Notes Management (CRUD Operations)
All note-related data flow is managed by `NotesContext`.

- **Fetching Notes:** When `NotesContext` mounts, an effect runs: `if (user) { ... fetch notes }`. It grabs the specific user's notes from `localStorage` using the key `notes_${user.id}`.
- **Auto-Saving (Debouncing):** When a user types in the `NoteEditModal`, they update a local `draft` state. A custom hook named `useDebouncedSave` watches this `draft`. If the user stops typing for 500 milliseconds, the hook triggers the `updateNote` function in `NotesContext`.
- **Syncing to Storage:** `NotesContext` has a `useEffect` hook that listens for changes to the `notes` array. Whenever `notes` changes (e.g., from the debounced auto-save), it stringifies the array and overwrites the `notes_${user.id}` key in `localStorage`.
- **Deleting Notes (Soft Delete):** Clicking delete on a note triggers `trashNote(id)`. Instead of removing the object, it sets a property `isTrashed: true`. The `Dashboard` actively filters out any note where `isTrashed` is true. The `Trash` page, however, filters *for* `isTrashed: true`. From there, the user can call `restoreNote` (sets `isTrashed: false`) or `deleteForever` (actually filters the note out of the array).

### C. Search and Filtering
On the `Dashboard`, search and tag filtering happen in real-time. The active notes array is run through a standard `.filter()` method:
1. It checks if the `note.title` or `note.content` includes the search string.
2. It checks if the note contains the tags currently selected in the `FilterChips` component.

### D. Theming
`ThemeContext` checks `localStorage` for a saved theme preference. It toggles a `"dark"` class on the root `<html>` element. Tailwind CSS uses this class to apply dark-mode specific utility classes (e.g., `dark:bg-neutral-900`).

---

## 5. Potential Interview Questions & Answers

**Q1: Since there is no backend server, how are user accounts and notes saved?**
*Answer:* Everything is saved directly in the user's browser. User accounts and notes are stored using the `localStorage` API, which persists even if the browser is closed. Active login sessions use the `sessionStorage` API, which clears when the browser tab is closed. I created a `storage.js` utility file to handle the JSON parsing and stringifying required to save Javascript objects into these storage APIs.

**Q2: Explain the auto-save functionality. What is "debouncing" and why did you use it?**
*Answer:* Debouncing is a programming practice used to ensure that time-consuming tasks do not fire so often that it stalls the performance of the web page. In Notely, if I saved the note to global state and Local Storage on every single keystroke, it would be highly inefficient. Instead, I created a custom hook called `useDebouncedSave`. It sets a timer for 500ms. Every time the user types a key, the timer resets. Only when the user stops typing for a full 500ms does the timer finish and trigger the actual save function. 

**Q3: Why did you use React Context API instead of Redux for state management?**
*Answer:* Notely has relatively simple, predictable state updates (Auth, Notes, Theme). Redux introduces a lot of boilerplate and overhead which is great for massive, complex enterprise applications, but overkill for this project. The Context API is built directly into React and was more than sufficient to prevent "prop-drilling" (passing props down through many layers of components) while keeping the codebase clean and maintainable.

**Q4: How did you implement the "Trash" feature? Why not just delete the note immediately?**
*Answer:* I implemented a "soft delete" system. When a user deletes a note, the system updates the note object by setting a boolean flag: `isTrashed: true`. The main Dashboard filters out any notes with this flag, making them disappear from the main view. The Trash page specifically looks for notes with this flag. This prevents accidental data loss, giving the user a chance to restore their notes if they misclicked. Permanent deletion only happens when they manually clear it from the Trash page.

**Q5: Why did you choose `HashRouter` over the standard `BrowserRouter`?**
*Answer:* `HashRouter` uses the hash portion of the URL (e.g., `http://localhost:5173/#/dashboard`) to keep the UI in sync with the URL. This is incredibly useful for deploying client-side React apps to static hosts like GitHub Pages. With `BrowserRouter`, if a user refreshes the page on `/dashboard`, the server tries to look for a physical file or folder named `dashboard` and throws a 404 error. `HashRouter` prevents this server-side routing issue entirely.

**Q6: What happens if a user opens the Edit Modal, deletes the entire title, and closes it?**
*Answer:* Notes without titles are essentially empty artifacts. In `NoteEditModal`, I have a cleanup check in the `handleClose` function. If the user closes the modal and the note's draft title is entirely empty, it calls `deleteEmptyNote()`, which permanently removes the note from the state array so the dashboard isn't cluttered with blank notes.
