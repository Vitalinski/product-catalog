# 🛍️ Product Catalog

## 📖 Overview
**Product Catalog** is a modern web application built with **Nuxt 4**, designed to provide a smooth and efficient browsing experience for users exploring a collection of products.

The application focuses on usability, performance, and responsive design across desktop and mobile devices.

---

## 🚀 Key Features

### 📦 Product Listing with Pagination
The main page displays a catalog of products organized using pagination.

Users can easily navigate between pages using a paginator located below the product list, ensuring optimal performance and a clean UI even with large datasets.

---

### 🔍 Advanced Filtering System
The application includes a powerful and flexible filtering system that allows users to refine product results based on multiple criteria:

- **Search by:**
  - Name  
  - Manufacturer  
  - Description  

- **Category filter**
- **Manufacturer filter**

- **Price range filter:**
  - Minimum price  
  - Maximum price  

All filters work **in combination**, allowing users to create precise queries and quickly find relevant products.

---

### ⚡ Smart Search Optimization (Debounce)
To improve performance and user experience, the application uses a **debounce mechanism** for:

- Text search inputs  
- Price range filtering  

This prevents excessive filtering requests and ensures that updates occur only after the user pauses input.

---

### ❌ No Results Handling
If the selected filters return no matching products, the user will see the message:

> **"No products found. Try changing the filters."**

Once filters are adjusted or cleared, the product list updates accordingly.

---

### 🧹 Clear All Filters (Desktop)
On desktop devices, users have access to a **“Clear all”** button, which instantly resets all applied filters and restores the full product list.

---

## 📱 Responsive Design

### 💻 Desktop Experience
- Full filter panel always visible  
- “Clear all” button available  
- Standard pagination layout  

### 📲 Mobile Experience
The application is fully optimized for mobile devices:

- Filters are placed at the top inside a **collapsed accordion**  
- Users can expand the accordion to access all filtering options  
- The **“Clear all” button is not available** on mobile  
- Pagination layout is adapted for smaller screens  

All core functionality remains consistent with the desktop version.

---

## ⚠️ Error Handling (404 Page)
The project includes a custom **404 page** to handle invalid routes.

If a user navigates to a non-existent page, they are presented with a clear and user-friendly interface, allowing them to safely return to the product catalog.

---

## 🧾 Summary
The **Product Catalog** project demonstrates a clean, scalable, and user-focused approach to building modern web applications with **Nuxt 4**.

It combines efficient data handling, intuitive filtering, and responsive design to deliver a seamless browsing experience across all devices.
