# CoinVault 🪙

**CoinVault** is a sleek, modern budget management application for Android, built entirely with **Jetpack Compose**. It leverages a glassmorphic iOS-inspired design language to provide a premium user experience while helping users manage their 50/30/20 budget (Needs, Wants, Savings) with ease.

## ✨ Features

* **iOS-Inspired UI/UX**: Clean glassmorphic surfaces, subtle borders, and smooth transitions.
* **Dynamic Budgeting**: Automatically calculates remaining balance based on a 50/30/20 budget breakdown.
* **Real-time Calculations**: Instant feedback on whether you are "Over Budget" or "Under Budget."
* **Interactive Progress**: Color-coded progress indicators that turn red when limits are exceeded.
* **Dual Theme Support**: Full support for System Dark Mode and manual Light/Dark toggle.
* **Smart Formatting**: Sophisticated input handling with real-time thousand-separator formatting for currency.
* **Personalized Profile**: Customizable user icons (Emoji-based) and names.

## 🛠️ Tech Stack

* **Language**: Kotlin
* **UI Framework**: Jetpack Compose (Material 3)
* **Architecture**: MVVM (Model-View-ViewModel)
* **State Management**: Kotlin Flows & `collectAsState()`
* **Concurrency**: Coroutines for UI interactions and state handling.

## 📂 Project Structure

```text
com.ssdeveloper.coinvault
├── data             # Data models (Expense.kt)
├── viewmodel        # Business logic (ExpenseViewModel.kt)
├── ui.theme         # Design system (Theme, Color, Type)
└── MainActivity.kt  # App Entry point & Main UI Logic
