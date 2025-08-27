Add School (POST /addSchool)

Payload:

{
  "name": "ABC Public School",
  "address": "123 Main Street",
  "latitude": 28.6139,
  "longitude": 77.2090
}


Response:

{
  "message": "School added successfully",
  "schoolId": 1
}

//**************************///

List Schools (GET /listSchools?latitude=28.61&longitude=77.20)

Response:

[
  {
    "id": 1,
    "name": "ABC Public School",
    "address": "123 Main Street",
    "latitude": 28.6139,
    "longitude": 77.2090,
    "distance": "0.49 km"
  }
]

/*************\

# 📘 School Management API

A simple **Node.js + Express + MySQL** REST API to manage school data.  
This project allows users to:

- ➕ Add new schools (`/addSchool`)
- 📍 Retrieve schools sorted by proximity to a given location (`/listSchools`)

---

## 🚀 Features
- Add schools with **name, address, latitude, longitude**
- Fetch all schools sorted by **geographical distance** (Haversine formula)
- Input validation for required fields
- Uses **MySQL** as database
- Easy testing with **Postman**

---

## 📂 Project Structure
school-management-api/
│── server.js # Main Express server
│── db.js # MySQL database connection
│── .env # Environment variables
│── package.json # Dependencies & scripts

yaml
Copy code

---

## ⚙️ Setup Instructions

### 1. Clone Repo & Install Dependencies
```bash
git clone https://github.com/surya21102003/school-management-api.git
cd school-management-api
npm install