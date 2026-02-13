# Certify - Secure Certificate Verification System

Certify is a secure, tamper-proof certificate generation and verification system. It allows institutions to issue certificates that are cryptographically secured and verifiable by third parties through a public portal.

## Problem Statement

Educational and training certificates are often forged or tampered with, making verification difficult and unreliable. This project addresses this by implementing a system where certificates are issued with unique identifiers and QR codes linked to a secure backend, ensuring authenticity.

## Features

- **Secure Certificate Issuance**: Generate PDF certificates with unique IDs and QR codes.
- **Tamper-Proof Verification**: Public verification portal to validate certificates via QR code scanning or ID entry.
- **Bulk Generation**: Support for bulk certificate generation via Excel (`.xlsx`) upload.
- **Admin Dashboard**: Manage students, batches, and certificate templates.
- **Authentication**: Secure login for administrators using Google OAuth and JWT.
- **Cloud Integration**:
  - **Firebase**: For authentication and file storage.
  - **MongoDB**: For storing student records and certificate metadata.

## Tech Stack

### Frontend

- **Framework**: React (Vite)
- **Styling**: CSS (Custom styles)
- **State Management & Routing**: React Router
- **HTTP Client**: Axios
- **Authentication**: Firebase Auth, Google OAuth (`@react-oauth/google`), JWT Decode

### Backend

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (Mongoose)
- **PDF Generation**: PDFKit
- **QR Codes**: `qrcode` package
- **File Handling**: Multer (uploads), XLSX (Excel parsing)
- **Authentication**: Firebase Admin SDK, JWT

## Project Structure

```
Certify/
├── Frontend/          # React + Vite application
│   ├── src/
│   │   ├── config/    # Firebase config
│   │   ├── pages/     # React pages (Dashboard, Login, Verify)
│   │   ├── services/  # API services
│   │   └── App.jsx
│   └── package.json
├── Backend/           # Express + Node.js application
│   ├── src/
│   │   ├── config/    # DB and Firebase Admin config
│   │   ├── controllers/
│   │   ├── models/    # Mongoose models
│   │   ├── routes/    # API routes
│   │   └── server.js
│   └── package.json
└── README.md
```

### System Architecture

```mermaid
graph TD
    User((User))
    subgraph Frontend ["Frontend (React + Vite)"]
        UI[User Interface]
        Auth_FE[Auth Service]
        API_FE[API Service]
    end

    subgraph Backend ["Backend (Node.js + Express)"]
        Server[Server Entry]
        Routes[Routes]
        Controllers[Controllers]
        Services_BE[Services]
    end

    subgraph External ["External Services"]
        Firebase["Firebase (Auth & Storage)"]
        MongoDB[(MongoDB)]
    end

    User --> UI
    UI --> Auth_FE
    UI --> API_FE

    Auth_FE -- Authenticate --> Firebase
    API_FE -- HTTP Requests --> Routes

    Routes --> Controllers
    Controllers --> Services_BE

    Services_BE -- Query --> MongoDB
    Services_BE -- Verify Token --> Firebase
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB Database (Local or Atlas)
- Firebase Project (for Auth and Storage)

### 1. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd Backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the `Backend` directory with the following variables:
   ```env
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   # Add your Firebase Admin SDK credentials path if required
   # FIREBASE_SERVICE_ACCOUNT_PATH=path/to/serviceAccountKey.json
   ```
4. Start the server:
   ```bash
   npm run dev
   ```

### 2. Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd Frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the `Frontend` directory with your Firebase configuration:

   ```env
   VITE_FIREBASE_API_KEY=your_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
   VITE_FIREBASE_APP_ID=your_app_id
   VITE_FIREBASE_MEASUREMENT_ID=your_measurement_id

   # API URL
   VITE_API_URL=http://localhost:5000
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

## Usage

1. **Admin Login**: Log in to the dashboard using authentication provided by Firebase/Google.
2. **Dashboard**: Navigate through the admin panel to manage batches and students.
3. **Upload Data**: Use the bulk upload feature to import student data via Excel (`.xlsx`).
4. **Generate Certificates**: Select a certificate template and generate certificates for the selected students or batch.
5. **Verify**: Use the generated QR code or manual ID entry on the verification portal to confirm the validity of a certificate.

## License

This project is licensed under the ISC License.
