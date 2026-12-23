# Al Ghadir RO Logistics App

A cross-platform mobile logistics system built with **Flutter**, **Dart**, and **Firebase Cloud Firestore** to automate field sales, daily delivery routing, and water desalination subscription management.


---

## Key Features
- **30-Day Subscription Lifecycle:** Real-time tracking of active subscriptions and renewal timelines.
- **4-Day Recurring Visit Scheduling:** Automated scheduling algorithm calculating upcoming delivery windows.
- **Smart Navigation:** Deep-link integration with **Google Maps** and **Waze** for field routing.
- **One-Tap WhatsApp Integration:** Direct customer updates and invoicing workflows.
- **PDF Invoicing & Visit Alerts:** Automated invoice generation paired with push notifications via **Firebase Cloud Messaging (FCM)**.
- **Arabic RTL Interface:** Mobile UI designed specifically for Arabic right-to-left field operations.
- **Visual Identity:** Custom corporate business cards.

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

<p align="center">
  <img src="images/alghadir-add.jpg.jpeg" width="200" alt="Add Subscriber" />
  <img src="images/alghadir-details.jpg.jpeg" width="200" alt="Subscription Details" />
  <img src="images/alghadir-route.jpg.jpeg" width="200" alt="Daily Route View" />
  <img src="images/alghadir-notification.jpg.jpeg" width="200" alt="Scheduled Visit Alert" />
</p>

### Brand Identity — Business Card
<p align="center">
  <img src="images/alghadir-business-card.jpg.jpeg" width="480" alt="Corporate Business Card Mockup" />
</p>

---

## Privacy & Showcase Notice
This is a **public showcase repository** containing project documentation, system architecture diagrams, and masked/demo visual assets. Proprietary source code, production Firebase configuration files, API keys, and real customer records are kept private.
