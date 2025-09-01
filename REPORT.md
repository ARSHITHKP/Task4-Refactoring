# Task 4 - Refactoring Report

## 📌 Project: To-Do App

### 🔴 Before Refactoring
- Tasks disappeared on page refresh (no localStorage).
- Marking complete required clicking the entire task item.
- Code was less structured (all logic in one function).
- UI was plain and not user-friendly.

### 🟢 After Refactoring
- ✅ Added localStorage → tasks are persistent even after refresh.
- ✅ Used checkboxes for marking tasks → better UX.
- ✅ Structured code into functions: ` addTask()`,   `renderTask() `, `saveTask() `, `updateTaskStatus() `, `deleteTask() `.
- ✅ Improved variable naming (`  taskInput`, `taskList`) for readability.
- ✅ Styled app with gradient background, buttons, and card-style tasks.

### ⚡ Impact on Performance & Readability
- Code is easier to understand and extend.
- Reduced duplication by reusing functions.
- Better user experience with persistent storage and modern design.