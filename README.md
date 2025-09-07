# Resume Builder - MERN Stack Application

A full-stack resume builder platform built with the MERN stack (MongoDB, Express.js, React.js, Node.js) featuring real-time preview, version control, and PDF export capabilities.

## 🚀 Features

### Core Features
- **Authentication**: Secure JWT-based login/signup system
- **Template Selection**: Multiple professional resume templates
- **Live Preview**: Real-time resume preview as you edit
- **Version Control**: Save multiple versions with rollback capability
- **Dashboard**: Manage all resume versions with actions
- **PDF Export**: Download resumes as PDF files
- **Responsive Design**: Works on desktop and mobile devices

### Resume Sections
- Personal Information
- Education History
- Work Experience (with achievements)
- Skills (categorized)
- Projects (with technologies)
- Certifications
- Languages

## 🛠️ Tech Stack

### Frontend
- **React.js** - UI framework
- **Tailwind CSS** - Styling
- **React Router** - Navigation
- **React Hook Form** - Form management
- **jsPDF** - PDF generation
- **React Hot Toast** - Notifications
- **React Icons** - Icon library

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **Express Validator** - Input validation

## 📁 Project Structure

```
resume-maker/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   └── Resume.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── resume.js
│   │   └── templates.js
│   ├── middleware/
│   │   └── auth.js
│   ├── server.js
│   ├── package.json
│   └── env.example
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── forms/
│   │   │   │   ├── PersonalInfoForm.js
│   │   │   │   ├── EducationForm.js
│   │   │   │   ├── ExperienceForm.js
│   │   │   │   ├── SkillsForm.js
│   │   │   │   ├── ProjectsForm.js
│   │   │   │   ├── CertificationsForm.js
│   │   │   │   └── LanguagesForm.js
│   │   │   ├── Navbar.js
│   │   │   ├── PrivateRoute.js
│   │   │   ├── ResumeForm.js
│   │   │   └── ResumePreview.js
│   │   ├── contexts/
│   │   │   ├── AuthContext.js
│   │   │   └── ResumeContext.js
│   │   ├── pages/
│   │   │   ├── Login.js
│   │   │   ├── Register.js
│   │   │   ├── Dashboard.js
│   │   │   ├── TemplateSelector.js
│   │   │   └── ResumeBuilder.js
│   │   ├── App.js
│   │   ├── index.js
│   │   └── index.css
│   ├── package.json
│   ├── tailwind.config.js
│   └── postcss.config.js
├── package.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd resume-maker
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies
   npm install
   
   # Install backend dependencies
   cd backend
   npm install
   
   # Install frontend dependencies
   cd ../frontend
   npm install
   ```

3. **Environment Setup**
   ```bash
   # Copy environment example
   cd ../backend
   cp env.example .env
   
   # Edit .env file with your configuration
   nano .env
   ```

   **Required environment variables:**
   ```env
   PORT=5000
   NODE_ENV=development
   MONGODB_URI=mongodb://localhost:27017/resume-builder
   JWT_SECRET=your-super-secret-jwt-key
   FRONTEND_URL=http://localhost:3000
   ```

4. **Start the application**
   ```bash
   # From the root directory
   npm run dev
   
   # Or start separately:
   # Backend
   cd backend && npm run dev
   
   # Frontend
   cd frontend && npm start
   ```

## 📖 Usage

### Authentication
1. Register a new account or login with existing credentials
2. JWT tokens are automatically managed by the application

### Creating a Resume
1. Navigate to the Dashboard
2. Click "Choose Template" to select a resume template
3. Fill in your information in the form sections
4. Preview your resume in real-time
5. Save your resume (creates a new version)

### Managing Versions
- View all versions in the Dashboard
- Edit any version to create a new version
- Duplicate versions for experimentation
- Rollback to previous versions
- Delete unwanted versions

### PDF Export
- Click "Download PDF" in the resume builder
- PDF will be generated and downloaded automatically

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/profile` - Update user profile

### Resume Management
- `GET /api/resume` - Get all resume versions
- `GET /api/resume/latest` - Get latest resume
- `GET /api/resume/:version` - Get specific version
- `POST /api/resume` - Create new resume
- `PUT /api/resume/:version` - Update resume
- `DELETE /api/resume/:version` - Delete resume
- `POST /api/resume/:version/duplicate` - Duplicate resume
- `POST /api/resume/:version/rollback` - Rollback to version

### Templates
- `GET /api/templates` - Get all templates
- `GET /api/templates/:id` - Get specific template

## 🎨 Customization

### Adding New Templates
1. Add template data to `backend/routes/templates.js`
2. Create template-specific styling in `frontend/src/components/ResumePreview.js`
3. Update template selection logic

### Styling
- Modify `frontend/tailwind.config.js` for theme customization
- Update `frontend/src/index.css` for global styles
- Component-specific styles are in their respective files

## 🚀 Deployment

### Frontend (Vercel)
1. Connect your GitHub repository to Vercel
2. Set build command: `cd frontend && npm run build`
3. Set output directory: `frontend/build`
4. Add environment variables for API URL

### Backend (Render)
1. Connect your GitHub repository to Render
2. Set build command: `cd backend && npm install`
3. Set start command: `cd backend && npm start`
4. Add environment variables (MONGODB_URI, JWT_SECRET, etc.)

### Environment Variables for Production
```env
NODE_ENV=production
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/resume-builder
JWT_SECRET=your-production-jwt-secret
FRONTEND_URL=https://your-frontend-domain.vercel.app
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues or have questions:
1. Check the existing issues
2. Create a new issue with detailed description
3. Contact the maintainers

## 🔮 Future Enhancements

- [ ] AI-powered resume suggestions
- [ ] More resume templates
- [ ] Cover letter builder
- [ ] Resume analytics
- [ ] Collaboration features
- [ ] Advanced PDF customization
- [ ] Integration with job boards
- [ ] Resume scoring and optimization

---

**Built with ❤️ using the MERN stack**

