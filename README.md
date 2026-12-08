# ShopSmart — Full-Stack E-Commerce Platform (Android & Ktor Backend)

![Kotlin](https://img.shields.io/badge/Kotlin-2.0%2B-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Ktor](https://img.shields.io/badge/Ktor-Backend%20%26%20Client-087CFA?style=for-the-badge&logo=ktor&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Clean%20%2B%20MVVM-00C853?style=for-the-badge)

**ShopSmart** is a full-stack e-commerce mobile application and backend service built end-to-end with **Kotlin**, **Jetpack Compose**, and **Ktor**. Designed around **Clean Architecture** principles and reactive **Unidirectional Data Flow (UDF)**, it delivers a complete, production-grade mobile shopping experience—from onboarding, authentication, catalog browsing, multi-criteria filtering, and cart/checkout flows to order management, real-time order tracking, wishlists, and in-app notifications.

---

## App Screenshots

### Complete UI Design Overview
| Full Design System & Screen Flow |
| :---: |
| <img width="1248" height="832" alt="ShopSmartDesign" src="https://github.com/user-attachments/assets/626b565d-43fa-4d20-98dd-eaa5fe3d8b4e" /> |

### Onboarding & Authentication
| Onboarding Flow | Authentication Flow |
| :---: | :---: |
| <img width="1344" height="756" alt="onbording" src="https://github.com/user-attachments/assets/866e3dce-a647-46f9-952d-ad0853dab2d8" /> | <img width="1344" height="756" alt="Authencation screens" src="https://github.com/user-attachments/assets/58566f90-40b5-49ee-ae5c-bdb4bee0d413" /> |

### Product Discovery, Cart & Checkout
| Storefront, Search & Product Details | Checkout & Live Order Tracking |
| :---: | :---: |
| <img width="1344" height="756" alt="Home and Categories" src="https://github.com/user-attachments/assets/8b4f2bd1-68c7-4e43-8255-afc787e52b75" /> | <img width="1344" height="756" alt="Checkout" src="https://github.com/user-attachments/assets/060322d6-9ba5-45c5-90fe-823a5a9cd69f" /> |

### Account, Orders & Notifications
| Profile, Wishlist & Notifications | Order History & Details |
| :---: | :---: |
| <img width="2048" height="1152" alt="Profile_Wishlist_Notifications" src="https://github.com/user-attachments/assets/dd873b04-2464-4ffa-bb63-baeef55d9d63" /> | <img width="1344" height="756" alt="Order and Detail" src="https://github.com/user-attachments/assets/717335b4-ba00-48df-8525-7b58b7d4a2bd" /> |

---

## Key Features

- **Onboarding & Authentication:**
  - Branded splash screen and a 3-step onboarding carousel (*Discover Amazing Products*, *Fast & Secure Checkout*, *Track Your Orders*) with skip and progression controls.
  - Sign in, sign up, forgot password, and create new password screens with real-time password strength checks (length, numeric, and special character indicators) and social auth entry points.
- **Product Discovery, Search & Filtering:**
  - Home storefront featuring promotional hero banners, quick category shortcuts, featured items, and bottom navigation across *Home*, *Categories*, *Cart*, *Orders*, and *Profile*.
  - Category directory (*Electronics*, *Fashion*, *Home & Living*, *Beauty & Health*, *Books & Stationery*, *Sports & Outdoors*), keyword search results with product/category tabs, sorting, and multi-facet filtering (price range, categories, brands).
  - Product detail and variant selection screens supporting storage tiers, color swatches, quantity steppers, stock status, pricing in `KSh`, and direct *Add to Cart* / *Buy Now* actions.
- **Cart & Multi-Step Checkout:**
  - Cart screen with item quantity controls, item removal, subtotal, shipping fee calculation, and total summary.
  - Guided 3-step checkout stepper (**Shipping** → **Payment** → **Review**) supporting shipping address management, delivery speed options (*Standard Delivery* and *Express Delivery*), payment methods (*M-Pesa*, *Visa / Mastercard*, *PayPal*, *Cash on Delivery*), order placement confirmation with order ID, and live order tracking (*Order Confirmed*, *Processing*, *Shipped*, *Out for Delivery*, *Delivered*).
- **Account, Wishlist, Orders & Notifications:**
  - Filterable order history (*All*, *Processing*, *Shipped*, *Delivered*) and itemized order detail views with order summaries.
  - User profile screen, wishlist view with stock availability badges, and notifications center covering order shipping updates, price drops, new arrivals, and delivery confirmations.
- **Ktor RESTful Backend:**
  - Asynchronous Kotlin backend service handling authentication, product catalog queries, search and filter parameters, cart state, order creation, and order status updates.

---

## Tech Stack

### Android Application
- **Language & Concurrency:** Kotlin, Coroutines, `StateFlow` / `SharedFlow`
- **UI Toolkit:** Jetpack Compose, Material Design 3, Compose Navigation
- **Architecture:** Clean Architecture (Presentation, Domain, Data layers) + MVVM
- **Dependency Injection:** Koin
- **Networking & Serialization:** Ktor Client, `kotlinx.serialization`
- **Local Persistence:** Room / DataStore for offline caching and session tokens

### Backend Service
- **Framework:** Ktor Server (Netty/CIO engine)
- **API & Serialization:** RESTful JSON endpoints, `kotlinx.serialization`, Content Negotiation
- **Security & Validation:** Token-based authentication, structured request validation, status pages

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
└─────────────────────────────────────────────────────────────┘
