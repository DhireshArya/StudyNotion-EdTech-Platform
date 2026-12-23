<a name="readme-top"></a>

<div align="center">

<h1>StudyNotion: The Ed-Tech Platform</h1>

<p>A full-stack educational platform built using the MERN Stack.</p>

<a href="https://github.com/DhireshArya/StudyNotion-EdTech-Platform">
<img src="https://img.shields.io/github/stars/DhireshArya/StudyNotion-EdTech-Platform?style=for-the-badge" alt="Stars"/>
</a>

<a href="https://github.com/DhireshArya/StudyNotion-EdTech-Platform/network/members">
<img src="https://img.shields.io/github/forks/DhireshArya/StudyNotion-EdTech-Platform?style=for-the-badge" alt="Forks"/>
</a>

<a href="https://github.com/DhireshArya/StudyNotion-EdTech-Platform/graphs/contributors">
<img src="https://img.shields.io/github/contributors/DhireshArya/StudyNotion-EdTech-Platform?style=for-the-badge" alt="Contributors"/>
</a>

<br><br>

<b><i>If you appreciate this project, please give it a ⭐.</i></b>

</div>

<hr>

## Table of Contents

- [About The Project](#about-the-project)
- [Features](#features)
- [Built With](#built-with)
- [Getting Started](#getting-started)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Connect With Me](#connect-with-me)

---

## About The Project

StudyNotion is a fully functional ed-tech platform that enables
users to create, consume, and rate educational content.

The platform is built using the MERN stack, which includes
MongoDB, Express.js, React.js, and Node.js.

StudyNotion aims to provide:

- A seamless and interactive learning experience for students.
- A platform for instructors to create and manage courses.
- A secure authentication and authorization system.
- A centralized dashboard for students and instructors.
- An integrated payment system for course purchases.

---

## Features

### Student Features

- Student registration and login
- Explore and purchase courses
- Access enrolled courses
- Track learning progress
- Rate and review courses
- Manage profile and account settings

### Instructor Features

- Instructor registration and login
- Create and manage courses
- Upload course videos and educational content
- Manage course sections and subsections
- View student ratings and reviews
- Access instructor dashboard

### Authentication and Security

- JWT-based authentication
- Password hashing using bcrypt
- Email verification using OTP
- Forgot password and reset password
- Role-based authorization
- Protected routes

### Additional Features

- Razorpay payment integration
- Cloudinary media storage
- Responsive user interface
- Redux state management
- RESTful APIs
- Email notifications

<p align="right">(<a href="#readme-top">Back to top</a>)</p>

---

## Built With

[![JavaScript][JavaScript]][JavaScript-url]
[![CSS][CSS]][CSS-url]
[![Tailwind CSS][Tailwind CSS]][Tailwind-url]
[![React.js][React.js]][React-url]
[![Node.js][Node.js]][Node-url]
[![Express.js][Express.js]][Express-url]
[![MongoDB][MongoDB]][MongoDB-url]
[![Cloudinary][Cloudinary]][Cloudinary-url]
[![Redux][Redux]][Redux-url]
[![Razorpay][Razorpay]][Razorpay-url]

<p align="right">(<a href="#readme-top">Back to top</a>)</p>

---

## Getting Started

Follow the steps below to run this project on your local machine.

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB or MongoDB Atlas
- Git

You will also need credentials for:

- Cloudinary
- Razorpay
- Email service

---

## Installation

### Step 1: Clone the repository

```bash
git clone https://github.com/DhireshArya/StudyNotion-EdTech-Platform.git
```

### Step 2: Open the project directory

```bash
cd StudyNotion-EdTech-Platform
```

### Step 3: Navigate to the backend directory

```bash
cd server
```

### Step 4: Configure backend environment variables

Create a `.env` file inside the `server` directory.

Add the required environment variables for:

- MongoDB
- JWT
- Cloudinary
- Razorpay
- Email service

Use the `.env.sample` file as a reference where applicable.

### Step 5: Install backend dependencies

```bash
npm install
```

### Step 6: Navigate back to the root directory

```bash
cd ..
```

### Step 7: Configure frontend environment variables

Create a `.env` file in the root directory.

Add the required frontend environment variables using
the `.env.sample` file as a reference.

### Step 8: Install frontend dependencies

```bash
npm install
```

### Step 9: Run the project

```bash
npm run dev
```

Open the application in your browser using the local URL
displayed in the terminal.

<p align="right">(<a href="#readme-top">Back to top</a>)</p>

---

## Project Structure

```text
StudyNotion-EdTech-Platform/
│
├── public/
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── mail/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── index.js
│   └── package.json
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── data/
│   ├── hooks/
│   ├── pages/
│   ├── reducer/
│   ├── services/
│   ├── slices/
│   ├── utils/
│   ├── App.jsx
│   └── index.js
│
├── .env.sample
├── .gitignore
├── package.json
├── README.md
└── tailwind.config.js
```

---

## Connect With Me

### Dhiresh Arya

- **GitHub:** [DhireshArya](https://github.com/DhireshArya)
- **LinkedIn:** [Dhiresh Arya](https://www.linkedin.com/in/dhiresh-arya-66b21442b/)
- **Location:** Pune, Maharashtra, India

[![GitHub](https://img.shields.io/badge/GitHub-DhireshArya-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DhireshArya)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dhiresh%20Arya-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhiresh-arya-66b21442b/)

---

## Acknowledgements

This project is based on the original StudyNotion project.

Credit to the original project and its contributors for
the initial implementation.

---

## Happy Coding 👨‍💻

<p align="right">(<a href="#readme-top">Back to top</a>)</p>

<!-- Technology Badges -->

[JavaScript]: https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black
[JavaScript-url]: https://developer.mozilla.org/en-US/docs/Web/JavaScript

[CSS]: https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white
[CSS-url]: https://developer.mozilla.org/en-US/docs/Web/CSS

[Tailwind CSS]: https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white
[Tailwind-url]: https://tailwindcss.com/

[React.js]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[React-url]: https://react.dev/

[Node.js]: https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white
[Node-url]: https://nodejs.org/

[Express.js]: https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white
[Express-url]: https://expressjs.com/

[MongoDB]: https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white
[MongoDB-url]: https://www.mongodb.com/

[Cloudinary]: https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white
[Cloudinary-url]: https://cloudinary.com/

[Redux]: https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white
[Redux-url]: https://redux.js.org/

[Razorpay]: https://img.shields.io/badge/Razorpay-0C2451?style=for-the-badge&logo=razorpay&logoColor=white
[Razorpay-url]: https://razorpay.com/
