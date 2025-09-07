# Blood Donation Management System

A comprehensive web application for managing blood donation activities, connecting donors with hospitals, and tracking blood inventory in real-time.

## 🚀 Features

### For Donors
- **User Registration**: Complete registration with personal details, medical history, and photo upload
- **Profile Management**: View and update personal information, donation history, and emergency contacts
- **Donation Tracking**: Record and track all blood donation activities
- **Certificate Generation**: Generate donation certificates and history reports
- **Blood Request System**: Request blood when needed

### For Hospitals
- **Hospital Dashboard**: Comprehensive dashboard with real-time statistics and quick actions
- **Donor Eligibility Checker**: Verify donor eligibility before blood donation
- **Inventory Management**: Track and update blood stock levels with critical alerts
- **Donation Recording**: Record new donations and update inventory automatically
- **Donor Search**: Advanced search and filtering of donor database
- **Request Management**: Approve, reject, or fulfill blood requests

### Analytics & Statistics
- **Real-time Analytics**: Blood group distribution, donation trends, and inventory status
- **Monthly Reports**: Accurate monthly donation statistics for the current year
- **Critical Alerts**: Automatic notifications for low blood inventory
- **Performance Metrics**: Track system performance and user engagement

## 🛠️ Technology Stack

- **Backend**: Django 4.2.23
- **Database**: SQLite (development) / PostgreSQL (production)
- **Frontend**: HTML5, CSS3, Bootstrap 5, JavaScript
- **Authentication**: Django's built-in authentication system
- **File Uploads**: Django's file handling system
- **Email**: Django's email backend (configurable)

## 📋 Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Git

## 🚀 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/unnikrishnan803/blooddonation.git
   cd blooddonation
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create superuser (optional)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```

7. **Access the application**
   - Open your browser and go to: `http://127.0.0.1:8000/`
   - Hospital login: username: `hospital`, password: `password123`

## 📁 Project Structure

```
blood_donation/
├── blood_app/                    # Main Django app
│   ├── migrations/              # Database migrations
│   ├── static/                  # Static files (CSS, JS, images)
│   ├── templates/               # HTML templates
│   │   └── blood_app/
│   ├── __init__.py
│   ├── admin.py                 # Django admin configuration
│   ├── apps.py
│   ├── forms.py                 # Django forms
│   ├── models.py                # Database models
│   ├── urls.py                  # URL patterns
│   └── views.py                 # View functions
├── blood_donation/              # Django project settings
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py             # Project settings
│   ├── urls.py                 # Main URL configuration
│   └── wsgi.py
├── media/                      # User uploaded files
├── staticfiles/                # Collected static files
├── db.sqlite3                  # SQLite database
├── manage.py                   # Django management script
├── requirements.txt            # Python dependencies
├── .gitignore                  # Git ignore file
└── README.md                   # This file
```

## 🔧 Configuration

### Database Settings
The project uses SQLite by default. For production, update `DATABASES` in `settings.py`:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'your_db_name',
        'USER': 'your_db_user',
        'PASSWORD': 'your_db_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

### Email Configuration
Update email settings in `settings.py` for production:

```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your_email@gmail.com'
EMAIL_HOST_PASSWORD = 'your_app_password'
```

## 👥 User Roles & Access

### Regular Users (Donors)
- Register and manage their profile
- View donation history and certificates
- Request blood when needed
- Access public donor search

### Hospital Staff
- Login with hospital credentials
- Access hospital dashboard
- Manage blood inventory
- Record donations
- Search and manage donor database
- Handle blood requests

### Admin Users
- Full access to Django admin panel
- Manage all users and data
- System configuration

## 📊 Key Features Details

### Hospital Dashboard
- **Real-time Statistics**: Current donation counts, active donors, blood types
- **Quick Actions**: Direct links to record donations, manage inventory, find donors
- **Eligibility Checker**: Interactive form to verify donor eligibility
- **Critical Alerts**: Notifications for low blood inventory
- **Recent Activity**: Latest donation records

### Statistics Page
- **Blood Group Distribution**: Visual representation of donor demographics
- **Monthly Trends**: Accurate donation counts for current year only
- **Donation Statistics**: Total units donated by blood group
- **Key Metrics**: Total donors, donations, requests, critical levels

### Security Features
- **Authentication Required**: Hospital features protected with login
- **CSRF Protection**: All forms protected against CSRF attacks
- **Input Validation**: Comprehensive form validation
- **Secure File Uploads**: Safe handling of user photo uploads

## 🐛 Troubleshooting

### Common Issues

1. **Static files not loading**
   ```bash
   python manage.py collectstatic
   ```

2. **Database errors**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

3. **Permission errors**
   - Ensure proper file permissions for media/uploads directory
   - Check database file permissions

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For support and questions:
- Create an issue on GitHub
- Contact: unnikrishnana803@gmail.com

## 🔄 Recent Updates

- ✅ Fixed hospital login functionality
- ✅ Resolved statistics page errors (monthly trends and unit counting)
- ✅ Added comprehensive hospital dashboard with eligibility checker
- ✅ Implemented proper authentication and authorization
- ✅ Added Git ignore file for Django project
- ✅ All features working: registration, donor search, blood requests, inventory management, statistics

---

**Made with ❤️ for saving lives through efficient blood donation management**
