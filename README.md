# Focus Task Tracker

A minimalist, client-side web application prototype designed to streamline task execution and reduce cognitive load for university students. 

## 📖 Overview
The Focus Task Tracker was engineered to combat the "time blindness" and digital fatigue often associated with complex, enterprise-grade productivity suites. By utilizing a stark, high-contrast visual design, pre-attentive color-coding, and gamified progress tracking, this application helps users quickly triage their workload and maintain momentum without unnecessary friction.

This project was developed as a prototype for **COSC 402 - CTTC** at the Polytechnic University of the Philippines (PUP).

## ✨ Features
* **Zero-Friction Task Management:** Quickly add, complete, and delete tasks in a completely distraction-free environment.
* **Task Triage (Visual Hierarchy):** Assign priorities (High, Med, Low) to tasks. The UI automatically applies color-coded visual markers to help users instantly identify critical work without deliberate reading.
* **Dynamic Progress Bar:** A responsive, gamified progress bar calculates completion percentage in real-time, providing immediate positive reinforcement.
* **Local Data Persistence:** Utilizes the browser's native `Window.localStorage` API. Your tasks are saved directly to your machine and will persist even if you refresh the page or close the browser.
* **Accessible & Inclusive Design:** Built with standard WAI-ARIA labels for screen reader compatibility and a high-contrast layout to prevent visual strain.

## 🛠️ Technology Stack
This is a lightweight, monolithic client-side prototype. It requires no backend server, no package managers, and no external dependencies.
* **HTML5:** Semantic structure and WAI-ARIA accessibility integration.
* **CSS3:** Custom styling, Flexbox layout, and state-change micro-animations.
* **Vanilla JavaScript (ES6):** State management, DOM manipulation, and local storage serialization.

## 🚀 Getting Started
Because this application is entirely client-side, installation is instant.

1. Download or clone the repository.
2. Ensure the file is named `index.html`.
3. Double-click `index.html` to open it in your default web browser (Chrome, Firefox, Safari, Edge).
4. Start adding tasks!

## 📂 Project Structure
```text
focus-task-tracker/
│
└── index.html      # The single-file application containing HTML, CSS, and JS logic