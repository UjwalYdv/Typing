# Typing Speed Test: Project Documentation

This document provides a comprehensive overview of the Typing Speed Test application, including its architecture, features, and code implementation. It is intended to be a guide for understanding the project and preparing for related technical interview questions.

## 1. Project Overview

The Typing Speed Test is a web-based application designed to measure and improve a user's typing speed and accuracy. It provides a clean, user-friendly interface where users can type a randomly generated passage of text within a set time limit. The application gives immediate feedback on performance, including words per minute (WPM) and accuracy.

### Key Features:

*   **Real-time Typing Analysis:** The application tracks typing progress as the user types.
*   **Customizable Tests:** Users can select:
    *   **Time Limit:** 30 or 60 seconds.
    *   **Difficulty:** "Beginner" (common words) or "Pro" (more complex words).
*   **Performance Metrics:** After each test, the application calculates and displays:
    *   **WPM (Words Per Minute):** The number of correctly typed words, adjusted for the selected time.
    *   **PA (Percentage Accuracy):** The percentage of correctly typed words out of all words attempted.
*   **Interactive UI:** The interface provides visual cues for correct and incorrect words and highlights the current word.
*   **Restart Functionality:** Users can easily restart the test to try again.

## 2. Technologies Used

The project is built using fundamental web technologies:

*   **HTML:** Provides the structure and content of the application. It uses the Bootstrap 4 framework for a responsive layout.
*   **CSS:** Styles the application, defining its appearance, including the dark theme, fonts, and layout adjustments.
*   **JavaScript (ES6):** Powers the application's logic and interactivity. It handles everything from generating the test to calculating the results.

## 3. File Structure

The project is organized into the following files:

*   `index.html`: The main HTML file that defines the structure of the web page.
*   `styles.css`: The stylesheet responsible for the visual presentation.
*   `app.js`: The JavaScript file containing all the application's logic.
*   `README.md`: The project's readme file.
*   `frontUI.png`: A screenshot of the main user interface.
*   `Result.png`: A screenshot of the results screen.
*   `raj.ico`: The favicon for the website.

## 4. Code Walkthrough and Core Functionality

The core logic of the application resides in `app.js`. Here's a breakdown of how it works:

### 4.1. DOM Element Selection and Initial State

The script begins by getting references to all the necessary HTML elements (the text display area, input field, timer, etc.). It also initializes variables to manage the state of the application, such as `wordNo`, `wordsCorrect`, `timer`, and `difficulty`.

```javascript
const testItem = document.getElementById("textDisplay");
const inputItem = document.getElementById("textInput");
// ... other element selections

var wordNo = 1;
var wordsSubmitted = 0;
var wordsCorrect = 0;
var timer = 30;
var flag = 0; // Used to start the timer only once
var factor = 2; // Multiplier for WPM calculation (2 for 30s, 1 for 60s)
var difficulty = 1; // 1 for beginner, 2 for pro
```

### 4.2. Event Listeners

Event listeners are the heart of the application's interactivity:

*   **`inputItem.addEventListener('input', ...)`:** This is the most critical event. It fires every time the user types in the textarea.
    *   It starts the timer on the very first keypress (`if(flag===0)`).
    *   If the user presses the spacebar, it calls `checkWord()` to evaluate the typed word.
    *   For any other character, it calls `currentWord()` to provide real-time feedback on the current word being typed.

*   **`thirty.addEventListener(...)`, `sixty.addEventListener(...)`, `beg.addEventListener(...)`, `pro.addEventListener(...)`:** These handle the user's selection of test duration and difficulty, updating the state variables accordingly.

*   **`restartBtn.addEventListener('click', ...)`:** This resets all state variables, clears the timer, and generates a new test for the user.

### 4.3. Game Logic Functions

*   **`displayTest(diff)`:**
    *   This function is responsible for generating and displaying the random words for the test.
    *   It calls `randomWords(diff)` to get an array of words based on the selected difficulty.
    *   It then dynamically creates `<span>` elements for each word and appends them to the text display area.

