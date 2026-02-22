# 🚀 JavaScript DOM Manipulation Practice

A lightweight web project designed to demonstrate and practice the fundamentals of the **Document Object Model (DOM)** using vanilla JavaScript.

## 📋 Features
- **Dynamic Content Updates:** Replaces header text using `getElementById` to create an interactive user experience.
- **Batch Styling:** Selects multiple elements via `getElementsByClassName` and applies styles using a `for` loop.
- **Event-Driven Logic:** Uses HTML `onclick` attributes to trigger JavaScript functions only when the user interacts with the page.

## 📂 Project Structure
- `index.html`: The structural foundation containing UI elements, course lists, and buttons.
- `script.js`: The logic layer responsible for DOM selection, content modification, and styling updates.

## 🛠️ How It Works

### 1. Interactive Greetings
The `changeMessage()` function demonstrates how to target a unique element by its ID. It updates the `innerText` property to provide a personalized message.
> **Design Choice:** The function is linked to a button click to prevent the content from updating automatically before the user is ready.

### 2. Course Availability Checker
The `checkAvailablity()` function highlights how to work with groups of elements:
- It retrieves all elements with the class `.course` into an `HTMLCollection`.
- It iterates through this collection using a `for` loop.
- It dynamically modifies the `style.color` property for every item in the list.

## 🚀 Getting Started
1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>