# Mock Interview System – Final Year Project

## 📌 Overview

The **Mock Interview System** is an AI‑powered web application designed to simulate real interview scenarios. It helps users practice job interviews by generating AI‑based questions, analyzing facial expressions in real time, converting speech to text, and providing detailed performance feedback.

This project uses a **React.js frontend**, a **Python Flask backend**, and **Google Gemini AI** for intelligent question generation and feedback.

---

## 🚀 Features

### 🔹 AI‑Generated Interview Questions

* Generates tailored interview questions based on **job role** and **experience level** using Gemini AI.

### 🔹 Real‑time Facial Emotion Detection

* Uses **face-api.js** (TensorFlow.js-based) to detect:

  * Emotions
  * Multiple faces
  * Eye contact
  * Interview integrity issues

### 🔹 Speech‑to‑Text Answer Detection

* Converts user’s spoken responses into text using **react-speech-recognition**.

### 🔹 Complete Interview Workflow

* User selects role → system generates questions → user answers via mic & webcam → system analyses → detailed result page with feedback.

### 🔹 Clean and Responsive UI

* Designed using **Bootstrap** & custom CSS.

## 🧩 Technology Stack

### **Frontend (React.js)**

* React.js
* Bootstrap
* Axios
* React Router DOM
* React Toastify
* React Speech Recognition
* face-api.js (emotion detection)
* React Markdown

### **Backend (Python / Flask)**

* Flask
* Flask-CORS
* python-dotenv
* google-generativeai

### **Other Tools**

* WebRTC (camera & microphone)
* TensorFlow.js models for emotion analysis

---

## 🧪 How It Works (Workflow)

### **1. User Input**

* Selects job role
* Selects experience level

### **2. Question Generation**

* Frontend → Backend API → Gemini AI
* Returns structured list of interview questions

### **3. Interview Mode**

* Webcam + mic activated
* Displays questions one by one
* Speech is transcribed
* Facial emotions detected
* User can re-record or skip questions

### **4. Review Generation**

* User responses + facial analysis sent to backend
* AI generates complete feedback:

  * Communication score
  * Emotional consistency
  * Confidence assessment
  * Improvisation skill

### **5. Review Page**

* Beautiful UI showing:

  * All questions & answers
  * Transcript
  * Emotion timeline
  * AI suggestions for improvement







* Project PPT
* Project Report (full 40-50 pages)
* UML Diagrams
* ER Diagram
* SRS Document
