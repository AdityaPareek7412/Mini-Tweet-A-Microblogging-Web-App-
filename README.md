# 🐦 Mini Tweet — A Simple Microblogging Web App (Django)

Mini Tweet is a lightweight microblogging application built using **Django**.  
Users can create short posts (tweets), upload images, edit, delete, register/login, and view tweets in a clean, responsive UI.

This project is perfect for learning:

- Django Models, Views, Templates (MVT)
- Authentication (Login, Logout, Register)
- Image Uploads & Media Handling
- CRUD Operations
- Bootstrap UI Integration

---

## 🚀 Features

### ✔ User System  
- User Registration  
- Login / Logout  
- Authentication-protected routes  

### ✔ Tweets  
- Create Tweets  
- Edit Tweets  
- Delete Tweets  
- Tweet feed ordered by latest  
- Optional image upload  
- Default image if no photo is uploaded  

### ✔ UI  
- Clean Bootstrap card layout  
- Responsive grid  
- Default placeholder image  

---

## 🛠️ Tech Stack

| Component | Technology |
|----------|------------|
| Backend  | Django 5.x |
| Frontend | Bootstrap 5 |
| Database | SQLite (default) |
| File Handling | Django ImageField (Pillow) |

---

## 📁 Project Structure

    MiniTweet/
    │
    ├── MiniTweet/ # Main project settings
    │ ├── urls.py
    │ ├── settings.py
    │ ├── wsgi.py
    │ ├── asgi.py
    │
    ├── tweet/ # Tweet application
    │ ├── models.py
    │ ├── views.py
    │ ├── urls.py
    │ ├── forms.py
    │ ├── templates/tweet/
    │
    ├── static/ # Static files (default.png etc.)
    ├── media/ # Uploaded tweet photos
    ├── venv/ # Virtual environment
    └── db.sqlite3 # Database
