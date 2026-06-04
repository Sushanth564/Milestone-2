# 🚚 Fleet & Delivery Management Backend

A secure, scalable RESTful backend for logistics fleet management built with **Node.js**, **Express.js**, **MongoDB**, and **JWT** authentication.

---

## 📁 Project Structure

```
fleet-backend/
├── config/          # DB connection
├── controllers/     # Business logic
├── middleware/      # Auth, error handler, audit logger
├── models/          # Mongoose schemas
├── routes/          # Express routers
├── tests/           # Jest unit tests
├── utils/           # Logger, token utils, response helpers, seeder
├── validators/      # Joi validation schemas
├── app.js           # Express app setup
└── server.js        # Entry point
```

---

## 🚀 Setup Instructions

### 1. Clone & Install
```bash
git clone <your-repo-url>
cd fleet-backend
npm install
```

### 2. Environment Variables
```bash
cp .env.example .env
```
Edit `.env` and fill in:

| Variable | Description |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret for access tokens |
| `JWT_REFRESH_SECRET` | Secret for refresh tokens |
| `PORT` | Server port (default: 5000) |

### 3. Seed the Database
```bash
npm run seed
```
Creates default users:

| Role       | Email                    | Password     |
|------------|--------------------------|--------------|
| Admin      | admin@fleet.com          | Password123! |
| Dispatcher | dispatcher@fleet.com     | Password123! |
| Driver     | driver@fleet.com         | Password123! |

### 4. Run the Server
```bash
npm run dev    # development (nodemon)
npm start      # production
```

---

## 🔌 API Endpoints

### Auth
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/auth/register` | Public | Register user |
| POST | `/api/auth/login` | Public | Login |
| POST | `/api/auth/refresh-token` | Public | Refresh JWT |
| POST | `/api/auth/logout` | Private | Logout |
| GET | `/api/auth/me` | Private | Current user |

### Vehicles
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/vehicles` | All | List vehicles (filter: status, type) |
| GET | `/api/vehicles/:id` | All | Get vehicle |
| POST | `/api/vehicles` | Admin/Dispatcher | Create vehicle |
| PATCH | `/api/vehicles/:id` | Admin/Dispatcher | Update vehicle |
| DELETE | `/api/vehicles/:id` | Admin | Soft delete |
| POST | `/api/vehicles/:id/maintenance` | Admin/Dispatcher | Add maintenance log |
| PATCH | `/api/vehicles/:id/status` | Admin/Dispatcher | Update status |

### Drivers
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/drivers` | Admin/Dispatcher | List drivers |
| GET | `/api/drivers/:id` | Admin/Dispatcher | Get driver |
| POST | `/api/drivers/profile` | Driver | Create profile |
| PATCH | `/api/drivers/profile` | Driver | Update own profile |
| PATCH | `/api/drivers/location` | Driver | Update GPS location |
| PATCH | `/api/drivers/:id/status` | All | Update availability |
| PATCH | `/api/drivers/:id/assign-vehicle` | Admin/Dispatcher | Assign vehicle |

### Shipments
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/shipments/track/:trackingNumber` | Public | Track shipment |
| GET | `/api/shipments` | All | List shipments |
| GET | `/api/shipments/:id` | All | Get shipment |
| POST | `/api/shipments` | Admin/Dispatcher | Create shipment |
| PATCH | `/api/shipments/:id/assign` | Admin/Dispatcher | Assign to driver/vehicle |
| PATCH | `/api/shipments/:id/status` | All | Update status (validated transitions) |
| PATCH | `/api/shipments/:id/pod` | Driver | Upload proof of delivery |

### Routes
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/routes` | All | List routes |
| GET | `/api/routes/:id` | All | Get route |
| POST | `/api/routes` | Admin/Dispatcher | Create route (bulk assign) |
| PATCH | `/api/routes/:id/status` | All | Update route status |

### Admin
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/admin/users` | Admin | List all users |
| PATCH | `/api/admin/users/:id/block` | Admin | Block/unblock user |
| GET | `/api/admin/reports/overview` | Admin | Fleet & delivery overview |
| GET | `/api/admin/reports/driver-performance` | Admin | Driver stats |
| GET | `/api/admin/reports/export?from=&to=` | Admin | CSV export |
| GET | `/api/admin/audit-logs` | Admin | Audit trail |

---

## 🔒 Security Features
- JWT access tokens (15m) + refresh tokens (7d)
- bcrypt password hashing (cost factor 12)
- Role-based access control (admin / dispatcher / driver)
- Helmet HTTP security headers
- MongoDB query sanitization
- Rate limiting (100 req / 15 min)
- Soft deletes (data never permanently lost)
- Audit logs for all critical operations

## ✅ Shipment Status Lifecycle
```
created → assigned → picked-up → in-transit → delivered
                  ↘ failed ↗              ↘ failed → returned
```

## 🧪 Tests
```bash
npm test
```

---

## 🛠 Tech Stack
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB + Mongoose
- **Auth**: JWT (jsonwebtoken) + bcryptjs
- **Validation**: Joi
- **Logging**: Winston + Morgan
- **Testing**: Jest
