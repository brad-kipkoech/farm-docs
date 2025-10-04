# Frontend Documentation

The MyFarmstead frontend is built with **React** and **Tailwind CSS**, providing a responsive, clean, and modern interface.

---

## Project Structure
src/
├── components/
├── pages/
├── services/
│ └── api.js
├── context/
├── App.js
└── index.js


##  API Integration
All backend requests are handled in `/src/services/api.js`.

Example:
```javascript
import axios from "axios";

const API_BASE = "https://api.myfarmstead.link/api";

export const login = (data) => axios.post(`${API_BASE}/auth/login`, data);
export const signup = (data) => axios.post(`${API_BASE}/auth/signup`, data);
export const getProduction = (token) =>
  axios.get(`${API_BASE}/production`, {
    headers: { Authorization: `Bearer ${token}` },
  });
 
 Authentication Flow using JWT tokens (stored securely)

Owner Dashboard: View production data, prices, and manage workers

Manager Dashboard: Log daily production and view farm updates

Responsive Design: Tailwind ensures clean UI on all devices