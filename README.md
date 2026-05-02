# E-Commerce Frontend Application

A responsive e-commerce frontend application built with React.js, featuring product browsing, search, filtering, sorting, and cart management.

## Features

### Core Functionality
- **Responsive Design**: Mobile-first design that adapts to desktop and mobile screens
- **Product Listing**: Fetches products from Fake Store API and displays them in a responsive grid
- **Search & Filter**: Real-time search by product title with category filtering
- **Sorting**: Sort products by price (low to high, high to low) and title (A-Z, Z-A)
- **Shopping Cart**: Add/remove items, quantity management, persistent cart using localStorage
- **Mini Cart**: Dropdown cart with quick access to cart summary
- **Full Cart Page**: Detailed cart view with order summary and checkout

### Technical Features
- **React 19** with functional components
- **React Router** for navigation
- **Tailwind CSS** for styling
- **Context API** for state management
- **Axios** for API calls
- **Local Storage** for cart persistence
- **ESLint** for code quality

## Project Structure

```
src/
├── components/
│   ├── Header.jsx          # Navigation header with cart icon
│   ├── Footer.jsx          # Site footer
│   ├── MiniCart.jsx        # Dropdown cart component
│   └── ProductCard.jsx     # Individual product display
├── contexts/
│   └── CartContext.jsx     # Global state management
├── pages/
│   ├── Products.jsx        # Product listing with search/filter
│   └── Cart.jsx           # Full cart page
├── Home/
│   └── index.jsx          # Home page with hero and featured products
├── App.jsx                # Main app component with routing
├── main.jsx               # App entry point
└── index.css              # Global styles with Tailwind
```

## Setup Instructions

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd e-commerce-frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open [http://localhost:5174](http://localhost:5174) in your browser

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

### Linting

```bash
npm run lint
```

## API Integration

The application uses the [Fake Store API](https://fakestoreapi.com/) for product data:

- **Products Endpoint**: `https://fakestoreapi.com/products`
- **Categories**: Automatically extracted from product data

## State Management

Uses React Context API with useReducer for:
- Product data management
- Cart state (add, remove, update quantities)
- Search, filter, and sort state
- Loading and error states

Cart data is automatically persisted to localStorage.

## Responsive Design

- **Mobile**: Single column layout, collapsible navigation
- **Tablet**: 2-column grid for products
- **Desktop**: 4-column grid, full navigation

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Assumptions Made

1. **API Reliability**: Assumes Fake Store API is available and returns consistent data structure
2. **Image Loading**: Product images are assumed to load successfully
3. **Cart Persistence**: Uses localStorage which may not work in private browsing mode
4. **Shipping**: Simple flat rate shipping ($9.99) with free shipping over $50
5. **Checkout**: Mock checkout process (button doesn't process payment)

## Future Enhancements

- [ ] User authentication
- [ ] Product details page
- [ ] Wishlist functionality
- [ ] Order history
- [ ] Payment integration
- [ ] Dark mode toggle
- [ ] Product reviews
- [ ] Infinite scroll for products

## Technologies Used

- **Frontend Framework**: React 19
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Routing**: React Router DOM
- **HTTP Client**: Axios
- **State Management**: Context API + useReducer
- **Code Quality**: ESLint

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## License

This project is for educational purposes and is not licensed for commercial use.
