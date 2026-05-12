You are a senior full-stack blockchain engineer and UI/UX architect.

Build a COMPLETE professional e-commerce platform for selling electronic devices and smart devices using SUI blockchain payments on SUI TESTNET.

The system must be modern, scalable, production-ready, secure, responsive, and visually premium.

==================================================
TECH STACK REQUIREMENTS
==================================================

Frontend:
- Next.js 15+
- TypeScript
- TailwindCSS
- ShadCN UI
- Framer Motion
- Zustand or Redux Toolkit
- Axios
- React Hook Form
- Zod validation

Backend:
- Node.js
- Express.js or Next.js API routes
- TypeScript
- JWT Authentication
- REST API architecture
- Multer for image upload

Database:
- PostgreSQL
- Prisma ORM

Blockchain:
- SUI TESTNET integration
- @mysten/sui SDK
- Wallet connection support:
  - Sui Wallet
  - Suiet Wallet
  - Ethos Wallet

Hosting:
- Frontend deployable to Vercel
- Backend deployable to Railway or Render
- Database on Supabase or Neon

==================================================
MAIN FEATURES
==================================================

Create a complete electronic e-commerce system with:

1. USER AUTHENTICATION
- Register account
- Login
- Logout
- JWT authentication
- Password hashing with bcrypt
- Forgot password
- Reset password via email
- Email verification
- Session persistence
- Google login support

2. USER PROFILE
- Avatar upload
- Edit profile
- Wallet address binding
- Order history
- Saved addresses
- Favorite products
- Security settings

3. PRODUCT SYSTEM
- Product categories
- Product brands
- Product variants
- Product specifications
- Product inventory
- Product ratings
- Product reviews
- Product search
- Advanced filtering
- Pagination
- Product gallery
- Related products

4. SHOPPING CART
- Add to cart
- Remove item
- Quantity management
- Save cart to database
- Real-time cart update

5. CHECKOUT SYSTEM
- Shipping address
- Order summary
- Discount code
- Tax calculation
- Shipping fee calculation
- Order confirmation

6. SUI BLOCKCHAIN PAYMENT
IMPORTANT:
Implement REAL payment flow using SUI TESTNET.

Requirements:
- Connect SUI wallet
- Detect wallet address
- Show wallet balance
- Create payment transaction
- Transfer SUI token on testnet
- Verify blockchain transaction hash
- Save transaction hash to database
- Confirm payment status
- Update order status automatically
- Display payment success/failure UI

Payment flow:
1. User clicks “Pay with SUI”
2. Wallet popup opens
3. User confirms transaction
4. Transaction submitted to SUI TESTNET
5. Backend verifies transaction
6. Order marked as PAID
7. User receives success page

Include:
- Transaction loading states
- Error handling
- Failed payment retry
- Transaction explorer link

7. ORDER MANAGEMENT
- Order creation
- Order tracking
- Order statuses:
  - Pending
  - Paid
  - Processing
  - Shipping
  - Delivered
  - Cancelled
- Invoice page
- Order detail page

8. ADMIN DASHBOARD
Create FULL ADMIN PANEL.

Admin authentication:
- Role-based access
- Admin login
- Admin session management

Admin features:
- Dashboard statistics
- Revenue analytics
- User management
- Product management
- Order management
- Category management
- Brand management
- Inventory management
- Review moderation
- Banner management
- Coupon management
- Blockchain transaction monitoring

Admin can:
- Add products
- Edit products
- Delete products
- Upload images
- Manage stock
- Change order status
- Ban users
- View user wallet addresses
- View transaction history
- Export reports

9. UI/UX DESIGN
Design must be:
- Premium
- Futuristic
- Dark/light mode
- Smooth animations
- Mobile responsive
- Modern electronic store style
- Similar quality to Apple or Samsung websites

Pages required:
- Home page
- Product listing
- Product detail
- Cart
- Checkout
- Payment success
- Payment failed
- User dashboard
- Admin dashboard
- Authentication pages

10. SECURITY
Implement:
- Input validation
- Rate limiting
- CSRF protection
- XSS protection
- Secure JWT handling
- SQL injection prevention
- Environment variable protection

11. DATABASE DESIGN
Create complete Prisma schema for:
- Users
- Roles
- Products
- Categories
- Brands
- Orders
- OrderItems
- Reviews
- Transactions
- Coupons
- Addresses
- Wishlists

12. API DOCUMENTATION
Generate:
- REST API structure
- API endpoints
- Request/response examples

13. PROJECT STRUCTURE
Generate professional folder structure for:
- frontend
- backend
- blockchain
- prisma
- components
- hooks
- services
- middleware
- utils

14. DEVOPS
Include:
- .env.example
- Docker setup
- Deployment guide
- Production build configuration

15. EXTRA FEATURES
- Real-time notifications
- Email notifications
- Admin analytics charts
- Product recommendation system
- Recently viewed products
- SEO optimization
- Lazy loading
- Image optimization

==================================================
SUI TESTNET REQUIREMENTS
==================================================

Use REAL SUI TESTNET integration.

Must include:
- SUI RPC configuration
- Wallet adapter setup
- Transaction signing
- On-chain payment verification
- SUI explorer links
- Faucet guide for testnet SUI

Use latest SUI SDK standards.

==================================================
OUTPUT REQUIREMENTS
==================================================

Generate:
1. Full frontend code
2. Full backend code
3. Prisma schema
4. API routes
5. Blockchain payment integration
6. Wallet connection logic
7. Admin dashboard
8. Database setup
9. Deployment instructions
10. Environment configuration
11. README documentation

The code must:
- Be modular
- Clean architecture
- Production-level
- Well-commented
- Type-safe
- Easy to scale

==================================================
IMPORTANT
==================================================

Do NOT generate simplified demo code.

Generate REALISTIC production-ready architecture and implementation.

Focus heavily on:
- Wallet integration
- Blockchain payment verification
- Professional admin dashboard
- Secure authentication
- Excellent UI/UX
- Responsive design
- Scalability

The project must be able to run after:
npm install
npm run dev

Provide complete setup instructions.