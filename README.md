# Simple To Do List

A lightweight browser-based to-do list built with plain HTML, CSS, and JavaScript. The project lets users add tasks, mark tasks as completed, and delete tasks from the page without needing any build tools, package managers, frameworks, or backend services.

## Table Of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How The App Works](#how-the-app-works)
- [File Details](#file-details)
- [Setup And Usage](#setup-and-usage)
- [External Dependencies](#external-dependencies)
- [Customization Guide](#customization-guide)
- [Current Limitations](#current-limitations)
- [Possible Improvements](#possible-improvements)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Project Overview

This project is a simple single-page to-do list application. It is designed as a beginner-friendly frontend project that demonstrates basic DOM selection, event handling, dynamic HTML insertion, CSS styling, and simple UI interactions.

The app contains one task input field, one add button, and a task display area. When the user enters text and clicks **Add**, the task appears in the list. Clicking a task marks it as completed by applying a line-through style. Clicking the trash icon removes the task from the list.

## Features

- Add a new task using the text input and **Add** button.
- Prevent empty tasks from being added.
- Show an alert message when the user tries to add an empty task.
- Display each task as a separate row.
- Mark a task as completed by clicking the task row.
- Remove a task by clicking the trash button.
- Clear the input field after a task is added.
- Use Font Awesome for the trash icon.
- Use the Poppins font from Google Fonts.
- Run directly in the browser without installation.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Defines the page structure and connects styles/scripts |
| CSS3 | Handles layout, colors, spacing, typography, and task states |
| JavaScript | Adds task creation, deletion, completion toggling, and validation |
| Google Fonts | Loads the Poppins font family |
| Font Awesome | Provides the trash/delete icon |

No frontend framework, backend framework, database, bundler, or package manager is used.

## Project Structure

```text
todolist/
|-- README.md
|-- todo.html
|-- todo.css
`-- todo.js
```

### Main Files

| File | Description |
| --- | --- |
| `todo.html` | Main HTML document for the application |
| `todo.css` | Stylesheet for layout, colors, buttons, tasks, and completed state |
| `todo.js` | JavaScript logic for adding, deleting, and completing tasks |
| `README.md` | Project documentation |

## How The App Works

1. The browser loads `todo.html`.
2. `todo.html` loads Google Fonts, Font Awesome, `todo.css`, and `todo.js`.
3. The user types a task into the input field.
4. The user clicks the **Add** button.
5. `todo.js` checks whether the input is empty.
6. If the input is empty, the app shows an alert: `Please Enter a Task`.
7. If the input has text, JavaScript inserts a new `.task` element into `#tasks`.
8. The new task includes the task text and a delete button.
9. Delete buttons receive click handlers that remove their parent task element.
10. Task rows receive click handlers that toggle the `.completed` class.
11. The input field is cleared after the task is added.

## File Details

### `todo.html`

The HTML file contains the main page structure.

Important elements:

- `<div class="container">` wraps the whole to-do interface.
- `<div id="newtask">` contains the task input and add button.
- `<input type="text" placeholder="Task to be done..">` accepts the task text.
- `<button id="push">Add</button>` triggers task creation.
- `<div id="tasks"></div>` receives dynamically created task elements.
- `<script src="todo.js"></script>` loads the JavaScript file.

External stylesheets loaded in this file:

- Google Fonts: `Poppins`
- Font Awesome 5.15.2
- Local stylesheet: `todo.css`

### `todo.css`

The CSS file defines the full visual appearance of the app.

Main styling details:

- Uses a universal reset with `box-sizing: border-box`.
- Sets the page height to `100vh`.
- Applies a purple gradient background to the `body`.
- Centers the main `.container` horizontally using absolute positioning.
- Gives the task input area a white background, padding, rounded corners, and shadow.
- Styles the input with Poppins font, border, padding, and focus state.
- Styles the **Add** button with a purple background and white text.
- Styles the task list area as a white panel with spacing and shadow.
- Uses flexbox for each `.task` row.
- Gives each task a bottom border and pointer cursor.
- Styles delete buttons as square purple buttons.
- Applies line-through text decoration to completed tasks through the `.completed` class.

Important CSS selectors:

| Selector | Purpose |
| --- | --- |
| `*`, `*:before`, `*:after` | Resets spacing and box sizing |
| `body` | Sets viewport height and gradient background |
| `.container` | Positions and sizes the app container |
| `#newtask` | Styles the input/add form area |
| `#newtask input` | Styles the task input |
| `#newtask input:focus` | Changes border color on focus |
| `#newtask button` | Styles the add button |
| `#tasks` | Styles the task list wrapper |
| `.task` | Styles each task item |
| `.task span` | Styles task text |
| `.task button` | Styles the delete button |
| `.completed` | Marks tasks as completed using line-through |

### `todo.js`

The JavaScript file contains all app behavior.

Main logic:

- Selects the **Add** button with `document.querySelector('#push')`.
- Assigns a click handler using `.onclick`.
- Reads the input value from `#newtask input`.
- Checks whether the input length is `0`.
- Shows an alert if the input is empty.
- Uses `innerHTML +=` to append a new task element when input is valid.
- Selects all `.delete` buttons and attaches delete handlers.
- Selects all `.task` rows and attaches completion toggle handlers.
- Clears the input after adding a task.

Generated task markup:

```html
<div class="task">
    <span id="taskname">
        Task text
    </span>
    <button class="delete">
        <i class="far fa-trash-alt"></i>
    </button>
</div>
```

Important JavaScript selectors:

| Selector | Purpose |
| --- | --- |
| `#push` | Finds the add button |
| `#newtask input` | Finds the text input |
| `#tasks` | Finds the task list container |
| `.delete` | Finds delete buttons |
| `.task` | Finds all task rows |

## Setup And Usage

Because this is a static frontend project, no installation is required.

### Option 1: Open Directly In Browser

1. Open the project folder.
2. Double-click `todo.html`.
3. The app will open in your default browser.

### Option 2: Use A Local Server

You can also serve the folder with any static server.

Using Python:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/todo.html
```

Using VS Code Live Server:

1. Install the **Live Server** extension.
2. Right-click `todo.html`.
3. Select **Open with Live Server**.

## External Dependencies

The app loads two external CDN resources from the internet:

| Dependency | URL | Purpose |
| --- | --- | --- |
| Google Fonts | `https://fonts.googleapis.com/css2?family=Poppins:wght@400;500&display=swap` | Loads the Poppins font |
| Font Awesome | `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.2/css/all.min.css` | Loads the trash icon |

If the browser is offline, the app still works, but:

- The Poppins font may not load.
- The trash icon may not display correctly.

## Customization Guide

### Change The Page Title

Edit the `<title>` tag in `todo.html`:

```html
<title>Simple To Do List</title>
```

### Change The Input Placeholder

Edit the placeholder text in `todo.html`:

```html
<input type="text" placeholder="Task to be done..">
```

### Change The Background Colors

Edit the gradient colors in `todo.css`:

```css
body {
    background: linear-gradient(
        135deg,
        #8052ec,
        #d161ff
    );
}
```

### Change The Button Color

Edit the `background-color` in these selectors:

```css
#newtask button {
    background-color: #8052ec;
}

.task button {
    background-color: #8052ec;
}
```

### Change Completed Task Styling

Edit the `.completed` class in `todo.css`:

```css
.completed {
    text-decoration: line-through;
}
```

## Current Limitations

- Tasks are not saved after the page reloads.
- There is no browser local storage integration.
- There is no backend or database.
- Pressing the Enter key does not add a task.
- Task input is inserted using `innerHTML`, so raw user input is not sanitized.
- Multiple generated tasks reuse the same `id="taskname"`, even though HTML IDs should be unique.
- Delete and task click handlers are reattached to all existing tasks every time a new task is added.
- Clicking the delete button can also trigger the task row click because the button is inside the task row.
- There is no edit task feature.
- There is no due date, priority, category, or filtering system.
- There is no responsive mobile-specific layout.
- The HTML file does not currently include a viewport meta tag.

## Possible Improvements

- Save tasks with `localStorage`.
- Add Enter key support for creating tasks.
- Sanitize user input or create DOM elements with `document.createElement`.
- Replace repeated `id="taskname"` with a class such as `class="taskname"`.
- Use event delegation for task completion and deletion.
- Stop delete button clicks from also toggling task completion.
- Add task editing.
- Add task counts for total, active, and completed tasks.
- Add filters for all, active, and completed tasks.
- Add a clear completed button.
- Add a responsive layout for smaller screens.
- Add a `<meta name="viewport">` tag for better mobile behavior.
- Add accessibility improvements such as labels, ARIA text, and keyboard-friendly controls.
- Add automated tests if the project grows.

## Troubleshooting

### The Trash Icon Does Not Show

Check your internet connection. The trash icon comes from the Font Awesome CDN.

### The Font Looks Different

Check your internet connection. The Poppins font comes from Google Fonts.

### Tasks Disappear After Refreshing

This is expected in the current version. Tasks only exist in the page memory and are not stored permanently.

### The App Does Not Open Correctly

Make sure `todo.html`, `todo.css`, and `todo.js` are in the same folder. The HTML file expects these exact local filenames:

```html
<link rel="stylesheet" href="todo.css">
<script src="todo.js"></script>
```

## License

No license file is currently included in this project. Add a license before publishing or sharing the project publicly if you want others to know how they are allowed to use, modify, or distribute it.
