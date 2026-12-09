# Fast React Pizza

A modern pizza ordering application built with React, Redux Toolkit, React Router, and Tailwind CSS. Browse the pizza menu, customize your cart, place orders, and track delivery progress through a simple and responsive interface.

## Features

### Pizza Menu
- Fetches available pizzas from an external restaurant API.
- Displays pizza details and availability.
- Shows sold-out pizzas.
- Uses React Router loaders to fetch menu data.

### 🛒 Shopping Cart
- Add pizzas to the cart.
- Increase or decrease item quantities.
- Remove individual items.
- View total item quantity and cart price.
- Clear the entire cart.
- Automatically calculates item totals as quantities change.

### User Information
- Enter a username to personalize the ordering experience.
- Stores user information using Redux Toolkit.
- Uses browser geolocation to retrieve the customer's coordinates.
- Converts coordinates into a readable address using reverse geocoding.
- Allows customers to review and edit their delivery address.

### Order Management
- Place orders with customer name, phone number, and delivery address.
- Validate phone numbers before submitting orders.
- Optionally request priority delivery for an additional 20% charge.
- Submit orders to the restaurant API.
- Receive a unique order ID after successful order placement.

### Order Tracking
- Look up an existing order using its order ID.
- View order status and estimated delivery time.
- See ordered pizzas and their quantities.
- View order pricing and priority charges.
- Upgrade an existing order to priority delivery.

## Tech Stack

| Technology | Purpose |
|---|---|
| React 19 | Building the user interface |
| React DOM | Rendering React components |
| Redux Toolkit | Global state management |
| React Redux | Connecting React components to Redux |
| React Router DOM 7 | Client-side routing, loaders and actions |
| Tailwind CSS 4 | Responsive styling |
| Vite | Development server and build tooling |
| ESLint | Code quality and linting |
| Restaurant API | Menu and order management |
| Geolocation API | Retrieving customer coordinates |
| Reverse Geocoding API | Converting coordinates into an address |

## Application Architecture

The application follows a feature-based folder structure, separating business functionality, shared UI components, services, and utility functions.

### State Management

Redux Toolkit manages the application's global state through two slices:

**1. Cart Slice (`cartSlice.js`)**

Manages shopping cart operations:
- `addItem`
- `deleteItem`
- `increaseItemQuantity`
- `decreaseItemQuantity`
- `clearCart`

It also provides selectors for retrieving cart items, total quantity, total price, and the quantity of an individual pizza.

**2. User Slice (`userSlice.js`)**

Manages customer information:
- Username
- Geolocation coordinates
- Delivery address
- Address retrieval status
- Address retrieval errors

It uses Redux Toolkit's `createAsyncThunk` to handle asynchronous address retrieval.

### Routing

React Router manages application navigation using `createBrowserRouter` and `RouterProvider`.

| Route | Description |
|---|---|
| `/` | Home page |
| `/menu` | Browse available pizzas |
| `/cart` | View and manage shopping cart |
| `/order/new` | Create a new order |
| `/order/:orderId` | View and track an existing order |

The application also uses:
- **Loaders** to retrieve menu and order information before rendering routes.
- **Actions** to handle order creation and order updates.
- **useFetcher** to submit requests without navigating away from the current page.
- **Error elements** to handle route-level errors.

### API Integration

API requests are separated into service modules.

**Restaurant API (`apiRestaurant.js`)**

Communicates with the pizza restaurant backend to:
- Retrieve the pizza menu.
- Retrieve order details.
- Create new orders.
- Update existing orders.

**Geocoding API (`apiGeocoding.js`)**

Handles reverse geocoding to convert the customer's current geographical coordinates into a readable delivery address.


## External Services

The application depends on external services for its core functionality:

- **Restaurant API:** Retrieves pizza menu information and manages customer orders.
- **Browser Geolocation API:** Retrieves the customer's current location (with browser permission).
- **Reverse Geocoding API:** Converts geographical coordinates into a readable address.

Internet connectivity is required for API-dependent features.

## Key Concepts Demonstrated

This project demonstrates practical use of modern React development concepts:

1. React functional components and hooks.
2. Feature-based project organization.
3. Global state management with Redux Toolkit.
4. Redux slices, reducers, actions, and selectors.
5. Asynchronous state management with `createAsyncThunk`.
6. React Router data loading and form actions.
7. Declarative routing and nested layouts.
8. Form submission and validation.
9. API integration using Fetch and async/await.
10. Browser geolocation and reverse geocoding.
11. Reusable UI components.
12. Responsive UI development with Tailwind CSS.

---

**Built with React, Redux Toolkit, React Router, and Tailwind CSS.**