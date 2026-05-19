# CMS Dashboard Frontend

Frontend dashboard application built using Vue.js to consume Laravel REST API backend.
This project demonstrates frontend integration with REST APIs, authentication flow, CRUD operations, route protection, and admin dashboard layout implementation.

---

# Tech Stack

## Frontend

* Vue.js 3
* Vue Router
* Axios
* JavaScript

## Backend API

* Laravel REST API
* Laravel Sanctum Authentication

---

# Features

## Authentication

* Login
* Logout
* Protected routes
* Token-based authentication

## Dashboard

* Admin dashboard layout
* Sidebar navigation
* Navbar navigation

## Category Management

* Create category
* Update category
* Delete category
* Search category
* Empty state handling

## Post Management

* Create post
* Update post
* Delete post
* Search post
* Pagination
* Post detail modal
* Empty state handling

## UI Features

* Loading state
* Success notification
* Error notification
* Form reset / clear

---

# Project Structure

```txt
src/
 ├── components/
 │    ├── MainLayout.vue
 │    ├── Navbar.vue
 │    ├── Sidebar.vue
 │    └── Toast.vue
 │
 ├── router/
 │    └── index.js
 │
 ├── services/
 │    └── api.js
 │
 ├── views/
 │    ├── LoginView.vue
 │    ├── DashboardView.vue
 │    ├── CategoryView.vue
 │    └── PostView.vue
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/hadisubhana/cms-dashboard-frontend.git
```

## Go To Project Folder

```bash
cd cms-dashboard-frontend
```

## Install Dependencies

```bash
npm install
```

## Run Development Server

```bash
npm run dev
```

---

# Environment Setup

Update API base URL inside:

```txt
src/services/api.js
```

Example:

```javascript
baseURL: 'http://127.0.0.1:8000/api'
```

---

# Authentication Flow

1. User login
2. API returns Sanctum token
3. Token stored in localStorage
4. Protected routes require authentication
5. Logout removes token

---

# API Integration

This frontend consumes Laravel REST API endpoints for:

* Authentication
* Categories CRUD
* Posts CRUD

---

# Screenshots

## Login Page

![alt text](<docs/Screenshot 2026-05-19 124228.png>)

## Dashboard

![alt text](<docs/Screenshot 2026-05-19 124433.png>)

## Categories Page

![alt text](<docs/Screenshot 2026-05-19 124842.png>)

## Posts Page

![alt text](<docs/Screenshot 2026-05-19 124630.png>)

## Post Detail Modal

![alt text](<docs/Screenshot 2026-05-19 124709.png>)

---

# Project Goals

This project was created to improve and demonstrate:

* Vue.js frontend development
* REST API integration
* Authentication handling
* CRUD application development
* Frontend state management
* Dashboard UI implementation

---

# Author

Hadi Subhana Malik

GitHub:
https://github.com/hadisubhana
