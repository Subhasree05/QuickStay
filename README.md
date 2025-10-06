# 🏨 Hotel Booking Website

A modern hotel booking platform built with **React**. This web application allows users to browse and book hotel rooms, and provides hotel owners with a dedicated dashboard to manage their listings.

## 🚀 Features

- 🔐 **Authentication** with [Clerk.dev](https://clerk.dev)
- 🏨 **Room Listings** – Browse available rooms
- 📝 **Owner Dashboard** – Add and manage room listings at `/owner`
- 📱 Responsive design
- ⚛️ Built using modern **React** with component-based architecture

## 🖼️ Screens Overview

### 👤 Authentication
- **Clerk Login/Signup Integration**
- Secure routes for owners and users
- Seamless session management

### 🧑‍💼 Owner Dashboard (`/owner`)
- Add new room with details (e.g., price, description, images)
- List all rooms added by the owner
- Edit/Delete room entries 

---

## 🛠️ Tech Stack

- **Frontend:** React, JSX, CSS Modules / TailwindCSS 
- **Authentication:** Clerk
- **Routing:** React Router
- **State Management:** useState, useEffect (or Context API if used)
- **Backend:** (Add if applicable – Firebase, Express.js, etc.)

---

## 🔧 Getting Started

### Prerequisites

- Node.js 
- npm 
- Clerk account & API keys

### Installation

```bash
# Clone the repository
git clone https://github.com/Subhasree05/QuickStay
cd client

# Install dependencies
npm install
# or
yarn install
````

### Set up Clerk

1. Create a project on [Clerk.dev](https://clerk.dev)
2. Get your **Clerk Publishable Key** and **Frontend API**
3. Create a `.env` file in the root directory:

```env
REACT_APP_CLERK_PUBLISHABLE_KEY=your-clerk-publishable-key
REACT_APP_CLERK_FRONTEND_API=your-clerk-frontend-api
```


### Run the App

```bash
npm run dev

```

---



---

## ✅ To Do / Roadmap

* [ ] Add room booking functionality
* [ ] Integrate payments (Stripe/PayPal)
* [ ] Add image upload (e.g., Cloudinary or Firebase)
* [ ] Role-based routing (admin, owner, user)
* [ ] Booking history page for users

---

## 📜 License

MIT License. Feel free to use and adapt this project for your own use.

---

## 🙌 Acknowledgements

* [Clerk](https://clerk.dev) for seamless authentication
* [React](https://reactjs.org) for powering the UI
* [React Router](https://reactrouter.com) for routing





