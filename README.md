# Quiz Maker - Online Testing Tool

A comprehensive web-based quiz application that allows administrators to create and manage quizzes, while students can take quizzes and view their results.

## 🚀 Features

### For Administrators
- **Admin Authentication**: Secure login system for administrators
- **Quiz Management**: Create, edit, and delete quizzes
- **Question Management**: Add multiple choice questions with correct answers
- **Student Management**: View student performance and statistics
- **Dashboard**: Overview of quiz activity and student results

### For Students
- **Student Authentication**: Secure registration and login system
- **Quiz Taking**: Interactive quiz interface with timer support
- **Instant Results**: View scores and detailed performance analysis
- **Progress Tracking**: Personal dashboard showing quiz history

## 📁 Project Structure

```
quiz-maker/
├── pages/                  # HTML pages
│   ├── admin-login.html    # Admin login page
│   ├── admin-panel.html    # Admin dashboard
│   ├── quiz.html           # Quiz taking interface
│   ├── result.html         # Results display page
│   ├── signup.html         # Student registration
│   ├── student-login.html  # Student login page
│   └── student-panel.html  # Student dashboard
├── script/                 # JavaScript files
│   ├── admin-login.js      # Admin login functionality
│   ├── admin-panel.js      # Admin dashboard logic
│   ├── main.js             # Main application logic
│   ├── quiz.js             # Quiz taking logic
│   ├── result.js           # Results processing
│   ├── signin.js           # Student login functionality
│   ├── signup.js           # Student registration logic
│   └── student-panel.js    # Student dashboard logic
├── style/                  # CSS stylesheets
│   ├── adminPanel.css      # Admin panel styling
│   ├── form.css            # Form styling
│   ├── quiz.css            # Quiz interface styling
│   └── studentPanel.css    # Student panel styling
├── images/                 # Image assets
└── README.md               # This file
```

## 🛠️ Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Custom CSS with responsive design
- **Storage**: Local Storage for data persistence
- **Authentication**: Client-side authentication system

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional, but recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/hemant3991/quiz-maker.git
   cd quiz-maker
   ```

2. **Open the application**
   - Option 1: Open `pages/admin-login.html` directly in your browser
   - Option 2: Use a local web server for better development experience

   Using Python:
   ```bash
   python -m http.server 8000
   ```

   Using Node.js:
   ```bash
   npx serve .
   ```

3. **Access the application**
   - Admin Panel: `http://localhost:8000/pages/admin-login.html`
   - Student Login: `http://localhost:8000/pages/student-login.html`

## 📖 Usage

### Administrator Access
1. Navigate to the admin login page
2. Enter admin credentials (default: admin/admin)
3. Create quizzes with multiple choice questions
4. Manage questions and view student statistics

### Student Access
1. Register for a new account or login with existing credentials
2. Browse available quizzes
3. Take quizzes with real-time feedback
4. View results and performance analytics

## 🔧 Configuration

### Default Admin Credentials
- Username: `admin`
- Password: `admin`

**Note**: Change these credentials in production environment.

### Customization
- Modify CSS files in the `style/` directory to change the appearance
- Update JavaScript files in the `script/` directory to add new features
- Add new pages to the `pages/` directory for additional functionality

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🐛 Issues

If you encounter any issues or have suggestions, please:
1. Check existing issues
2. Create a new issue with detailed description
3. Include steps to reproduce the problem

## 📞 Support

For support and questions:
- Create an issue in the repository
- Check the documentation for common solutions

## 🔄 Version History

- **v1.0.0** - Initial release with basic quiz functionality
- Admin and student authentication
- Quiz creation and management
- Results tracking and display

---

**Built with ❤️ for educational purposes**
