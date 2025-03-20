# Project Code Base Documentation

This document provides an overview of the repository’s structure and the purpose of major files and folders. Use this as a guide to navigate and understand the various parts of the project.

---

## Overview

The repository contains two main projects:

- **client-menu:** A lightweight React application focused on menu display and ordering.
- **website:** The primary web application that includes a full-featured front end, backend server, and extensive support for analytics, authentication, and menu management.

For a complete directory layout, refer to the [`project_structure.txt`]() file.

---

## Resource Library

The project makes use of several key libraries and services:

- **React:** For building user interfaces.
- **CSS & Tailwind:** For styling the application.
- **AWS & Cognito:** For cloud services and user authentication.
- **Recharts:** For rendering analytics and performance charts.

---

## Directory Structure

At the top level, the repository is organized as follows:



Each subproject has its own configuration files (e.g., `package.json`, `tailwind.config.js`, etc.) and public assets.

---

## Client-Menu

This folder contains a React application tailored to menu-related functionality. Key elements include:

- **src/App.js & App.css:** Main application entry and styling.
- **Pages:**  
  - **LiveMenuPage.jsx:** Displays the live menu.
  - **OrderPage.jsx:** Handles order placement.
- **Components:**  
  - **Navbar.jsx:** Provides navigation across pages.

Additional configuration and styling files (like `tailwind.config.js` and `postcss.config.js`) are also included.

---

## Website

The **website** folder is the core of the project and is organized as follows:

### Public & Build

- **public:** Contains static assets (HTML, icons, manifest, etc.) and a JSON file for archived sales data.
- **build:** The production build output, including minified JavaScript, CSS, and asset-manifest.

### Source Code (src)

#### Main Files
- **App.js:** Defines the application’s main structure and routing.
- **aws-config.js:** Contains configuration for AWS and Cognito services.

#### Pages

The application’s pages are located in `src/Pages` and include:

- **AnalyticsPage.jsx:** Displays analytics insights with charts (powered by Recharts).
- **ArchivePage.jsx:** Archives past menus and historical sales data.
- **HomePage.jsx:** The landing page.
- **OrdersPage.jsx:** Displays order information.

##### Menus Subdirectory
- **DishLibraryPage.jsx:** Displays a library of dishes for selection.
- **LiveMenuPage.jsx:** Shows the current live menu.
- **MenuCreationPage.jsx:** Provides an interface for creating new menus.
- **MenuIndex.jsx:** Index page for menu management.
- **MenuPage.jsx:** Detailed view of an individual menu.
- **MyMenusPage.jsx:** Displays menus owned by the user.

##### UserAuth Subdirectory
- **ConfirmSignUp.jsx:** User confirmation screen after sign-up.
- **SignIn.jsx & SignUp.jsx:** Authentication pages.

---

## Backend

Inside `src/backend`, the following files handle server-side operations:

- **server.js:** Launches the backend server.
- **aiInsights.js:** Processes sales data to offer AI-driven insights.
- **uploads/**: Contains uploaded files (e.g., images or data blobs) used by the backend.

---

## Classes

- **dish.js & menu.js (in src/classes):** Define the data models for dishes and menus.

---

## Components

The `src/components` directory is organized into subfolders based on functionality:

#### Analytics  
- **Charts, WeatherPerformanceChart.jsx, processSalesData.js, processSalesData.test.js, sales_data.json:** These support data processing and chart display.

#### Calendar  
- **calendardisplay.html & calendardisplay.jsx:** For calendar views.

#### Common  
- **DeleteButtonWithConfirmation.jsx:** Adds delete button with user confirmation.
- **FormInput.jsx:** Standardized form input field.
- **InfoBox.jsx:** Generic information display box.

#### Dishes  
- **AddDishPopup.jsx:** Allows users to add new dishes.
- **DishBox.jsx:** Displays dish details.
- **DishCard.jsx:** Card view for dish items.
- **DishForm.jsx:** Form for creating or editing dishes.
- **EditDishPopup.jsx:** Popup to edit dish details.
- **SelectableDishList.jsx:** Allows dish selection for menu creation.

#### Menus  
- **DishSelectionPopup.jsx:** Popup for selecting dishes to add to a menu.
- **GeneratedMenu.jsx:** Shows generated menu based on user input.
- **MenuCard.jsx:** Displays a single menu card.
- **MenuForm.jsx:** Form for creating or editing a menu.
- **MenuNav.jsx:** Navigation related to menu management.
- **UploadMenuPopup.jsx:** Allows uploading of menus from files.

#### Other Components  
- **Navbar.jsx:** Top navigation bar.
- **QRCodeComponent.jsx:** Generates QR codes linking to live menus.

#### Legacy Code  
- **OldPageVersions/**: Contains older versions of some pages for reference.

---

## Constants, Context, and Hooks

- **Constants (`src/constants`):**  
  - Files like `names.js` and `websites.js` provide project-specific constants.
- **Context (`src/context`):**  
  - **AuthContext.js:** Manages user authentication state.
- **Hooks (`src/hooks`):**  
  - **useDishes.js:** Retrieves dish data.
  - **useMenus.js:** Provides full menu management capabilities (fetching, updating, deleting, setting live, etc.).

---

## Services

- **dishService.js & menuService.js (in src/services):**  
  - Handle CRUD operations for dishes and menus against the database.

---

## Utils

- **auth.js:** Contains AWS Cognito user authentication logic.
- **menuHelpers.js:** Offers helper functions to filter and categorize menus.

---

## AWS Configuration & Styling

- **AWS & Cognito:**  
  - Configurations are managed in `aws-config.js` located both in `client-menu/src` and `website/src`.
- **Styling:**  
  - CSS files are managed in dedicated folders (e.g., `src/CSS` in website and `src/App.css`/`index.css` in client-menu).
  - Tailwind is set up via `tailwind.config.js` and `postcss.config.js` in both projects.

---

## Summary

This wiki page outlines the overall architecture of the repository. The code base is separated into two main projects with distinct responsibilities: one for quick menu interactions (client-menu) and one for the full-scale website with robust backend and frontend features (website). The clear segmentation into pages, components, services, hooks, and utilities ensures that the project is modular, scalable, and maintainable.

For further details, developers should refer to the individual README files within each subdirectory and review the inline documentation within the source files.

*This documentation was generated based on the latest directory structure found in [`project_structure.txt`]().*


