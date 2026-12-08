

# ShopSmart — Full-Stack E-Commerce Platform (Android & Ktor Backend)

![Kotlin](https://img.shields.io/badge/Kotlin-2.0%2B-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Ktor](https://img.shields.io/badge/Ktor-Backend%20%26%20Client-087CFA?style=for-the-badge&logo=ktor&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Clean%20%2B%20MVVM-00C853?style=for-the-badge)

**ShopSmart** is a full-stack e-commerce mobile application and backend service built end-to-end with **Kotlin**, **Jetpack Compose**, and **Ktor**. Designed around **Clean Architecture** principles and reactive **Unidirectional Data Flow (UDF)**, it delivers a complete, production-grade mobile shopping experience—from onboarding, authentication, catalog browsing, multi-criteria filtering, and cart/checkout flows to order management, real-time order tracking, wishlists, and in-app notifications.

---

## App Screenshots

### Onboarding & Authentication
| Onboarding Flow | Authentication Flow |
| :---: | :---: |
| ![Onboarding Screens](<img width="1344" height="756" alt="onbording" src="https://github.com/user-attachments/assets/866e3dce-a647-46f9-952d-ad0853dab2d8" />
) | ![Authentication Screens](<img width="1344" height="756" alt="Authencation screens" src="https://github.com/user-attachments/assets/58566f90-40b5-49ee-ae5c-bdb4bee0d413" />
) |

### Product Discovery, Cart & Checkout
| Storefront, Search & Product Details | Checkout & Live Order Tracking |
| :---: | :---: |
| ![Storefront and Discovery](<img width="1344" height="756" alt="Home and Categories" src="https://github.com/user-attachments/assets/8b4f2bd1-68c7-4e43-8255-afc787e52b75" />
 | ![Checkout and Order Tracking](<img width="1344" height="756" alt="Checkout" src="https://github.com/user-attachments/assets/060322d6-9ba5-45c5-90fe-823a5a9cd69f" />
) |

### Account, Orders & Notifications
| Profile, Wishlist & Notifications | Order History & Details |
| :---: | :---: |
| ![Profile, Wishlist and Notifications](<img width="1400" height="900" alt="project-shopsmart" src="https://github.com/user-attachments/assets/e5bbb91f-edc4-4a73-9206-c189cdecc9d5" />
) | ![Orders and Order Details](<img width="1344" height="756" alt="Order and Detail" src="https://github.com/user-attachments/assets/717335b4-ba00-48df-8525-7b58b7d4a2bd" />
) |

---

## Key Features

* **Onboarding & Authentication:** Branded splash screen, multi-step onboarding carousel, sign in, sign up, forgot password, and password reset flows with input validation.
* **Product Discovery & Filtering:** Dynamic home storefront with featured banners, category navigation (Electronics, Fashion, Home & Living, Beauty, Books, Sports), keyword search, multi-parameter filtering (price range slider, categories, brands), and rich product detail views with variant selection (storage, color, quantity).
* **Cart & Multi-Step Checkout:** Real-time cart management with quantity adjustments, subtotal/shipping calculations, and a guided 3-step checkout flow (**Shipping Address & Delivery Method** → **Payment Method** including M-Pesa, Visa/Mastercard, PayPal, and Cash on Delivery → **Order Review & Confirmation**).
* **Order Lifecycle & Live Tracking:** Filterable order history (*All*, *Processing*, *Shipped*, *Delivered*), itemized order detail breakdowns, and a step-by-step visual order tracking timeline.
* **User Account & Engagement:** User profile management, saved wishlist items with stock status, and categorized in-app notifications (*Order Shipped*, *Price Drops*, *New Arrivals*, *Order Delivered*).
* **Ktor RESTful Backend:** Lightweight, asynchronous Kotlin server handling authentication, product catalog queries, filtering, cart synchronization, order placement, and status updates.

---

## Tech Stack

### Android Application
* **Language & Concurrency:** Kotlin, Coroutines, `StateFlow` / `SharedFlow`
* **UI Toolkit:** Jetpack Compose, Material Design 3, Compose Navigation
* **Architecture:** Clean Architecture (Presentation, Domain, Data layers) + MVVM
* **Dependency Injection:** Koin
* **Networking & Serialization:** Ktor Client, `kotlinx.serialization`
* **Local Persistence:** Room / DataStore for offline caching and session tokens

### Backend Service
* **Framework:** Ktor Server (Netty/CIO engine)
* **API & Serialization:** RESTful JSON endpoints, `kotlinx.serialization`, Content Negotiation
* **Security & Validation:** Token-based authentication, structured request validation, status pages

---

## Architecture Overview

ShopSmart follows **Clean Architecture** and **Unidirectional Data Flow (UDF)** to keep business logic decoupled from UI rendering and framework dependencies:

```text
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                       │
│   Jetpack Compose Screens  ◄──(StateFlow)──  ViewModels     │
│            │                                     ▲          │
│       (UI Events)                           (Use Cases)     │
└────────────┼─────────────────────────────────────┼──────────┘
             ▼                                     │
┌─────────────────────────────────────────────────────────────┐
│                       Domain Layer                          │
│         Business Use Cases  •  Domain Models  •  Interfaces │
└──────────────────────────────────┬──────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────┐
│                        Data Layer                           │
│   Repository Implementations  ──► Ktor Client / Local Cache │
└──────────────────────────────────┬──────────────────────────┘
                                   │ (REST / JSON)
                                   ▼
┌─────────────────────────────────────────────────────────────┐
│                    Ktor Backend Server                      │
│       Routing  ──►  Services  ──►  Data Storage / Models    │
└─────────────────────────────────────────────────────────────┘<img width="1248" height="832" alt="ShopSmartDesign" src="https://github.com/user-attachments/assets/626b565d-43fa-4d20-98dd-eaa5fe3d8b4e" />
<img width="1344" height="756" alt="Order and Detail" src="https://github.com/user-attachments/assets/717335b4-ba00-48df-8525-7b58b7d4a2bd" />
<img width="1344" height="756" alt="onbording" src="https://github.com/user-attachments/assets/866e3dce-a647-46f9-952d-ad0853dab2d8" />
<img width="1344" height="756" alt="Home and Categories" src="https://github.com/user-attachments/assets/8b4f2bd1-68c7-4e43-8255-afc787e52b75" />
<img width="1344" height="756" alt="Checkout" src="https://github.com/user-attachments/assets/060322d6-9ba5-45c5-90fe-823a5a9cd69f" />
<img width="1344" height="756" alt="Authencation screens" src="https://github.com/user-attachments/assets/58566f90-40b5-49ee-ae5c-bdb4bee0d413" />

<img width="1400" height="900" alt="project-shopsmart" src="https://github.com/user-attachments/assets/e5bbb91f-edc4-4a73-9206-c189cdecc9d5" />

