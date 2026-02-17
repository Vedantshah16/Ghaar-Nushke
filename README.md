# 🌿 GharNuskhe – Ayurvedic Home Remedies App

> A React Native (Expo) mobile application providing verified, safe, and accessible Ayurvedic home remedies with AI-powered assistance.

---

## 📱 Overview

**GharNuskhe** ("Home Remedies") is a cross-platform mobile application built using React Native and Expo. The app offers a structured database of verified Ayurvedic remedies, personalized health tracking, and an AI assistant for answering health-related queries.

The goal of the app is to provide users with safe, easy-to-follow natural remedies commonly found in Indian households while clearly highlighting medical boundaries and safety precautions.

---

## 🚀 Features

### 🔍 Remedy Search & Browsing
- Search remedies by symptom (e.g., Cold, Headache)
- Browse by category (Respiratory, Digestive, Skin, etc.)
- Ingredient-based reverse search ("What can I make with ginger?")
- 60+ verified remedy entries

### 📖 Detailed Remedy View
- Ingredients with emojis
- Step-by-step preparation instructions
- Preparation time & difficulty level
- Safety warnings
- “When to See a Doctor” section
- Share remedy feature
- Bookmark functionality

### 🤖 AI Health Assistant
- Integrated with Google Gemini API
- Context-aware Ayurvedic responses
- Built-in safety prompt structure

### 👤 Health Profile System
- Editable user profile (Name, Age, Gender, Height, Weight, Blood Group)
- BMI auto-calculation
- Profile picture upload (expo-image-picker)
- Persistent storage using AsyncStorage

### 🔊 Accessibility
- Text-to-Speech support (expo-speech)
- Reads remedy steps aloud

### 🌙 Settings & Customization
- Dark Mode toggle
- Notifications toggle
- Logout & Delete Account
- Preferences stored locally

### 🛠 Admin Panel
- Password-protected access
- View total remedies & categories
- Search and delete remedy entries
- Database management interface

---

## 🛠 Tech Stack

- React Native (Expo)
- React Navigation (Stack + Bottom Tabs)
- React Hooks (useState, useEffect, useContext)
- AsyncStorage
- Google Gemini API
- expo-speech
- expo-image-picker
- react-native-vector-icons

---

## 📂 Project Structure

