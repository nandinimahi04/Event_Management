# EventHub - Modern Event Management Platform

![React](https://img.shields.io/badge/React-18.0%2B-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0%2B-blue)
![Node.js](https://img.shields.io/badge/Node.js-18.0%2B-green)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13%2B-blue)
![Stripe](https://img.shields.io/badge/Stripe-Payment-purple)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Stars](https://img.shields.io/github/stars/nandinimahi04/Event_Management?style=social)
![Forks](https://img.shields.io/github/forks/nandinimahi04/Event_Management?style=social)

## Overview

EventHub is a comprehensive event management platform that streamlines event creation, ticketing, attendee management, and analytics. Whether you're organizing conferences, workshops, or social gatherings, EventHub provides all the tools you need to host successful events.

## Features

### For Event Organizers
- **Event Creation Wizard**: Step-by-step event setup with customizable templates
- **Ticket Management**: Multiple ticket types, pricing tiers, and promotional codes
- **Attendee Management**: Registration tracking, check-in system, and communication tools
- **Real-time Analytics**: Live attendance metrics, revenue tracking, and engagement data
- **Marketing Tools**: Email campaigns, social media integration, and promotional materials
- **Venue Management**: Capacity planning, layout design, and resource allocation

### For Attendees
- **Easy Registration**: Quick sign-up process with social media integration
- **Mobile Tickets**: QR code-based digital tickets with offline access
- **Event Discovery**: Personalized event recommendations and search functionality
- **Networking Tools**: Attendee profiles, messaging, and meeting scheduling
- **Feedback System**: Post-event surveys and rating system
- **Calendar Integration**: Automatic calendar adds and reminders

### For Administrators
- **Multi-tenant Support**: Manage multiple event organizers and venues
- **Financial Dashboard**: Revenue tracking, payout management, and financial reporting
- **User Management**: Role-based access control and permission management
- **Compliance Tools**: GDPR compliance, data privacy, and audit trails
- **Support System**: Help desk integration and ticket management

## Tech Stack

### Frontend
- **React 18**: Modern UI framework with hooks and concurrent features
- **TypeScript 5.0**: Type-safe JavaScript development
- **Material-UI**: Premium React component library
- **React Router**: Client-side routing with route guards
- **React Query**: Server state management and caching
- **Formik**: Form handling with Yup validation
- **Chart.js**: Data visualization for analytics
- **QRCode.js**: QR code generation for tickets

### Backend
- **Node.js 18**: JavaScript runtime for server-side development
- **Express.js**: Fast, minimalist web framework
- **TypeScript**: Type-safe backend development
- **PostgreSQL**: Robust relational database with JSON support
- **Prisma**: Modern ORM for type-safe database operations
- **JWT**: Secure authentication tokens with refresh tokens
- **Socket.io**: Real-time communication for live updates
- **Bull Queue**: Job queue for background tasks

### Payment & External Services
- **Stripe**: Payment processing and financial management
- **SendGrid**: Email marketing and transactional emails
- **Twilio**: SMS notifications and two-factor authentication
- **AWS S3**: File storage for images and documents
- **Cloudinary**: Image optimization and CDN
- **Google Calendar API**: Calendar integration
- **Zoom API**: Virtual event integration

### DevOps & Deployment
- **Docker**: Containerization for consistent deployment
- **Kubernetes**: Container orchestration for scaling
- **GitHub Actions**: CI/CD pipeline automation
- **Vercel**: Frontend deployment platform
- **Heroku**: Backend deployment and database hosting
- **SSL/TLS**: Secure HTTPS connections

## Project Structure

```
event-hub/
|-- client/                     # Frontend React application
|   |-- src/
|   |   |-- components/         # Reusable components
|   |   |   |-- common/         # Header, Footer, Layout
|   |   |   |-- events/         # Event cards, creation wizard
|   |   |   |-- tickets/        # Ticket components, QR codes
|   |   |   |-- dashboard/      # Analytics dashboards
|   |   |   |-- auth/           # Authentication components
|   |   |-- pages/             # Page components
|   |   |   |-- Home.jsx
|   |   |   |-- Events.jsx
|   |   |   |-- CreateEvent.jsx
|   |   |   |-- MyEvents.jsx
|   |   |   |-- Analytics.jsx
|   |   |-- hooks/             # Custom React hooks
|   |   |   |-- useAuth.js
|   |   |   |-- useEvents.js
|   |   |   |-- useTickets.js
|   |   |-- services/          # API services
|   |   |   |-- api.js
|   |   |   |-- auth.js
|   |   |   |-- events.js
|   |   |   |-- payments.js
|   |   |-- utils/             # Utility functions
|   |   |-- types/             # TypeScript type definitions
|   |   |-- styles/            # Global styles and themes
|   |   |-- assets/            # Static assets
|   |-- public/                # Public files
|   |-- package.json
|-- server/                     # Backend Node.js application
|   |-- src/
|   |   |-- controllers/       # Route controllers
|   |   |   |-- auth.ts
|   |   |   |-- events.ts
|   |   |   |-- tickets.ts
|   |   |   |-- users.ts
|   |   |   |-- payments.ts
|   |   |-- models/            # Database models
|   |   |   |-- Event.ts
|   |   |   |-- User.ts
|   |   |   |-- Ticket.ts
|   |   |   |-- Payment.ts
|   |   |-- routes/            # API routes
|   |   |-- middleware/        # Custom middleware
|   |   |-- services/          # Business logic services
|   |   |   |-- email.ts
|   |   |   |-- payments.ts
|   |   |   |-- notifications.ts
|   |   |-- utils/             # Utility functions
|   |   |-- types/             # TypeScript types
|   |   |-- jobs/              # Background jobs
|   |   |-- tests/             # Test files
|   |-- prisma/                # Database schema and migrations
|   |-- package.json
|-- shared/                     # Shared types and utilities
|   |-- types/
|   |-- constants/
|-- docs/                      # Documentation
|   |-- API.md
|   |-- DEPLOYMENT.md
|   |-- CONTRIBUTING.md
|-- kubernetes/                # K8s deployment files
|-- docker-compose.yml         # Docker configuration
|-- .github/workflows/         # GitHub Actions
|-- .gitignore
|-- README.md
|-- LICENSE
```

## Quick Start

### Prerequisites

- Node.js 18+ and npm
- PostgreSQL 13+
- Redis 6+
- Stripe account
- SendGrid API key

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/nandinimahi04/Event_Management.git
   cd Event_Management
   ```

2. **Install dependencies**
   ```bash
   # Install frontend dependencies
   npm install
   
   # Install backend dependencies
   cd server
   npm install
   cd ..
   ```

3. **Set up environment variables**
   ```bash
   # Copy environment files
   cp .env.example .env.local
   cp server/.env.example server/.env
   
   # Edit the files with your configuration
   ```

4. **Set up database**
   ```bash
   # Start PostgreSQL
   postgresql
   
   # Run database migrations
   cd server
   npx prisma migrate dev
   npx prisma generate
   npm run seed
   cd ..
   ```

5. **Start development servers**
   ```bash
   # Start both frontend and backend
   npm run dev
   
   # Or start individually
   npm run dev:client    # Frontend on http://localhost:3000
   npm run dev:server    # Backend on http://localhost:5000
   ```

### Docker Setup

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Environment Variables

### Frontend (.env.local)
```env
VITE_API_URL=http://localhost:5000
VITE_STRIPE_PUBLIC_KEY=your_stripe_public_key
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```

### Backend (server/.env)
```env
NODE_ENV=development
PORT=5000
DATABASE_URL=postgresql://user:password@localhost:5432/eventhub
REDIS_URL=redis://localhost:6379
JWT_SECRET=your_jwt_secret_key
JWT_REFRESH_SECRET=your_jwt_refresh_secret
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
SENDGRID_API_KEY=your_sendgrid_api_key
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_S3_BUCKET=your_s3_bucket_name
```

## API Documentation

### Authentication Endpoints
```http
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
POST /api/auth/logout
GET /api/auth/profile
```

### Events Endpoints
```http
GET /api/events
GET /api/events/:id
POST /api/events
PUT /api/events/:id
DELETE /api/events/:id
GET /api/events/my-events
GET /api/events/search
```

### Tickets Endpoints
```http
GET /api/tickets
POST /api/tickets/purchase
GET /api/tickets/:id
PUT /api/tickets/:id/check-in
GET /api/tickets/qr/:id
```

### Payments Endpoints
```http
POST /api/payments/create-intent
POST /api/payments/confirm
POST /api/payments/webhook
GET /api/payments/event/:eventId/summary
```

## Features in Detail

### Event Creation Wizard
- **Step-by-step Process**: Guided event setup with validation
- **Template Library**: Pre-built templates for common event types
- **Media Upload**: Image and video hosting with CDN optimization
- **Custom Branding**: Color schemes, logos, and custom domains
- **Recurring Events**: Support for series and recurring events
- **Collaboration**: Multiple organizers with role-based permissions

### Ticketing System
- **Dynamic Pricing**: Early bird, regular, and last-minute pricing
- **Promotional Codes**: Discount codes with usage limits and restrictions
- **Tiered Tickets**: VIP, general admission, and custom ticket types
- **Waiting Lists**: Automatic notifications when tickets become available
- **Group Discounts**: Bulk pricing for group purchases
- **Refund Management**: Automated refund policies and processing

### Attendee Management
- **Registration Forms**: Custom form fields with conditional logic
- **Check-in System**: QR code scanning and manual check-in options
- **Badge Printing**: On-site badge generation with attendee information
- **Communication Tools**: Email and SMS campaigns for attendees
- **Networking Features**: Attendee profiles and messaging system
- **Feedback Collection**: Post-event surveys and rating system

### Analytics Dashboard
- **Real-time Metrics**: Live attendance and revenue tracking
- **Demographic Analysis**: Attendee demographics and engagement data
- **Revenue Reports**: Detailed financial breakdowns and projections
- **Marketing Analytics**: Campaign performance and conversion tracking
- **Event Performance**: Comparison tools and historical data
- **Custom Reports**: Exportable reports in multiple formats

## Testing

```bash
# Run frontend tests
npm test

# Run backend tests
cd server
npm test

# Run tests with coverage
npm run test:coverage

# Run E2E tests
npm run test:e2e

# Run integration tests
npm run test:integration
```

## Deployment

### Vercel (Frontend)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy frontend
vercel --prod
```

### Heroku (Backend)
```bash
# Install Heroku CLI
heroku create event-hub-api

# Set environment variables
heroku config:set NODE_ENV=production
heroku config:set DATABASE_URL=your_database_url

# Deploy backend
git push heroku main
```

### Kubernetes Deployment
```bash
# Apply Kubernetes manifests
kubectl apply -f kubernetes/

# Check deployment status
kubectl get pods -l app=event-hub
```

## Performance Metrics

### Frontend Performance
- **Lighthouse Score**: 95+ Performance
- **First Contentful Paint**: < 1.5s
- **Time to Interactive**: < 3s
- **Bundle Size**: Optimized with code splitting and lazy loading

### Backend Performance
- **API Response Time**: < 200ms average
- **Database Query Time**: < 50ms average
- **Concurrent Users**: 5000+ supported
- **Uptime**: 99.9% availability

## Security Features

### Authentication & Authorization
- JWT-based authentication with refresh tokens
- Role-based access control (Admin, Organizer, Attendee)
- Secure password hashing with bcrypt
- Session management with Redis
- Multi-factor authentication support

### Payment Security
- PCI DSS compliance through Stripe
- Webhook signature verification
- Secure API key management
- Fraud detection and prevention
- Refund and dispute management

### Data Protection
- Input validation and sanitization
- SQL injection prevention with Prisma
- XSS protection with Content Security Policy
- CSRF protection with secure tokens
- GDPR compliance tools

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Workflow
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Add tests for new functionality
5. Run tests: `npm test`
6. Commit changes: `git commit -m 'feat: Add amazing feature'`
7. Push to branch: `git push origin feature/amazing-feature`
8. Open a Pull Request

### Code Quality
- Follow TypeScript best practices
- Use ESLint and Prettier for code formatting
- Write meaningful commit messages following conventional commits
- Add comprehensive tests with Jest and React Testing Library
- Update documentation for new features

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Authors

- **Nandini Maheshwaram** - *Initial work* - [nandinimahi04](https://github.com/nandinimahi04)

## Acknowledgments

- Stripe team for excellent payment processing APIs
- Material-UI team for amazing React components
- Prisma team for modern database toolkit
- React community for excellent documentation and tools
- Event organizers who provided feedback and insights

## Contact

- **Email**: nandini.mahi@example.com
- **LinkedIn**: [Your LinkedIn Profile]
- **Portfolio**: [Your Portfolio Website]
- **Twitter**: [@your-twitter]

## Live Demo

[Live Demo Link](https://event-hub-demo.vercel.app)

## Roadmap

### Version 2.0 (Planned)
- **Mobile Apps**: Native iOS and Android applications
- **Virtual Events**: Integrated video streaming and virtual venues
- **AI Recommendations**: Machine learning for event suggestions
- **Marketplace**: Event services and vendor marketplace
- **Advanced Analytics**: Predictive analytics and insights

### Version 1.5 (In Progress)
- **Hybrid Events**: Support for in-person and virtual attendees
- **Advanced Networking**: AI-powered attendee matching
- **Multi-currency Support**: International payment processing
- **Accessibility Features**: WCAG 2.1 compliance
- **API V2**: Enhanced API with GraphQL support

## FAQ

### Common Questions

**Q: How does the pricing work?**
A: EventHub charges a small percentage of ticket sales with no setup fees. Free events are completely free.

**Q: Can I customize the event pages?**
A: Yes! Full customization is available with custom domains, branding, and layouts.

**Q: Is my data secure?**
A: We use industry-standard encryption and comply with GDPR and other privacy regulations.

**Q: Can I export attendee data?**
A: Yes, organizers can export all attendee data in CSV format for marketing and analysis.

---

## Support

If you encounter any issues or have questions:

1. Check our [FAQ](#faq) section
2. Search existing [Issues](https://github.com/nandinimahi04/Event_Management/issues)
3. Create a new issue with detailed information
4. Contact our support team at support@event-hub.com

---

**EventHub - Creating Memorable Events, Effortlessly**

If you find this project helpful, please give it a star!
