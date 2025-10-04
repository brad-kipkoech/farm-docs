##  `BACKEND.md`
```markdown
#  Backend Documentation

The backend is powered by **Node.js**, **Express**, and **PostgreSQL**, providing a RESTful API with authentication, production tracking, and pricing endpoints.

## 🧩 Folder Structure
backend/
├── server.js
├── routes/
│ ├── authRoutes.js
│ ├── productionRoutes.js
│ └── priceRoutes.js
├── controllers/
│ ├── authController.js
│ ├── productionController.js
│ └── priceController.js
├── db.js
└── middleware/
└── authMiddleware.js


---

##  Authentication
Implemented using **JWT tokens**.

- **POST /api/auth/signup**
- **POST /api/auth/login**

###  Signup Logic
Owners:
- Create a new farm
- Choose crops grown in Kenya
- Auto-initialize product prices at `0`

Managers:
- Join an existing farm by `farm_id`

---

##  Example Endpoints

### Auth
```bash
POST /api/auth/signup
POST /api/auth/login

GET /api/production
POST /api/production

GET /api/prices
PATCH /api/prices/:id

