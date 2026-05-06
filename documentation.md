The system is designed to handle the end-to-end user journey—from product discovery and secure authentication to real-time inventory management and payment processing.

1. Technical Stack
The application is built on a unified JavaScript environment to ensure high performance and developer efficiency.

Frontend: React.js with Redux Toolkit for centralized state management.

Backend: Node.js and Express.js handling RESTful API architecture.

Database: MongoDB (NoSQL) for flexible product and user data modeling.

Authentication: JWT (JSON Web Tokens) with HTTP-only cookies for secure session handling.

Styling: Tailwind CSS for responsive, mobile-first UI components.

2. System Architecture
Frontend (Client Side)
Component-Based UI: Modular React components for reusable interfaces (Cards, Modals, Navbars).

State Management: Redux manages the global state for the shopping cart, user authentication, and product filters.

Client-Side Routing: Managed via React Router to enable seamless navigation without page reloads.

Backend (Server Side)
REST API: Structured endpoints for CRUD operations on products, users, and orders.

Middleware: Custom middleware for error handling, request validation, and protected route authorization.

Database Integration: Mongoose ODM used for data validation and schema definition.

3. Key Features
User Management
Secure Signup/Login with encrypted passwords using Bcrypt.js.

User profiles containing order history and saved shipping addresses.

Product & Search Engine
Dynamic product catalog with filtering (category, price range, ratings).

Advanced search functionality using backend regex for partial matching.

Cart & Checkout Workflow
Persistent Cart: Cart data is synchronized across sessions for logged-in users.

Payment Integration: Fully integrated with Stripe or Razorpay for secure, PCI-compliant transactions.

Admin Dashboard
Product Management: Interface to add, update, or delete products.

Order Tracking: Ability to view all customer orders and update delivery status (e.g., Pending to Shipped).

User Oversight: View registered users and manage administrative permissions.

4. Third-Party Integrations
Cloudinary: Cloud-based storage for high-quality product images.

Nodemailer: Automated email triggers for order confirmations and password resets.

Socket.io: Real-time updates for administrative alerts and inventory stock warnings.

5. Installation & Deployment
Prerequisites
Node.js (v16.x or higher)

MongoDB Atlas account or local MongoDB instance

Configuration
Clone Repository: git clone [repository-link]

Environment Variables: Create a .env file in the root directory:

MONGO_URI: Your MongoDB connection string.

JWT_SECRET: A secure string for token signing.

PAYMENT_GATEWAY_KEY: API keys for Stripe/Razorpay.

Dependency Installation:

Root directory: npm install

Client directory: cd client && npm install

Execution: Run npm run dev to launch the concurrent development server for both frontend and backend.

6. Security Protocols
CORS Configuration: Restricts API access to authorized domains only.


7.Payment integration 
The payment integration was integrated with the help of  paypal 

