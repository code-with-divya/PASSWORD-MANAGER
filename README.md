# PassOP - Password Manager

PassOP is a modern, secure password management solution designed to help you keep track of your digital credentials safely and efficiently. Built with the latest web technologies, PassOP provides a user-friendly interface while maintaining high security standards.

## 🌟 Features

- **Local Password Storage**: All passwords are stored securely in your browser's localStorage
- **User Authentication**: Secure login and registration system
- **Password Management**: Add, edit, delete, and view stored passwords
- **Copy to Clipboard**: Quick copy functionality for websites, usernames, and passwords
- **Password Visibility Toggle**: Show/hide password functionality
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Real-time Updates**: Instant feedback for all actions
- **Dark Theme**: Modern dark theme with green accents

## 📸 Screenshots

 ### Login Page
<img width="750" height="635" alt="login page1" src="https://github.com/user-attachments/assets/0f62f5a1-889a-4b82-9505-9f484abc5dfd" />

 

*Secure login interface with email and password*

 ### Register Page
<img width="1330" height="612" alt="register" src="https://github.com/user-attachments/assets/b0b709fe-e688-4987-a820-6a3fe1c93dd7" />


*User registration with email and password*

### Dashboard
<img width="1334" height="647" alt="Screenshot 2025-08-31 105946" src="https://github.com/user-attachments/assets/b99f6a7e-9b2c-4f10-8397-a152bbae5f66" />


*Main dashboard showing stored passwords and management interface*
 
### About Page
<img width="1342" height="628" alt="Screenshot 2025-08-31 110034" src="https://github.com/user-attachments/assets/0e8ce453-e103-4dff-92e9-f1c434026598" />


*Information about PassOP and its features*

 ### Contact Page
<img width="1333" height="638" alt="contact" src="https://github.com/user-attachments/assets/182fcec1-c719-4fc7-a4ec-02e4c2942b2a" />


*Developer contact information and skills*

## 🛠️ Technology Stack

### Frontend
- React.js
- Tailwind CSS
- React Router
- React Toastify
- LocalStorage for data persistence

### Backend
- Node.js
- Express.js
- MongoDB
- bcrypt

## 🌍 Live Demo

The application is deployed and accessible online:
- Frontend: [https://password-manager-frontend.onrender.com](https://all-password-manager-app.netlify.app/)

## 🚀 Installation and Usage

### Prerequisites
- Node.js (v14 or higher)
- npm (v6 or higher)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/password-manager.git
cd password-manager
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Build for production:
```bash
npm run build
```

5. Preview the production build:
```bash
npm run preview
```

### Usage

1. Register a new account or login with existing credentials
2. Add, edit, or delete passwords as needed
3. Use the copy to clipboard functionality for quick access to credentials
4. Toggle password visibility as needed

## 🔒 Security Features

- Local storage for data persistence
- User authentication with localStorage
- Input validation and sanitization
- Error handling and logging
- Password visibility toggle for security

## 🚢 Deployment

### Frontend Deployment
The frontend is deployed on Render.com with the following configuration:
- Build Command: `npm run build`
- Publish Directory: `dist`

### Backend Deployment
The backend is deployed on Render.com as a Web Service with the following configuration:
- Build Command: `npm run render-build`
- Start Command: `npm start`
- Environment Variables:
  - `NODE_ENV=production`
  - `PORT=10000`
  - `MONGODB_URI=<your_mongodb_atlas_connection_string>`
  - `MONGODB_DB_NAME=password_manager`
  - `BCRYPT_SALT_ROUNDS=10`

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Developer

Created by [Divya Gawade](https://github.com/code-with-divya)

## 📞 Contact

- Email: divyagawade15@gmail.com
- GitHub: https://github.com/code-with-divya
- Portfolio: 

---

© 2025 PassOP. All rights reserved.
