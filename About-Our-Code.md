# Resource Library
React
CSS, Tailwind
AWS
Cognito
Recharts

# Backend
Server.js - Server

aiInsights.js - Offers AI insights based on sales data.

# Frontend
## Classes
Dish.js & Menu.js - These files have the dish and menu classes respectively that populate the core features of our product.

## Components
AddDishPopup.jsx - allows users to add new dishes to DynamoDB

AiAssistantBox.jsx - Offers AI insights

DeleteButtonWithConfirmation.jsx - Adds delete button with user confirmation

DishBox.jsx - used to display information about a dish, including its name, description, price, and ingredients

DishList.jsx - Lists dishes from the DynamoDB table

FormInput.jsx - Support menu features

GeneratedMenu.jsx - Shows generated menu

LiveDishBox.jsx - Shows live dishes on live menu

LiveDishList.jsx - Shows live dishes on live menu

Navbar.jsx - Load the navigation bar at the top of the page

NewDishButton.jsx - Allows users to add new dishes

QRCodeComponent.jsx - Populates the QR code connecting to the live menu for customers

SelectableDishList.jsx - Allows users to select dishes in their menu creation

UploadMenuPopup.jsx - Allows users to upload menus

### Analytics
Charts - Populate the analytics page with charts from Recharts

processSalesData.js - Prepares sales data for analytics page

processSalesData.test.js - Tests the processSalesData functions

sales_data.json - The test sales data

### Menus
DishSelectionPopup.jsx - allow users to select dishes from a list of existing dishes

MenuBox.jsx - display a menu item with options to view, set as live, or delete it

MenuList.jsx - show list of menus

NewMenuButton.jsx - add a new button


## Hooks
useDishes.js - Gets dishes from table

useFetchMenu.js - Gets menus from table

useMenus.js - allows users to manage menus for a restaurant, including fetching menus, setting a menu as live, updating menus, deleting menus, and adding dishes to the live men

## Pages
AnalyticsPage.jsx - holds the Analytics insights

ArchivePage.jsx - Stores past menus by date

ConfirmSignUp.jsx - Confirmation sign-up page

DishesPage.jsx - Dishes page

HomePage.jsx - Landing page

MenusPage.jsx - Menus page

OrdersPage.jsx - stores orders

SignIn.jsx - sign in screen

SignUp.jsx - sign up screen

## Services
dishService.js - handles operations related to dishes in a database, specifically fetch, delete, modify, and add

menuService.js - handles operations related to menus in a database, specifically fetch, delete, modify, set live, and create

## Utils
auth.js - Cognito user authentication
menuHelpers.js - allows for filtering and categorizing of menus


aws-config.js - Configures AWS and Cognito

App.js - defines the main application structure for a web application using React and React Router. It sets up routing for different pages and includes authentication checks to protect certain routes.
