# Lost & Found Management System

A full-stack web application that helps users report, search, and recover lost items through a centralized digital platform. Users can post lost or found item reports, upload images, and browse listings to reconnect owners with their belongings.

## Features

* Report lost items with detailed descriptions
* Report found items with image uploads
* Browse all lost and found listings
* Upload item images using Cloudinary
* Responsive user interface
* RESTful API architecture
* MongoDB database integration
* Real-time item management

## Tech Stack

### Frontend

* React 19
* Vite
* React Router DOM
* Axios
* React Icons

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* Cloudinary
* Multer
* CORS
* Dotenv

## Project Structure

```text
lost-and-found-v-sem/
│
├── Frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── BackEnd/
│   ├── config/
│   ├── middleware/
│   ├── models/
│   ├── schemas/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
└── README.md
```

## Installation

### Clone the Repository

```bash
git clone https://github.com/abinavdev/lost-and-found-v-sem.git
cd lost-and-found-v-sem
```

### Backend Setup

```bash
cd BackEnd
npm install
npm run dev
```

### Frontend Setup

```bash
cd Frontend
npm install
npm run dev
```

## Environment Variables

Create a `.env` file inside the `BackEnd` directory.

```env
MONGO_URI=your_mongodb_connection_string

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

PORT=5000
```

## Future Enhancements

* User Authentication & Authorization
* Item Claim Verification Workflow
* Advanced Search and Filtering
* Email Notifications
* Admin Dashboard
* User Profiles
* Mobile Application

## Learning Outcomes

This project helped strengthen practical knowledge in:

* Full-Stack Web Development
* REST API Development
* MongoDB Database Design
* Cloud Storage Integration
* React Application Architecture
* File Upload Handling
* Git & GitHub Workflow

## Author

**Abinav A D**

GitHub: https://github.com/abinavdev
