# Storefront

[![License: MIT](https://img.shields.org/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**An ASP.NET Core ecommerce application built in public.**

Storefront began life as the companion code repository for *Building Your First Shopping Basket*. Since publication, the project has continued to evolve through a series of articles exploring more realistic ecommerce concerns including catalogue management, data seeding, reusable UI components, order tracking, search and filtering.

---

## Project Vision

Storefront is gradually evolving from a teaching project into a real online vintage clothing store.

The catalogue experience currently being implemented is based on the following design concept:

![Storefront Catalogue Vision](Docs/Images/product-catalogue.jpg)

Many of the features shown above, including rich product cards, inventory metadata, category filtering, search and pagination, are currently being developed and documented on my blog:

[Practical Code](https://www.practicalcode.dev/building-a-storefront-in-aspnet-core)

---

## 🛠️ Tech Stack & Key Technologies

* **Language:** C#
* **Framework:** ASP.NET Core
* **Database:** PostgreSQL / SQLite
  SQLite is used for local development. PostgreSQL can be used for production deployments.
* **Authentication & Security:** Native .NET Password Hashing
* **Deployment & Tooling:** Railway CLI for deployment, Git for version control

---

## ✨ Technical Highlights

- [x] **Razor Pages UI Architecture:** Clean, server‑rendered HTML with PageModels, form handling, validation, and simple, maintainable UI flows.
- [x] **Pragmatic Service Architecture:** Simple, clean separation of concerns using C# services, intentionally avoiding over-engineered abstractions and interfaces so the code remains easy to follow.
- [x] **Secure Authentication:** Secure password hashing using native .NET cryptographic primitives.
- [x] **Database Integration:** Fully typed queries, schema migrations and relational modeling.
- [x] **Third-Party API Integrations:** Step-by-step implementation of real-world external services, including PayPal payments and Brevo transactional emails.

---

## ✨ Current Features
- [x] **Add, update, and remove items:** Full item‑level control inside the basket.
- [x] **Checkout via PayPal:** Secure payment processing simulation via PayPal sandbox environment.
- [x] **Order confirmation emails:** Transactional emails via Brevo.
- [x] **Order history and receipts:** Users can view past purchases. 
- [x] **Product catalogue maintenance:** Admin‑level tools for creating, editing and managing products, prices, descriptions and order fulfilment.
- [x] **Rich product catalogue modelling**
- [x] **JSON based catalogue seeding**
- [x] **Reusable product card components**
- [x] **Order status tracking**

---

## Roadmap

Planned enhancements include:

* **Product search**
* **Product filtering**
* **Pagination**
* **ASP.NET Identity**
* **Google Login**
* **Customer accounts**

---

## Companion Book

The original version of Storefront was developed as the companion project for:

**Building Your First Shopping Basket: A Friendly Guide to C# and Razor Pages**

👉 **[Get the Building Your First Shopping Basket eBook on Amazon](https://amazon.com/dp/B0HFYXBFJ2)**

The `chapter-15` tag represents the final version of the application as it appeared in the book.

---

## 📂 Chapter-by-Chapter Code Snapshots

If you are following along with the book, each chapter corresponds to a working code snapshot. If you get stuck on a bug or typo, diff your code against that chapter's snapshot:

| Chapter | Topic / Feature Implemented | Tag Link |
| :--- | :--- | :--- |
| **Chapter&nbsp;1** | Preparing Your Environment and Creating the Storefront Project | `chapter‑1` |
| **Chapter&nbsp;2** | Building the Shopping Basket | `chapter‑2` |
| **Chapter&nbsp;3** | Adding Products to the Basket | `chapter‑3` |
| **Chapter&nbsp;4** | Setting Up PayPal for Your Storefront | `chapter‑4` |
| **Chapter&nbsp;5** | Personalizing Your App: Logos, Colours and Branding | `chapter‑5` |
| **Chapter&nbsp;6** | Setting Up a Product Database with SQLite | `chapter‑6` |
| **Chapter&nbsp;7** | Scaffolding the Admin Pages | `chapter‑7` |
| **Chapter&nbsp;8** | Enhancing the Admin Pages with Validation | `chapter‑8` |
| **Chapter&nbsp;9** | Securing the Admin Pages | `chapter‑9` |
| **Chapter&nbsp;10** | Add the Order Confirmation Page | `chapter‑10` |
| **Chapter&nbsp;11** | Set Up the Confirmation Email | `chapter‑11` |
| **Chapter&nbsp;12** | Viewing Order History | `chapter‑12` |
| **Chapter&nbsp;13** | Capturing Customer Shipping Information | `chapter‑13` |
| **Chapter&nbsp;14** | Build the Admin Orders Page | `chapter‑14` |
| **Chapter&nbsp;15** | Deploying Your Storefront | `chapter‑15` |

**Note:** The chapter‑15 tag contains the exact final code snapshot used in the book. When you clone the repository or check out the main branch, you’ll get the same final code plus additional documentation, UI screenshots, and ongoing improvements not included in the book.

---

## 🔧 Prerequisites

* **.NET SDK 9.0.1xx**
* **SQLite**
  
---

## 🚀 Quick Start

### Installation

**Clone the repository**

   ```bash
   git clone https://github.com/Schafline/Storefront.git
   cd Storefront
   ```

**AppSettings Config**
   ```bash
   {
      "ConnectionStrings": {
         "ShopDbConnection": "Data Source=shop.db"
      }
   }
   ```

**Run the App**

   ```bash
   dotnet restore
   ```

   ```bash
   dotnet run
   ```
The SQLite database will be created automatically on first run.

## Optional Integrations

Storefront supports optional integrations with:

* PayPal Sandbox
* Brevo

Required user secrets:

```bash
dotnet user-secrets set "PayPal:SandboxClientId" "YOUR_SANDBOX_CLIENT_ID"

dotnet user-secrets set "Email:ApiKey" "YOUR_BREVO_API_KEY"
```
AppSettings:
```JSON
  "Email": {
    "FromName": "YOUR_STOREFRONT_NAME",
    "From": "YOUR_FROM_ADDRESS"
  }
```

---