*   **`randomWords(diff)`:**
    *   This function contains two arrays of words: `basicWords` and `topWords`.
    *   Based on the `diff` parameter, it selects one of these arrays and then randomly picks 40 words from it to create the test.

*   **`timeStart()`:**
    *   This function uses `setInterval` to create a countdown timer that decrements the displayed time every second.
    *   When the timer reaches -1, it calls `timeOver()`.

### 4.4. Word Checking and Scoring

*   **`checkWord()`:**
    *   This function is called when the user presses the spacebar.
    *   It compares the user's typed word with the correct word from the `<span>` element.
    *   It updates `wordsCorrect` and `wordsSubmitted` and styles the word as "correct" or "wrong".
    *   It then highlights the next word to be typed.

*   **`currentWord()`:**
    *   This function provides live feedback as the user is typing a word. It checks if the currently typed substring matches the beginning of the correct word and styles it accordingly.

*   **`displayScore()`:**
    *   This function is called at the end of the test.
    *   It calculates the percentage accuracy (`(wordsCorrect / wordsSubmitted) * 100`).
    *   It calculates the WPM by multiplying `wordsCorrect` by a `factor` (which is 1 for a 60s test and 2 for a 30s test).
    *   It then updates the UI to display these scores.

## 5. Potential Interview Questions and Answers

Here are some common questions an interviewer might ask about this project:

**Q1: How do you calculate the Words Per Minute (WPM)?**

**A:** The WPM is calculated based on the number of correctly typed words within the given time. If the test duration is 60 seconds, the WPM is simply the number of correct words. If the test is 30 seconds long, the number of correct words is multiplied by 2 to normalize it to a per-minute metric.

**Q2: Explain the use of `setInterval` in your code.**

**A:** `setInterval` is a JavaScript function that repeatedly calls a function or executes a code snippet, with a fixed time delay between each call. In this application, I use it to create the countdown timer. The `timeStart` function sets up an interval that decrements the displayed time by one every 1000 milliseconds (1 second). It's important to clear this interval using `clearInterval` when the timer finishes or the test is restarted to prevent it from running indefinitely.

**Q3: How do you give real-time feedback to the user as they type?**

**A:** I use the `input` event on the text area. The event listener calls the `currentWord` function. This function compares the user's input value with the current word from the display area. If the input matches the beginning of the word, I apply a "current" class to it. If it doesn't match, I apply a "wrong" class. This gives the user immediate visual feedback on their accuracy.

**Q4: How could you improve this project?**

**A:** There are several ways this project could be enhanced:

*   **More Test Variations:** Add options for different test durations (e.g., 2 minutes, 5 minutes) and different text sources (e.g., famous quotes, paragraphs from books).
*   **User Accounts and Progress Tracking:** Implement a backend (e.g., using Node.js and a database) to allow users to create accounts, save their test results, and track their improvement over time with charts and graphs.
*   **Improved UI/UX:** Add a visual caret that moves as the user types, and perhaps different color themes for the user to choose from.
*   **Sound Effects:** Add optional sound effects for keypresses and errors to make the experience more engaging.

**Q5: Why did you choose to use vanilla JavaScript instead of a framework like React or Vue?**

**A:** For this project, vanilla JavaScript is a great choice because the application's scope is well-defined and doesn't involve complex state management or a large number of components. Using vanilla JS demonstrates a strong understanding of core web technologies like the DOM, events, and asynchronous programming. It also keeps the project lightweight and performant without the overhead of a framework.

**Q6: What is the purpose of `event.data` in your input event listener?**

**A:** `event.data` holds the character that was just entered by the user. I use it to detect if the user has pressed the spacebar (`/\s/g.test(charEntered)`), which signals the end of a word. This is a key part of the logic for deciding when to check the typed word.

By studying this document, you should be well-prepared to discuss the Typing Speed Test application in detail and answer related technical questions confidently. Good luck with your interview!
