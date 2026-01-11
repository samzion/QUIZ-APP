# 🧠 Quiz Application (React)

This project is a **simple interactive quiz application** built with **React functional components and hooks**. It demonstrates core React concepts such as state management, conditional rendering, and user-driven UI updates.

---

## 🎯 Overview

The quiz presents users with multiple-choice questions, one at a time. Users can:
- Select an answer for each question
- Navigate between questions
- Finish the quiz
- View results
- Restart the quiz without refreshing the page

The entire UI is **state-driven**, meaning changes in state automatically trigger UI updates.

---

## 🧩 Core Technologies & Concepts

- React Functional Components
- `useState` Hook
- Conditional Rendering
- Derived State
- Immutable State Updates

---

## 📦 Question Data Structure

Questions are stored in a `questionBank` array. Each object contains:
- `question`: The question text
- `options`: Multiple-choice options
- `answer`: The correct answer

```js
{
  question: "What is the capital of France?",
  options: ["Berlin", "London", "Paris", "Rome"],
  answer: "Paris"
}
