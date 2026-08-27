# 🩸 BloodReach

> A high-performance, real-time blood donation platform built with **React Native** and **Firebase**. BloodReach bridges the gap between donors and patients by leveraging geo-spatial location matching and instant push notifications during critical medical emergencies.

---

## ✨ Features

* **🔐 Authentication & Onboarding:** Secure sign-in workflow supporting Email/Password and Google Sign-in.
* **👥 Role-Based Workflows:** Customized experiences tailored for both Donors and Requesters.
* **📍 Smart Geo-Matching:** Precise location-based donor matching powered by `geofire-common`.
* **🚨 Real-Time Emergency Alerts:** Immediate blood request notifications dispatched via Firebase Cloud Messaging (FCM) and Notifee.
* **🏥 Request Management:** Instant emergency request creation specifying blood group, hospital location, and urgency levels.
* **❤️ Nearby Donor Discovery:** Interactive system to search and connect with available donors nearby.
* **🎨 Modern UI/UX:** Clean, intuitive interface crafted with React Native Paper, custom vectors, and smooth gradients.
* **⚡ Production-Ready Architecture:** Modular, typed codebase optimized for performance and maintainability.

---

## 🛠️ Tech Stack

| Category | Technology |
| :--- | :--- |
| **Framework** | React Native (TypeScript) |
| **UI Library** | React Native Paper, React Native Vector Icons |
| **Authentication** | Firebase Authentication (Google & Email/Password) |
| **Database** | Firestore Database (Real-time Sync) |
| **Backend & Logic** | Firebase Cloud Functions |
| **Geo-Matching** | `geofire-common` + Geolocation Services |
| **Notifications** | FCM (Firebase Cloud Messaging) + Notifee |

---

## 🏗️ Architecture Overview

```text
[ React Native Mobile App ]
        │
        ├──> Firebase Auth (Google & Email/Password)
        │
        ├──> Firestore Database (Real-time sync & Geofire Queries)
        │
        └──> Cloud Functions ──> FCM + Notifee ──> [ Donor Mobile Devices ]
