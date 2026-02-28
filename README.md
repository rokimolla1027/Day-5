# Portfolio Website with Django Backend

A responsive portfolio website for a frontend developer with a Django backend for contact form submission.

## Features

- **Frontend**: Responsive HTML/CSS/JS portfolio with:
  - Hero section with profile
  - About section with stats
  - Skills section with progress bars
  - Projects showcase
  - Contact form
  
- **Backend**: Django with:
  - Contact form submission to database
  - Admin panel to view messages
  - REST API endpoint for form submission

## Setup Instructions

### 1. Install Dependencies

```
bash
cd portfolio
pip install -r requirements.txt
```

### 2. Run Migrations

```
bash
python manage.py migrate
```

### 3. Create Admin User (Optional)

```
bash
python manage.py createsuperuser
```

Follow the prompts to create an admin account to access the Django admin panel.

### 4. Run Development Server

```
bash
python manage.py runserver
```

### 5. Access the Website

- Website: http://127.0.0.1:8000/
- Admin Panel: http://127.0.0.1:8000/admin/

## Project Structure

```
portfolio/
├── manage.py
├── portfolio/
│   ├── __init__.py
│   ├── settings.py
│   └── urls.py
├── contacts/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── templates/
│   └── index.html
├── static/
│   ├── style.css
│   └── script.js
└── requirements.txt
```

## Contact Form

When visitors submit the contact form:
1. Data is sent to the Django API endpoint (`/api/contact/`)
2. Messages are stored in the SQLite database
3. You can view all messages in the Django admin panel

## Customization

- Edit `templates/index.html` to change content
- Modify `static/style.css` for styling changes
- Update `static/script.js` for JavaScript functionality
- Change contact details in the HTML template
