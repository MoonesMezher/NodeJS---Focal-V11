# 🚗 Task 9: AutoVault
## Focal X - Node.js Bootcamp (V11)
**Period:** 25/11/2026 – 04/12/2026  
**Focus:** Authentication, Role-Based Authorization, Test Drive Bookings & Showroom Management

---

## 1. Project Overview & Story

**AutoVault** is a modern car showroom and online dealership platform. The goal of this task is to create a complete, well-architected backend REST API that enables:
- **Public Visitors & Customers:** Browse cars, filter inventory across multiple criteria (brand, price, transmission, condition), search keywords, and view detailed car specifications.
- **Registered Customers:** Sign up with password encryption, log in securely with JWT, manage personal profile details, and book test-drive appointments.
- **Showroom Administrators (role: `admin`):** Full control over the vehicle inventory (create, update, delete, toggle availability), manage customer test-drive requests, and view administrative statistics.

---

## 2. 📺 Visual Reference & Inspiration Video

[![AutoVault Car Store - Watch on YouTube](./task9-video.jpg)](https://youtu.be/dmVTOw3S2aE)

👉 **[Click here to watch the project video on YouTube (https://youtu.be/dmVTOw3S2aE)](https://youtu.be/dmVTOw3S2aE)**

---

## 3. Core Data Models (Mongoose Schemas)

### 1. User Model (`src/models/User.js`)
```javascript
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true
  },
  email: {
    type: String,
    required: [true, 'Email is required'],
    unique: true,
    lowercase: true,
    trim: true,
    match: [/^\S+@\S+\.\S+$/, 'Invalid email address']
  },
  password: {
    type: String,
    required: [true, 'Password is required'],
    minlength: 6,
    select: false
  },
  role: {
    type: String,
    enum: ['user', 'admin'],
    default: 'user'
  },
  phone: {
    type: String,
    trim: true
  },
  avatar: {
    type: String,
    default: 'https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?w=150'
  }
}, { timestamps: true });
```

### 2. Car Model (`src/models/Car.js`)
```javascript
const carSchema = new mongoose.Schema({
  brand: {
    type: String,
    required: [true, 'Car brand is required'],
    trim: true
  },
  model: {
    type: String,
    required: [true, 'Car model is required'],
    trim: true
  },
  year: {
    type: Number,
    required: [true, 'Manufacturing year is required'],
    min: 1990
  },
  price: {
    type: Number,
    required: [true, 'Price is required'],
    min: 0
  },
  mileage: {
    type: Number,
    required: [true, 'Mileage is required'],
    min: 0
  },
  fuelType: {
    type: String,
    enum: ['Petrol', 'Diesel', 'Hybrid', 'Electric'],
    default: 'Petrol'
  },
  transmission: {
    type: String,
    enum: ['Automatic', 'Manual'],
    default: 'Automatic'
  },
  condition: {
    type: String,
    enum: ['New', 'Used'],
    default: 'New'
  },
  color: {
    type: String,
    trim: true
  },
  isAvailable: {
    type: Boolean,
    default: true
  },
  isFeatured: {
    type: Boolean,
    default: false
  },
  images: [{
    type: String
  }],
  description: {
    type: String,
    trim: true
  },
  specifications: {
    engine: String,
    horsepower: Number,
    seats: Number
  },
  createdBy: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
  }
}, { timestamps: true });
```

### 3. Test Drive Booking Model (`src/models/TestDrive.js`)
```javascript
const testDriveSchema = new mongoose.Schema({
  userId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  carId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Car',
    required: true
  },
  requestedDate: {
    type: Date,
    required: [true, 'Requested date is required']
  },
  status: {
    type: String,
    enum: ['Pending', 'Approved', 'Completed', 'Cancelled'],
    default: 'Pending'
  },
  notes: {
    type: String,
    trim: true
  }
}, { timestamps: true });
```

---

## 4. Complete API Endpoints

### 🔑 Authentication Routes (`/api/auth`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/signup` | Public | Register new user; password hashed before save |
| `POST` | `/api/auth/login` | Public | Verify credentials; return JWT token |
| `POST` | `/api/auth/logout` | Protected | Invalidate session or clear cookie |
| `GET` | `/api/auth/profile` | Protected (`user`, `admin`) | Return authenticated user details |
| `PUT` | `/api/auth/profile` | Protected (`user`, `admin`) | Update profile details (e.g. name, phone, avatar) |

### 🚗 Car Store Routes (`/api/cars`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/cars` | Public | Query cars with filters (`?brand=&condition=&fuelType=&minPrice=&maxPrice=`), search (`?search=`), sorting (`?sort=price_asc|price_desc|newest`), and pagination (`?page=1&limit=9`) |
| `GET` | `/api/cars/featured` | Public | Retrieve featured showcase cars (`isFeatured: true`) |
| `GET` | `/api/cars/:id` | Public | View single car details populated with creator info |
| `POST` | `/api/cars` | **Admin Only** | Add a new car into showroom |
| `PUT` | `/api/cars/:id` | **Admin Only** | Update car specifications, price, or details |
| `DELETE` | `/api/cars/:id` | **Admin Only** | Delete a car record |
| `PATCH` | `/api/cars/:id/availability` | **Admin Only** | Toggle availability (`isAvailable: true/false`) |

### 🏎️ Test Drive Booking Routes (`/api/test-drives`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/test-drives` | Protected (`user`) | Book a test-drive appointment for a car |
| `GET` | `/api/test-drives/my` | Protected (`user`) | View my booked test drives |
| `GET` | `/api/test-drives` | **Admin Only** | View all test drives populated with User and Car details |
| `PATCH` | `/api/test-drives/:id/status` | **Admin Only** | Update status (`Approved`, `Completed`, `Cancelled`) |

### 📊 Admin Dashboard Routes (`/api/admin`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/admin/stats` | **Admin Only** | Dashboard statistics (total cars, available cars, total users, pending test drives) |
| `GET` | `/api/admin/users` | **Admin Only** | View all registered customers |

---

## 5. Middlewares & Best Practices

1. **`authenticate (protect)`**: Extracts and validates JWT from `Authorization: Bearer <token>` header, then attaches user document to `req.user`.
2. **`authorize('admin')`**: Enforces Role-Based Access Control (RBAC), rejecting non-admin users with `403 Forbidden`.
3. **`asyncHandler`**: Wraps asynchronous controllers to catch rejected promises without repetitive try-catch blocks.
4. **`errorHandler`**: Centralized error middleware returning clean, standardized JSON responses.

---

## 6. Recommended Project Structure (MVC)

```text
car-store-api/
├── src/
│   ├── config/
│   │   └── db.js                 # MongoDB connection initialization
│   ├── models/
│   │   ├── User.js               # User schema with pre-save password hash
│   │   ├── Car.js                # Car inventory schema
│   │   └── TestDrive.js          # Test drive appointment schema
│   ├── controllers/
│   │   ├── auth.controller.js    # Signup, login, logout, profile handlers
│   │   ├── car.controller.js     # Car catalog, filter, and CRUD handlers
│   │   ├── testDrive.controller.js # Test drive booking handlers
│   │   └── admin.controller.js   # Statistics and user management handlers
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── car.routes.js
│   │   ├── testDrive.routes.js
│   │   └── admin.routes.js
│   ├── middlewares/
│   │   ├── auth.middleware.js    # authenticate & authorize middlewares
│   │   └── errorHandler.js       # Global error handler
│   ├── utils/
│   │   └── asyncHandler.js
│   └── app.js                    # Express app configuration & middleware pipeline
├── .env                          # PORT, MONGO_URI, JWT_SECRET
├── .env.example
├── .gitignore
├── seed.js                       # Initial cars & admin user seeder
├── package.json
└── README.md
```

---

## 7. Submission Checklist
- Public GitHub repository containing complete, organized source code.
- Clear `README.md` with setup guide, environment variable explanations, and endpoint documentation.
- Postman or Thunder Client collection demonstrating:
  1. User Signup & Login.
  2. Public Car Catalog filtering and search.
  3. Customer Test Drive Booking.
  4. Admin Car Creation and Status updates.
