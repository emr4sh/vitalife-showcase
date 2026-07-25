# 🍃 VitaLife Mobile - AI-Powered Nutrition & Diet Assistant

Welcome to the **VitaLife** showcase repository! This repository demonstrates the design, architecture, and user interface of **VitaLife**, a native Flutter mobile application integrated with a Node.js + Express backend. 

VitaLife is designed to act as an intelligent companion for healthy living, leveraging Google's **Gemini AI** to analyze meal photographs, answer diet-related questions, and track nutritional progress.

---

## 📱 Application Preview (Screenshots)

Below is a gallery showcasing the modern user interface, onboarding flow, core dashboards, and AI integration inside the app.

<table align="center">
  <tr>
    <td align="center" width="30%">
      <img src="images/screenshot_1.jpeg" alt="VitaLife Screen 1" style="border-radius: 10px; max-width: 100%; height: auto;" />
      <br /><sub>Onboarding / Splash</sub>
    </td>
    <td align="center" width="30%">
      <img src="images/screenshot_2.jpeg" alt="VitaLife Screen 2" style="border-radius: 10px; max-width: 100%; height: auto;" />
      <br /><sub>Authentication / Login</sub>
    </td>
    <td align="center" width="30%">
      <img src="images/screenshot_3.jpeg" alt="VitaLife Screen 3" style="border-radius: 10px; max-width: 100%; height: auto;" />
      <br /><sub>Main Dashboard</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="30%">
      <img src="images/screenshot_4.jpeg" alt="VitaLife Screen 4" style="border-radius: 10px; max-width: 100%; height: auto;" />
      <br /><sub>Nutrition Tracker</sub>
    </td>
    <td align="center" width="30%">
      <img src="images/screenshot_5.jpeg" alt="VitaLife Screen 5" style="border-radius: 10px; max-width: 100%; height: auto;" />
      <br /><sub>AI Meal Photo Analysis</sub>
    </td>
    <td align="center" width="30%">
      <img src="images/screenshot_6.jpeg" alt="VitaLife Screen 6" style="border-radius: 10px; max-width: 100%; height: auto;" />
      <br /><sub>AI Diet Chat Assistant</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="30%">
      <img src="images/screenshot_7.jpeg" alt="VitaLife Screen 7" style="border-radius: 10px; max-width: 100%; height: auto;" />
      <br /><sub>Recipes & Meal Suggestion</sub>
    </td>
    <td align="center" width="30%">
      <img src="images/screenshot_8.jpeg" alt="VitaLife Screen 8" style="border-radius: 10px; max-width: 100%; height: auto;" />
      <br /><sub>Progress Analytics</sub>
    </td>
    <td align="center" width="30%">
      <img src="images/screenshot_9.jpeg" alt="VitaLife Screen 9" style="border-radius: 10px; max-width: 100%; height: auto;" />
      <br /><sub>Settings & Customization</sub>
    </td>
  </tr>
</table>

---

## ✨ Key Features

- **📸 AI Meal Photo Analysis**: Users can take a photo of their plate or upload an image. The backend communicates with **Gemini AI** to visually analyze the food, estimate portion sizes, and calculate macronutrients (calories, protein, fats, and carbs) instantly.
- **💬 Intelligent AI Chat Assistant**: An interactive conversational agent that provides custom healthy recipes, answers scientific questions about ingredients, and helps build personalized diet plans.
- **🔒 Secure Authentication & Sync**: Integrates **Firebase Auth** (including Google Sign-In) to manage user accounts. All user data, metrics, and logs are synchronized across devices using **Cloud Firestore**.
- **🔔 Reminders & Notifications**: Employs local notifications (`flutter_local_notifications`) and push notifications (`firebase_messaging`) to keep users engaged, remind them of water intake, and track meals.
- **🎨 Premium Custom UI/UX**: Includes custom design tokens (shapes, colors, custom fonts via `google_fonts`), modern shimmer loading states (`shimmer`), vector animations (`lottie`), and physical device widgets (`home_widget`).

---

## 🛠️ Tech Stack & Architecture

### **Frontend (Mobile App)**
- **Framework**: Flutter (Dart)
- **State & Storage**: SharedPreferences & secure local caching services
- **Backend Sync**: Cloud Firestore & Firebase Storage
- **UI & Interaction**: Google Fonts, Lottie Vector Animations, Shimmer Loading, Custom Icons
- **Notifications**: Firebase Cloud Messaging (FCM) & local notification schedulers

### **Backend (API Service)**
- **Environment**: Node.js, Express (TypeScript/JavaScript)
- **AI Engine**: Google Gemini Pro (Text) and Gemini Flash (Vision)
- **Deployment**: Configured for Render via Blueprint (`render.yaml`)
- **Security**: Strict credential isolation where API keys and secrets reside entirely on the backend server (`.env`).

---

## 📁 Repository Structure & Services

The application codebase is organized into modular services for clear separation of concerns:

- **`vitalife_auth_service`**: Manages secure session lifecycle, token renewals, and third-party login providers.
- **`food_nutrition_service`**: Orchestrates food queries, logs local meals, and synchronizes calorie intake budgets.
- **`gemini_proxy_service`**: Proxies requests from the app to the Node.js API to fetch AI-generated diet plans and image classification safely.
- **`vitalife_messaging_service`**: Handles token registration and background/foreground push notification events.
- **`vitalife_design_system`**: Houses central UI tokens, custom palettes, button styles, and cards.

---

## 🚀 How It Works (High-Level Overview)

1. **Authentication**: Users sign in via Firebase, creating a secure user profile.
2. **Photo Capture**: The user captures a meal image.
3. **API Proxy request**: The app sends the image via `http` to the Node.js Express backend.
4. **AI Generation**: The backend passes the image to the Gemini Vision API with tailored prompts to extract precise nutritional estimation.
5. **Data Hydration**: The estimation is sent back to the app, allowing the user to review, modify, and save the meal directly to their daily logs.

---

*Note: This repository contains the project showcase and visual assets representing the application interfaces.*
