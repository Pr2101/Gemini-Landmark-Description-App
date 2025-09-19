# 🏞️ Gemini Landmark Description App

The **Gemini Landmark Description App** uses **AI to identify landmarks from images** and provide **real-time, engaging descriptions**. Powered by **Google Gemini AI**, it integrates **image recognition, Wikipedia data, multilingual support, travel insights, and accessibility features** to deliver an **immersive tourist experience**.

---

## ✨ Features

### 🔍 Landmark Recognition

* AI-powered image recognition using **Gemini AI**
* Detailed landmark descriptions and historical insights
* **Wikipedia integration** for reliable, comprehensive information
* Real-time identification from uploaded images

### 💻 User Interface

* Modern, responsive **dark theme**
* Chat-like interaction for easy communication
* Image previews, loading indicators, and animations
* Smooth scrolling for seamless readability

### 🎙 Input Methods

* Text-based queries
* Image uploads
* Voice input with real-time recognition

### 🌍 Travel Information

* In-depth landmark descriptions & history
* Best time to visit, transportation, nearby attractions
* Local tips, weather updates, hotels, restaurants, shopping
* Nightlife, day trips, and accessibility guides

### 🔊 Text-to-Speech

* Real-time text-to-speech conversion
* Multiple voice options with speed & pitch control
* Language support with audio download capability

### 🌐 Translation Features

* Real-time text translation in **10+ languages**
* Auto-language detection & offline mode
* Pronunciation guides and accent selection

### 🗣️ Language Customization

* Input & output language preferences
* Regional dialects and custom pronunciations

### 💱 Currency Converter

* Live exchange rates for **10+ currencies**
* Historical rate tracking, alerts & commission calculator

### 🧳 Travel Planner

* Itinerary creation and budget tracking
* Accommodation booking assistance
* Weather forecasting, visa checks, packing list generator

### 🚦 Route Planner

* Traffic updates and multi-transport options

### 🆘 Emergency Assistance

* Local emergency contacts, hospitals, police stations
* First aid guides and travel advisories
* Medical facility ratings

---

## 🛠 Tech Stack

*   **Frontend**: HTML, CSS, JavaScript (client-side)
*   **Backend**: Node.js, Express.js
*   **AI Engine**: Google Gemini AI
*   **APIs**: Wikipedia API, Frankfurter API (Currency), WeatherAPI.com, OpenStreetMap & OSRM (Maps)
*   **Dependencies**: Axios, Dotenv
*   **Accessibility**: Web Speech API (Voice recognition, text-to-speech, translation)

---

## 🚀 How to Run

1.  **Clone the repository:**

    ```sh
    git clone https://github.com/your-username/gemini-landmark-description-app.git
    cd gemini-landmark-description-app
    ```

2.  **Install dependencies:**

    ```sh
    npm install
    ```

3.  **Set up environment variables:**

    Create a `.env` file in the project root with the following content (replace placeholders with your actual keys):

    ```
    GEMINI_API_KEY=your_gemini_api_key
    WEATHER_API_KEY=your_weather_api_key
    # Note: Wikipedia API and Frankfurter API do not require API keys for basic usage.
    ```

4.  **Start the Node.js Express server:**

    ```sh
    npm start
    ```

5.  **Open in browser:**

    Navigate to `http://localhost:3000` in your web browser.

---

## 📂 Project Structure

```
Gemini-Landmark-Description-App/
│── GeminiLandmarkApp/  # Frontend assets (HTML, CSS, Images)
│   ├── Images/         # Static images for the UI
│   └── index.html      # Main application frontend file
│── server.js           # Node.js Express backend server
│── .env                # Environment variables
│── package.json
│── README.md
```

---





