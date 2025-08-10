#  Website Architecture - MERN eCommerce Project

##  Tech Stack
| Layer         | Technology        |
|---------------|-------------------|
| Frontend      | React.js + Bootstrap |
| Backend       | Node.js + Express.js |
| Database      | MongoDB (via Mongoose) |
| Communication | REST API + Axios |
| Storage       | localStorage (for cart, wishlist, orders)

##  Folder Structure
```
ecommerce-mern/
├── backend/                   # Node.js + Express API
│   ├── models/                # Mongoose models
│   ├── routes/                # Express route handlers
│   ├── controllers/           # Logic for products, cart, orders
│   ├── server.js              # Entry point to the backend
│   └── config/                # DB connection setup
├── frontend/                  # React.js frontend
│   ├── src/
│   │   ├── components/        # Reusable components (Navbar, Footer, ProductCard)
│   │   ├── pages/             # Main page views (Home, Cart, ProductDetails, Admin, Orders, Wishlist)
│   │   ├── App.js             # Routes setup
│   │   ├── index.js           # Entry point
├── .env                       # Environment variables (PORT, DB_URI)
└── package.json               # Project metadata
```

##  Frontend (React)

### Pages
- `Home.js` – Product listing, search, slideshow, wishlist toggle
- `ProductDetails.js` – Detailed view, stock badge, wishlist, add-to-cart
- `Cart.js` – View, edit, remove items; quantity change
- `Payment.js` – Payment methods and clear cart
- `Orders.js` – View previous orders with status
- `Admin.js` – Add/Edit/Delete products
- `Wishlist.js` – Saved products page

### Components
- `Navbar.js` – Navigation + links to cart, orders, wishlist
- `ProductCard.js` – Each product preview
- `BackToTop.js` – Scroll to top button
- `Footer.js` – Footer with contact, products, social links

##  Backend (Express + MongoDB)

### Routes
- `/api/products` – Get, Add, Edit, Delete products
- `/api/orders` – Submit and view orders

### Controllers
- Logic for handling product CRUD and order submissions

### Models
- `Product` – name, price, description, image, etc.
- `Order` – items[], date, total, status

##  State Management
- **Cart** – Stored in localStorage and synced with UI
- **Wishlist** – Stored in localStorage and used across pages
- **Orders** – Stored in DB and shown in Orders page

##  Responsive Design
- Bootstrap grid system
- Mobile-friendly
- Slideshow carousel on homepage
- Buttons and forms styled with Bootstrap

