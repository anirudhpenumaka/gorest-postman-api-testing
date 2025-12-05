# GoRest CRUD – Test Cases  
API Under Test: **GoRest Public API – Users Endpoint**  
Base URL: `https://gorest.co.in/public/v2/users`

---

## 🔐 Pre-Conditions
- Valid **Personal Access Token** generated from GoRest.
- Token saved in Postman Environment as `gorestToken`.
- Collection Authorization set to `Bearer Token`.

---

# 1️⃣ POST – Create User

| TC # | Test Case Description | Input | Expected Result |
|------|------------------------|--------|------------------|
| TC01 | Validate successful user creation | Valid JSON body with random email | Status **201**, response contains correct name, gender, status |
| TC02 | Validate email uniqueness | Same email twice | Status **422**, error message for duplicate email |
| TC03 | Validate request without token | Remove Authorization | Status **401 Unauthorized** |

---

# 2️⃣ GET – Retrieve User

| TC # | Test Case Description | Input | Expected Result |
|------|------------------------|--------|------------------|
| TC04 | Fetch user by valid ID | Valid `userId` | Status **200**, user details returned |
| TC05 | Fetch user by invalid ID | ID = 999999 | Status **404 Not Found** |
| TC06 | Fetch user without token | Remove Authorization | Status **401 Unauthorized** |

---

# 3️⃣ PUT – Update User

| TC # | Test Case Description | Input | Expected Result |
|------|------------------------|--------|------------------|
| TC07 | Update user details successfully | Valid updated JSON | Status **200**, updated fields reflected |
| TC08 | Update with invalid email format | Wrong email string | Status **422**, email validation error |
| TC09 | Update a deleted user | Deleted `userId` | Status **404 Not Found** |

---

# 4️⃣ DELETE – Delete User

| TC # | Test Case Description | Input | Expected Result |
|------|------------------------|--------|------------------|
| TC10 | Delete existing user | Valid `userId` | Status **204 No Content** |
| TC11 | Delete same user again | Same ID | Status **404 Not Found** |
| TC12 | Delete without Authorization | No token | Status **401 Unauthorized** |

---

# 🧪 Automation Behavior Notes
- `userId` automatically saved after POST request.
- `userId` is cleared after DELETE.
- All requests inherit `Bearer {{gorestToken}}`.

---

# 📌 Final Expected Flow (Successful Run)

1. **POST** user → ID saved  
2. **GET** user → details returned  
3. **PUT** user → updated  
4. **DELETE** user → removed  

---

# ✔ End of Test Case Document
This file is included under:

