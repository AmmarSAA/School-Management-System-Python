# 🏫 School Management System

A modern, offline-first desktop application for managing school operations, built with Python, PyQt5, and MongoDB.

[![Python Version](https://img.shields.io/badge/Python-3.13+-blue.svg)](https://www.python.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4.0+-green.svg)](https://www.mongodb.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
<!--[![PyQt5](https://img.shields.io/badge/PyQt5-5.x-green.svg)](https://pypi.org/project/PyQt5/)-->

> **Note:** Screenshots and demo GIFs will be added soon to showcase the application's interface and key features.

## ✨ Key Features

### Core Management
- 🎒 **Student Management** - Complete student registration, profile management, and academic tracking
- 👩‍🏫 **Teacher Records** - Comprehensive staff database with qualifications and assignments
- 📚 **Class & Subject Management** - Organize classes, subjects, and teacher assignments
- 🕒 **Scheduling System** - Create and manage timetables for classes and teachers

### Operations
- 📋 **Attendance Tracking** - Daily attendance marking with detailed reports
- 💰 **Fee Management** - Track tuition payments, generate receipts, and manage outstanding balances
- 📊 **Report Generation** - Comprehensive reports for students, classes, attendance, and finances
- 🔍 **Search & Filter** - Advanced search capabilities across all modules

### Technical Features
- 💾 **Offline-First Design** - Full functionality without internet connection
- 🗄️ **Local Database** - MongoDB for reliable, flexible data storage
- 🖥️ **Native Desktop UI** - Clean, responsive interface built with PyQt5
- 📤 **Data Export** - Export reports to PDF, Excel, and other formats
- 🔄 **Backup & Restore** - Automated backup system for data protection

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Backend** | Python 3.8+ | Core application logic |
| **GUI Framework** | PyQt5 | Cross-platform desktop interface |
| **Database** | MongoDB | Local NoSQL data storage |
| **Packaging** | PyInstaller | Standalone executable creation |

## 📁 Project Architecture

```
school_management_system/
├── 📄 main.py                    # Application entry point
├── 📁 config/                    # Configuration management
│   ├── 📄 settings.py           # Application settings
│   └── 📄 database_config.py    # Database configuration
├── 📁 db/                       # Database layer
│   ├── 📄 connection.py         # MongoDB connection handler
│   ├── 📄 models.py             # Data models
│   └── 📄 migrations.py         # Database migrations
├── 📁 gui/                      # User interface components
│   ├── 📁 windows/              # Main application windows
│   ├── 📁 widgets/              # Custom UI widgets
│   ├── 📁 dialogs/              # Dialog boxes
│   └── 📄 styles.qss            # Qt stylesheets
├── 📁 services/                 # Business logic layer
│   ├── 📄 student_service.py    # Student operations
│   ├── 📄 teacher_service.py    # Teacher operations
│   ├── 📄 attendance_service.py # Attendance management
│   └── 📄 fee_service.py        # Fee management
├── 📁 utils/                    # Utility functions
│   ├── 📄 validators.py         # Input validation
│   ├── 📄 helpers.py           # General helpers
│   └── 📄 report_generator.py   # Report generation
├── 📁 assets/                   # Static resources
│   ├── 📁 icons/               # Application icons
│   └── 📁 images/              # Images and graphics
├── 📁 logs/                     # Application logs
├── 📁 backups/                  # Database backups
├── 📁 exports/                  # Generated reports
├── 📄 requirements.txt          # Python dependencies
└── 📄 README.md                # This file
```

## 🚀 Quick Start

### Prerequisites

- **Python 3.8 or higher** - [Download Python](https://www.python.org/downloads/)
- **MongoDB 4.0+** - [Install MongoDB](https://www.mongodb.com/try/download/community)
- **Git** (optional) - For cloning the repository

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/AmmarSAA/school_management_system_python.git
   cd school_management_system
   ```

2. **Set up Python environment**
   ```bash
   # Create virtual environment
   python -m venv venv
   
   # Activate virtual environment
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Start MongoDB**
   ```bash
   # Make sure MongoDB is running locally
   # Default connection: mongodb://localhost:27017/
   ```

5. **Run the application**
   ```bash
   python main.py
   ```

### First Launch

1. The application will automatically create the necessary database collections
2. Use the setup wizard to configure initial settings
3. Create your first admin user account
4. Start adding students, teachers, and classes!

## 📦 Building Executable

To create a standalone executable for distribution:

### Windows
```bash
# Install PyInstaller if not already installed
pip install pyinstaller

# Build executable
pyinstaller --onefile --windowed --add-data "assets;assets" --add-data "config;config" main.py

# Output will be in dist/ folder
```

### macOS
```bash
pyinstaller --onefile --windowed --add-data "assets:assets" --add-data "config:config" main.py
```

### Linux
```bash
pyinstaller --onefile --add-data "assets:assets" --add-data "config:config" main.py
```

## 🔧 Configuration

The application can be configured through `config/settings.py`:

```python
# Database settings
DATABASE_HOST = "localhost"
DATABASE_PORT = 27017
DATABASE_NAME = "school_management"

# Application settings
BACKUP_INTERVAL_HOURS = 24
MAX_STUDENTS_PER_CLASS = 50
DEFAULT_ACADEMIC_YEAR = "2024-2025"
```

## 📖 Usage Guide

### Managing Students
- Navigate to **Students** → **Add New Student**
- Fill in required information: name, ID, class, contact details
- Upload student photo (optional)
- Assign to classes and subjects

### Recording Attendance
- Go to **Attendance** → **Mark Attendance**
- Select class and date
- Mark present/absent for each student
- Generate attendance reports

### Fee Management
- Access **Fees** → **Fee Collection**
- Record payments with receipt generation
- Track outstanding balances
- Generate fee reports

### Generating Reports
- Visit **Reports** section
- Choose report type (Student, Class, Attendance, Financial)
- Set date range and filters
- Export to PDF or Excel

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow PEP 8 style guidelines
- Write unit tests for new features
- Update documentation as needed
- Test on multiple platforms when possible

## 🐛 Troubleshooting

### Common Issues

**MongoDB Connection Error**
```
Solution: Ensure MongoDB is running locally on port 27017
Check: mongod --version
```

**Missing Dependencies**
```
Solution: Reinstall requirements
Command: pip install -r requirements.txt --force-reinstall
```

**PyQt5 Import Error**
```
Solution: Install PyQt5 specifically
Command: pip install PyQt5==5.15.7
```

## 🗺️ Roadmap

### Version 2.0 (Coming Soon)
- 🔐 **User Authentication** - Role-based access control
- 📱 **Mobile App Integration** - Companion mobile app
- ☁️ **Cloud Sync** - Optional cloud backup and sync
- 📊 **Advanced Analytics** - Detailed performance analytics
- 🌐 **Multi-language Support** - Internationalization

### Future Enhancements
- 📧 **Email Notifications** - Automated parent notifications
- 💬 **Communication Module** - In-app messaging system
- 📚 **Library Management** - Book tracking and lending
- 🏆 **Exam Management** - Test creation and grading
- 📈 **Performance Tracking** - Student progress analytics

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Ammar SAA**
- GitHub: [@AmmarSAA](https://github.com/AmmarSAA)
- Project Link: [School Management System](https://github.com/AmmarSAA/school_management_system_python)

## 🙏 Acknowledgments

- PyQt5 community for excellent documentation
- MongoDB team for robust database solutions
- Python community for continuous support
- Contributors and testers who help improve this project

---

⭐ **Star this repository if you find it helpful!** ⭐