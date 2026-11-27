 <div align="center">

# ⏱️ Timestamp Microservice

### Node.js • Express.js • REST API

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![freeCodeCamp](https://img.shields.io/badge/freeCodeCamp-0A0A23?style=for-the-badge&logo=freecodecamp&logoColor=white)](https://www.freecodecamp.org/)

A simple REST API that converts dates into Unix timestamps and UTC date strings.

</div>

---

## 📌 About the Project

This project is part of the **freeCodeCamp Back End Development and APIs Certification**.

The Timestamp Microservice accepts date inputs through API endpoints and returns their Unix timestamp and UTC representation in JSON format.

## ✨ Features

- Accepts date strings and Unix timestamps.
- Returns Unix timestamps in milliseconds.
- Converts dates into UTC format.
- Returns the current date and time when no date is provided.
- Handles invalid date inputs.

## 🛠️ Technologies Used

<div align="center">

| Technology | Purpose |
|:---:|:---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| JavaScript | Application logic |
| REST API | API communication |

</div>

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/fatima-rizwan/build-a-timestamp-microservice.git
```

Navigate to the project directory:

```bash
cd build-a-timestamp-microservice
```

Install dependencies:

```bash
npm install
```

Start the server:

```bash
npm start
```

The application runs at:

```text
http://localhost:8000
```

## 🔗 API Endpoints

| Endpoint | Description |
|:---|:---|
| `/api` | Returns the current timestamp |
| `/api/1451001600000` | Accepts a Unix timestamp |
| `/api/2015-12-25` | Accepts a date string |
| `/api/invalid-date` | Returns an invalid date error |

## 📤 Example Response

```json
{
  "unix": 1451001600000,
  "utc": "Fri, 25 Dec 2015 00:00:00 GMT"
}
```

Invalid date response:

```json
{
  "error": "Invalid Date"
}
```

---

<div align="center">

### 🎓 Certification Project

Built with ❤️ by **Fatima Rizwan**

[GitHub Profile](https://github.com/fatima-rizwan)

</div>
