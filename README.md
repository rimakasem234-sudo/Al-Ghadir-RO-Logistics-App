# Al Ghadir RO Logistics App

A cross-platform mobile logistics system built with **Flutter**, **Dart**, and **Firebase Cloud Firestore** to automate field sales, daily delivery routing, and water desalination subscription management.

> **Portfolio Case Study:** [View full case study](https://rimakasem234-sudo.github.io/my-portfolio/projects/al-ghadir-ro.html)

---

## Key Features
- **30-Day Subscription Lifecycle:** Real-time tracking of active subscriptions and renewal timelines.
- **4-Day Recurring Visit Scheduling:** Automated scheduling algorithm calculating upcoming delivery windows.
- **Smart Navigation:** Deep-link integration with **Google Maps** and **Waze** for field routing.
- **One-Tap WhatsApp Integration:** Direct customer updates and invoicing workflows.
- **PDF Invoicing & Visit Alerts:** Automated invoice generation paired with push notifications via **Firebase Cloud Messaging (FCM)**.
- **Arabic RTL Interface:** Mobile UI designed specifically for Arabic right-to-left field operations.
- **Visual Identity:** Custom corporate business cards and CMYK-optimized marketing flyers.

---

## Tech Stack
- **Mobile Framework:** Flutter & Dart
- **Backend & Real-Time Data:** Firebase Cloud Firestore & FCM
- **Integrations:** Google Maps / Waze deep links, WhatsApp integration
- **Design & Branding:** UI/UX mockups and print-ready marketing assets

---

## System Architecture

![Al Ghadir RO System Architecture](images/al-ghadir-ro-architecture.png.jpeg)

The architecture follows four integrated layers with a closed-loop feedback mechanism to synchronize UI state changes from real-time streams:
1. **Presentation:** Arabic RTL Flutter UI for subscriber management and daily routing.
2. **Business Logic:** Dart services handling the 30-day lifecycle, 4-day visit scheduling algorithm, and state updates.
3. **Cloud/Alerts:** Cloud Firestore real-time streams and FCM push notifications.
4. **External OS:** Deep-link navigation (Google Maps/Waze) and one-tap WhatsApp communication.

---

## App Screens & Visual Identity

### 1. Add Subscriber
![Add Subscriber Screen](images/alghadir-add.jpg.jpeg)

### 2. Subscription Details
![Subscription Details Screen](images/alghadir-details.jpg.jpeg)

### 3. Daily Route View
![Daily Route View Screen](images/alghadir-route.jpg.jpeg)

### 4. Scheduled Visit Alert
![Scheduled Visit Alert](images/alghadir-notification.jpg.jpeg)

### 5. Brand Identity — Business Card
![Corporate Business Card Mockup](images/alghadir-business-card.jpg.jpeg)

---

## Privacy & Showcase Notice
This is a **public showcase repository** containing project documentation, system architecture diagrams, and masked/demo visual assets. Proprietary source code, production Firebase configuration files, API keys, and real customer records are kept private.
