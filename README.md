# Task Manager

A full-stack task management application built with the MERN stack, designed to help users organize, track, and manage their daily tasks efficiently.

## Features

* Secure user authentication and authorization
* Create, edit, and delete tasks
* Mark tasks as completed or favorite
* Search and filter tasks
* User-specific task management
* Responsive and intuitive interface

## Tech Stack

* **Frontend:** React.js
* **Backend:** Node.js, Express.js
* **Database:** MongoDB
* **Authentication:** JWT
* **API:** REST

## Getting Started

### Prerequisites

* Node.js
* MongoDB

### Installation

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

### Run Locally

```bash
npm run dev
```

The application will start in development mode.

## Project Structure

```text
task-manager/
├── client/          # React frontend
├── server/          # Express backend
├── package.json
└── README.md
```

## License

This project is licensed under the MIT License.
