# Todo List

A browser-based task management application built with JavaScript. Users can organize tasks into separate lists, manage individual todos, and retain their data between visits using browser storage.

**[Live Demo](https://ajokea.github.io/todo-list/)**

## Features

- **Multiple lists:** Create, rename, and delete lists.
- **Todo management:** Create, edit, and delete individual todos.
- **Task details:** Add a title, description, due date, and priority level.
- **Completion tracking:** Mark todos as complete or incomplete.
- **Due-date organization:** Organize todos by due date.
- **Persistent storage:** Save lists and todos in `localStorage` so data remains available after refreshing the page.
- **Default list:** Start with a General list when the application is first opened.

## Technologies

- JavaScript
- HTML
- CSS
- Webpack
- date-fns
- Browser Web Storage API (`localStorage`)

## Implementation

The application uses factory functions to create todo items and lists. Application logic is separated into modules, while the main entry point handles rendering, user interactions, and persistence.

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ajokea/todo-list.git
   ```

2. Navigate to the project directory:

   ```bash
   cd todo-list
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

### Production Build

```bash
npm run build
```

## Project Structure

```text
src/
├── index.js       # Application logic and DOM interactions
├── todoitem.js    # Todo item factory function
├── todolist.js    # Todo list factory function
├── style.css      # Application styling
└── template.html  # HTML template
```

## What I Practiced

- Organizing application logic with JavaScript modules and factory functions
- Managing application state and related objects
- Dynamically creating and updating DOM elements
- Handling user interactions and form submissions
- Serializing and restoring application data with JSON and `localStorage`
- Using Webpack to bundle application assets