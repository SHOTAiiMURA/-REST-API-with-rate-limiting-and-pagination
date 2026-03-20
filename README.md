# REST API with Rate Limiting and Pagination

[![Node.js](https://img.shields.io/badge/Node.js-18.x-green)](https://nodejs.org)
[![Express.js](https://img.shields.io/badge/Express.js-4.18+-blue)](https://expressjs.com)
[![Redis](https://img.shields.io/badge/Redis-6.0+-red)](https://redis.io)
[![Jest](https://img.shields.io/badge/Jest-29.x-orange)](https://jestjs.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A production-ready REST API built with Node.js and Express, featuring advanced rate limiting, flexible pagination, comprehensive error handling, and a complete test suite.

## ✨ Features

### Core Features
- **11 REST API Endpoints** - Complete CRUD operations for users and products
- **Advanced Rate Limiting** - IP-based, User-based, and API Key-based limiting
- **Flexible Pagination** - Offset/Limit and Cursor-based pagination support
- **Comprehensive Error Handling** - Proper HTTP status codes and error responses
- **Data Validation** - Built-in validators for all inputs
- **Soft Delete Support** - Non-destructive data deletion with timestamps

### Quality & Testing
- **80+ Test Cases** - Unit tests, Integration tests, and E2E test setup
- **44.45% Code Coverage** - Measured with Jest
- **Jest Testing Framework** - Complete test configuration with coverage reports
- **Automated Testing** - Run tests with `npm test`

### Documentation & DevOps
- **OpenAPI 3.0.0 Specification** - Complete API specification in `openapi.yaml`
- **Swagger UI Ready** - Interactive API documentation (setup instructions included)
- **Comprehensive Guides** - Setup, testing, and troubleshooting documentation
- **Docker Support** - Multi-stage Dockerfile and docker-compose configuration
- **GitHub Ready** - Security-hardened with proper .gitignore configuration

### Security & Monitoring
- **Environment Configuration** - 40+ configurable environment variables
- **Logging** - Morgan HTTP logging + custom logger with file support
- **Health Check** - `/api/health` endpoint for service monitoring
- **Statistics API** - `/api/stats` endpoint for metrics tracking

## 📋 Quick Start

### Prerequisites

- Node.js 18.x or higher
- npm 8.x or higher  
- Redis 6.0 or higher (for rate limiting)

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/rest-api-project.git
cd rest-api-project

# Install dependencies
npm install

# Copy environment configuration
cp .env.example .env

# Edit .env with your settings (optional)
code .env
```

### Running the Application

```bash
# Development mode (with auto-reload)
npm run dev

# Production mode
npm start

# Run tests
npm test

# Run tests with coverage report
npm test -- --coverage

# View coverage report in browser
npm test -- --coverage
start coverage/lcov-report/index.html  # Windows
open coverage/lcov-report/index.html   # Mac
```

### Docker

```bash
# Build and run with Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f api

# Stop services
docker-compose down

# Rebuild after code changes
docker-compose up -d --build
```

## 🔌 API Endpoints

### Users Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users` | Get all users (paginated) |
| POST | `/api/users` | Create a new user |
| GET | `/api/users/{id}` | Get user by ID |
| PUT | `/api/users/{id}` | Update user |
| DELETE | `/api/users/{id}` | Delete user (soft delete) |

### Products Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products (paginated, filterable) |
| POST | `/api/products` | Create a new product |
| GET | `/api/products/{id}` | Get product by ID |
| PUT | `/api/products/{id}` | Update product |
| DELETE | `/api/products/{id}` | Delete product |

### System

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check endpoint |
| GET | `/api/stats` | API statistics and metrics |

## 📖 API Documentation

### Interactive Documentation

Once the server is running, access Swagger UI:

```bash
# After running: npm run dev
# Visit in browser:
http://localhost:3000/api-docs
```

**Note**: Swagger UI requires additional setup. See [SETUP_GUIDE_FINAL.md](./docs/SETUP_GUIDE_FINAL.md)

### OpenAPI Specification

The complete API specification is available in `openapi.yaml` (OpenAPI 3.0.0 format).

View the raw specification:
```bash
cat openapi.yaml
```

Or import it into:
- [Swagger Editor](https://editor.swagger.io)
- [Postman](https://www.postman.com)
- [Insomnia](https://insomnia.rest)

### Detailed API Reference

See [API_REFERENCE.md](./API_REFERENCE.md) for comprehensive endpoint documentation including:
- Request/Response examples
- cURL command examples
- Error responses
- Rate limiting details
- Pagination examples

## 🔒 Rate Limiting

The API implements fixed-window rate limiting with three tiers:

| Type | Limit | Duration |
|------|-------|----------|
| **IP-based** | 100 requests | 1 hour |
| **User-based** | 500 requests | 1 hour |
| **API Key-based** | 1000 requests | 1 hour |

Rate limit information is included in response headers:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1613826000
```

When limit is exceeded, the API returns `429 Too Many Requests`.

## 📄 Pagination

The API supports two pagination methods:

### Offset/Limit (Default)

```bash
# Get 20 items, skip first 40
curl "http://localhost:3000/api/users?limit=20&offset=40"
```

### Cursor-based

```bash
# Get next page using cursor
curl "http://localhost:3000/api/users?cursor=next"
```

Response includes pagination metadata:
```json
{
  "data": [...],
  "pagination": {
    "limit": 20,
    "offset": 0,
    "total": 100,
    "currentPage": 1,
    "totalPages": 5,
    "hasNextPage": true,
    "hasPreviousPage": false
  }
}
```

## 🧪 Testing

### Run All Tests

```bash
npm test
```

### Run Specific Test Suite

```bash
# Unit tests only
npm test -- tests/unit

# Integration tests only
npm test -- tests/integration

# Specific test file
npm test -- tests/unit/helpers.test.js

# Watch mode (auto-rerun on changes)
npm test -- --watch
```

### Coverage Report

```bash
# Generate coverage report
npm test -- --coverage

# View HTML coverage report
npm test -- --coverage
start coverage/lcov-report/index.html  # Windows
open coverage/lcov-report/index.html   # Mac
```

## 📁 Project Structure

```
rest-api-project/
├── src/
│   ├── models/              # Data models (User, Product)
│   ├── controllers/         # Request handlers
│   ├── routes/              # API route definitions
│   ├── middleware/          # Custom middleware
│   │   ├── rateLimiter.js  # Rate limiting middleware
│   │   ├── pagination.js   # Pagination middleware
│   │   └── errorHandler.js # Error handling middleware
│   ├── utils/               # Utility functions
│   │   ├── validators.js   # Input validation
│   │   ├── helpers.js      # Helper functions
│   │   └── dataStore.js    # In-memory data storage
│   ├── config/              # Configuration files
│   ├── constants/           # Application constants
│   ├── app.js              # Express app setup
│   └── server.js           # Server entry point
├── tests/
│   ├── unit/               # Unit tests
│   │   ├── helpers.test.js
│   │   ├── models.test.js
│   │   └── validators.test.js
│   ├── integration/        # Integration tests
│   │   ├── api.test.js
│   │   └── errors.test.js
│   ├── e2e/                # E2E tests (setup)
│   └── setup.js            # Test configuration
├── docs/                    # Documentation
│   ├── openapi.yaml        # OpenAPI 3.0.0 specification
│   └── API_REFERENCE.md    # Detailed API reference
├── .env.example            # Environment variables template
├── jest.config.js          # Jest test configuration
├── Dockerfile              # Docker configuration
├── docker-compose.yml      # Docker Compose configuration
├── package.json            # NPM dependencies and scripts
└── README.md              # This file
```

## ⚙️ Configuration

### Environment Variables

Create a `.env` file based on `.env.example`:

```bash
cp .env.example .env
```

Key environment variables:

```env
# Server
NODE_ENV=development
PORT=3000
LOG_LEVEL=info

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0

# Rate Limiting (requests per hour)
RATE_LIMIT_IP=100
RATE_LIMIT_USER=500
RATE_LIMIT_API_KEY=1000

# Pagination
PAGINATION_DEFAULT=20
PAGINATION_MAX=100

# CORS
CORS_ORIGIN=*
CORS_METHODS=GET,POST,PUT,DELETE
```

See `.env.example` for all available configuration options.

## 🔍 Example Requests

### Get All Users

```bash
curl -X GET "http://localhost:3000/api/users?limit=10&offset=0"
```

### Create a User

```bash
curl -X POST "http://localhost:3000/api/users" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com"
  }'
```

### Update a User

```bash
curl -X PUT "http://localhost:3000/api/users/user-abc123" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe"
  }'
```

### Delete a User

```bash
curl -X DELETE "http://localhost:3000/api/users/user-abc123"
```

### Get Health Status

```bash
curl -X GET "http://localhost:3000/api/health"
```

See [API_REFERENCE.md](./API_REFERENCE.md) for more examples.

## 📊 Code Quality

### Linting and Formatting

```bash
# Run ESLint
npm run lint

# Fix linting issues
npm run lint:fix

# Format code with Prettier
npm run format
```

### Code Coverage

Current coverage: **44.45%**
- Statements: 44.45% (389/875)
- Branches: 34.67% (155/447)
- Functions: 36.62% (63/172)
- Lines: 45.71% (379/829)

Target coverage: 50%

## 🐛 Error Handling

The API returns standard HTTP status codes and consistent error responses:

### Error Response Format

```json
{
  "status": "error",
  "code": 400,
  "message": "Invalid input",
  "details": {
    "errors": [
      "Email is not valid",
      "Name is too short"
    ]
  }
}
```

### Common Status Codes

| Status | Meaning | Example |
|--------|---------|---------|
| 200 | OK | Successful GET, PUT |
| 201 | Created | Successful POST |
| 400 | Bad Request | Invalid input |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Duplicate email |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Server Error | Unexpected error |

## 📚 Documentation

- [API Reference](./API_REFERENCE.md) - Comprehensive API endpoint documentation
- [Setup Guide](./docs/SETUP_GUIDE_FINAL.md) - Complete setup and configuration guide
- [Test Guide](./docs/TEST_EXECUTION_GUIDE.md) - Testing and test execution guide
- [GitHub Push Guide](./docs/GITHUB_PUSH_GUIDE_SECURE.md) - Secure GitHub publishing guide
- [OpenAPI Spec](./openapi.yaml) - Complete API specification

## 🚀 Deployment

### Docker Deployment

```bash
# Build image
docker build -t rest-api:latest .

# Run container
docker run -p 3000:3000 rest-api:latest

# Or use Docker Compose
docker-compose up -d
```

### Environment-specific Configuration

See [SETUP_GUIDE_FINAL.md](./docs/SETUP_GUIDE_FINAL.md) for:
- Development setup
- Testing environment
- Production deployment
- Cloud deployment options

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style

- Use ESLint for linting
- Use Prettier for formatting
- Follow Express.js best practices
- Add tests for new features
- Update documentation

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 💡 Learning Resources

This project demonstrates:

- **REST API Design** - Resource-oriented architecture, HTTP methods, status codes
- **Express.js Patterns** - Middleware, routing, error handling
- **Rate Limiting** - Fixed window counter pattern with Redis
- **Pagination** - Offset/limit and cursor-based pagination
- **Testing** - Unit tests, integration tests, test coverage
- **API Documentation** - OpenAPI 3.0.0 specification
- **Docker** - Containerization and orchestration
- **Project Structure** - Scalable and maintainable code organization

## 🆘 Troubleshooting

### Redis Connection Failed

```
Error: Redis connection failed
```

**Solution**: Ensure Redis is running
```bash
# Start Redis
redis-server

# Or with Docker
docker run -d -p 6379:6379 redis:latest
```

### Port Already in Use

```
Error: listen EADDRINUSE: address already in use :::3000
```

**Solution**: Change the PORT in .env or kill the process using port 3000

### Tests Failing

```bash
# Clear Jest cache and retry
npm test -- --clearCache
```

See [docs/TROUBLESHOOTING_NPM_INSTALL.md](./docs/TROUBLESHOOTING_NPM_INSTALL.md) for more help.

## 📞 Support

For issues and questions:
- Open an [Issue](https://github.com/yourusername/rest-api-project/issues)
- Check existing [Issues](https://github.com/yourusername/rest-api-project/issues) and [Discussions](https://github.com/yourusername/rest-api-project/discussions)
- Email: support@example.com

## 🎯 Project Status

- ✅ **Phase 1-6**: Complete
- ⏳ **Phase 7**: Production Deployment (planned)

## 🙏 Acknowledgments

- [Express.js](https://expressjs.com) - Web framework
- [Redis](https://redis.io) - In-memory data store
- [Jest](https://jestjs.io) - Testing framework
- [OpenAPI](https://www.openapis.org) - API specification

---

Made with ❤️ | [License: MIT](https://opensource.org/licenses/MIT)
