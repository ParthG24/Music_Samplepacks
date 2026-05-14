# Full-Stack Music Sample E-commerce Platform

A professional, full-stack e-commerce solution designed for music producers to browse, preview, and purchase high-quality sample packs. This project demonstrates a robust integration of modern web technologies, secure payment processing, and interactive 3D visualizations.

---

## Technical Highlights

- **Interactive 3D Visualizations**: Leveraged **Three.js** and **React Three Fiber** to create immersive 3D product previews, enhancing user engagement and modernizing the traditional e-commerce interface.
- **Secure Payment Orchestration**: Integrated **Cashfree PG** for seamless INR transactions, featuring server-side order creation, status verification, and automatic USD-to-INR currency conversion.
- **Asynchronous Workflow**: Implemented **Python threading** for non-blocking operations, ensuring high performance during post-purchase tasks like automated email delivery.
- **Real-time Authentication**: Utilized **Firebase Authentication** for secure user onboarding and session management, coupled with a custom backend verification layer for enhanced security.
- **Automated Digital Delivery**: Integrated **SendGrid API** to provide instant, automated delivery of digital assets via email upon successful payment confirmation.

---

## Tech Stack

### Frontend
- **Framework**: React.js (Vite)
- **3D Graphics**: Three.js, @react-three/fiber, @react-three/drei
- **Styling**: CSS3 (Glassmorphism & Responsive Design)
- **State Management**: React Hooks & Context API
- **Routing**: React Router DOM

### Backend
- **Environment**: Python / Flask
- **Security**: Firebase Admin SDK
- **Database**: Google Cloud Firestore (NoSQL)
- **Communication**: SendGrid (Email Service)
- **Payments**: Cashfree Payment Gateway SDK

---

## Key Features

### User Experience & Security
- **JWT-based Auth**: Secure login and signup powered by Firebase.
- **Responsive UI**: Fully optimized for mobile, tablet, and desktop viewing.
- **Glassmorphism Design**: Modern, premium aesthetic with subtle animations and micro-interactions.

### E-commerce Engine
- **Dynamic Product Catalog**: Filterable music packs with real-time audio previews.
- **Shopping Cart**: Persistent cart management with real-time price calculations.
- **Payment Gateway**: Integrated checkout flow with support for UPI, Cards, and Netbanking.

### Performance & Scalability
- **Decoupled Architecture**: Independent frontend and backend for better maintainability and scalability.
- **Cloud-Ready**: Configuration optimized for deployment on platforms like Render, Netlify, and Firebase.
- **Optimized Assets**: Lazy loading for images and 3D models to improve initial page load times.

---

## Project Structure

```text
├── backend/
│   ├── app.py                # Main Flask API with Payment & Email logic
│   ├── setup_firebase.py     # Firebase initialization script
│   ├── requirements.txt      # Backend dependencies
│   └── .env.example          # Environment configuration template
├── src/
│   ├── components/           # Reusable UI & 3D components
│   ├── pages/                # Main application views (Store, Cart, Auth)
│   ├── services/             # API communication layer
│   ├── data/                 # Product and static data definitions
│   └── firebase-config.js    # Client-side Firebase setup
└── public/                   # Static assets (3D Models, Samples, Images)
```

---

## Installation & Setup

### 1. Backend Configuration
1. Navigate to the `backend` directory.
2. Install dependencies: `pip install -r requirements.txt`
3. Configure `.env` with your Firebase, Cashfree, and SendGrid credentials.
4. Run the server: `python app.py` (Defaults to port 5000)

### 2. Frontend Configuration
1. Navigate to the project root.
2. Install dependencies: `npm install`
3. Start the development server: `npm run dev`
4. Access the application at `http://localhost:5173`

---

## Future Enhancements
- **Seller Dashboard**: Interface for creators to upload and manage their own sample packs.
- **Advanced Filtering**: Search by BPM, Key, and Genre using Algolia or Elasticsearch.
- **User Profiles**: Order history and "My Downloads" section for persistent access to purchased assets.
- **Social Integration**: Ability for users to review and rate sample packs.

---

## License
Distributed under the MIT License. See `LICENSE` for more information.
