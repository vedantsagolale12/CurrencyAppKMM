## This Tutorial you can find out at udemy https://stevdza-san.com/p/compose-multiplatform-ios-android-development-with-kotlin

# CurrencyApp (Kotlin Multiplatform)

A simple **Kotlin Multiplatform Currency Converter App** built for educational purposes.  
It demonstrates clean architecture, state management, and integration with modern tools like **Ktor, Realm, MongoDB, and a Currency Conversion API**.

---

## ✨ Features
- 🌍 Cross-platform with **Kotlin Multiplatform (KMM)**  
- 🔄 Real-time **Currency Conversion** via external API  
- 📡 **Ktor** for network requests  
- 🗄️ **Realm** for local offline storage  
- ☁️ **MongoDB** as backend database  
- 🏛️ **Clean Architecture** with state management  

---

## 🛠️ Tech Stack
- **Shared Module:** Kotlin, Coroutines, Flow  
- **Networking:** [Ktor](https://ktor.io/)  
- **Database (Local):** [Realm Kotlin SDK](https://docs.mongodb.com/realm/sdk/kotlin/)  
- **Database (Backend):** [MongoDB Atlas](https://www.mongodb.com/atlas)  
- **Currency API:** Conversion API (requires API key)  
- **Architecture:** MVVM + Clean Architecture  

---

## 📂 Project Structure

```
CurrencyApp/
├── shared/ # Shared KMM business logic
│ ├── data/ # Repository, Data sources (Ktor, Realm, MongoDB, API)
│ ├── domain/ # Use cases & models
│ └── presentation # ViewModels, State management
├── androidApp/ # Android UI (Jetpack Compose)
└── iosApp/ # iOS UI (SwiftUI)
```


---

## 🔑 API Setup
1. Sign up at the [Currency Conversion API provider]  
2. Get your **API Key**  
3. Add it in your project (example):
   ```kotlin
   object ApiConfig {
       const val BASE_URL = "https://api.currencyapi.com/"
       const val API_KEY = "YOUR_API_KEY_HERE"
   }```

  ---
  ## Screenshot
  
<img width="1920" height="1080" alt="currencyapp" src="https://github.com/user-attachments/assets/1e14160d-770b-4b23-858c-c60820b71349" />
---

## 📖 Educational Purpose

This project is designed as a learning resource for:

1. Structuring a KMM project with Clean Architecture
2. Managing state across platforms
3. Integrating networking + local + cloud storage with an external API
   

