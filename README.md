# Tradium

> **A Full-Stack MERN Stock Trading & Investment Platform.**

**Tradium** is a modern full-stack MERN stock trading and investment platform inspired by online brokerage applications. It combines a responsive public-facing website with an interactive React trading dashboard for managing watchlists, holdings, positions, and orders.

The platform uses **React.js, Node.js, Express.js, MongoDB, Material UI, Chart.js, and Axios** to provide a complete frontend-to-backend application experience.

> **Note:** Tradium is a mock trading and investment platform created for learning and demonstration purposes. It does not execute real financial transactions or provide financial advice.

---

## Features

- **Public Marketing Website**: Responsive landing pages showcasing products, pricing, awards, support, and user-focused information.

- **Interactive Watchlist**: Track mock stock prices with dynamic search, stock information, and buy/sell actions.

- **Holdings Management**: View portfolio holdings including quantities, average cost, current value, profit/loss, and daily changes.

- **Positions Tracking**: Display current trading positions and related portfolio information through the dashboard.

- **Dynamic Data Visualization**: Chart.js doughnut and bar charts visualize portfolio allocation and holdings data.

- **Order Management**: Backend REST APIs support buy and sell order requests that are stored in MongoDB.

- **Responsive Dashboard**: React-based dashboard designed to provide a clean trading experience across different screen sizes.

- **Component-Based UI**: Reusable React components are used throughout the dashboard and marketing frontend.

- **REST API Integration**: Axios connects the React applications with the Node.js and Express backend.

---

## Tech Stack

### Frontend

- **React.js** — Component-based UI development
- **React Router DOM** — Client-side routing
- **Material UI** — Dashboard components and interface elements
- **Emotion** — Styling support for Material UI
- **Chart.js** — Data visualization
- **React-Chartjs-2** — Chart.js integration with React
- **HTML5**
- **CSS3**
- **Axios** — HTTP requests and API communication

### Backend

- **Node.js** — JavaScript runtime
- **Express.js** — REST API and server-side application
- **MongoDB Atlas** — Database
- **Mongoose** — MongoDB object modeling

### Development Tools

- **Git**
- **GitHub**
- **Nodemon**
- **VS Code**

---

## Project Structure

```text
Tradium/
├── backend/                  # Node.js / Express backend
│   ├── model/                # Mongoose models
│   │   ├── Holdings.js
│   │   ├── Orders.js
│   │   └── Positions.js
│   ├── schemas/              # Database schema definitions
│   ├── .env.example          # Environment variable template
│   ├── index.js              # Backend entry point and REST APIs
│   └── package.json          # Backend dependencies
│
├── dashboard/                # React trading dashboard
│   ├── public/               # Dashboard public assets
│   ├── src/
│   │   ├── components/       # Holdings, Positions, Watchlist, etc.
│   │   ├── data/             # Mock financial datasets
│   │   ├── index.css         # Dashboard styling
│   │   └── index.js          # React entry point
│   └── package.json          # Dashboard dependencies
│
├── frontend/                 # React marketing website
│   ├── public/               # Public assets and media
│   ├── src/
│   │   ├── landing_page/     # Home, About, Support, etc.
│   │   ├── test/             # Testing scripts
│   │   ├── index.css         # Marketing website styling
│   │   └── index.js          # React entry point
│   └── package.json          # Frontend dependencies
│
├── .gitignore                # Git ignore configuration
├── CHANGELOG.md              # Project history
├── CODE_OF_CONDUCT.md        # Code of conduct
├── CONTRIBUTING.md           # Contribution guidelines
├── LICENSE                   # MIT License
└── README.md                 # Project documentation
