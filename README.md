# Real-Time Chat App with Django

A **real-time chat application** built with Django that allows users to create profiles, add friends, and exchange messages instantly.

---

## Features

- **User Authentication:** Register, login, and logout securely.
- **Friends List:** Add and manage friends.
- **Real-Time Messaging:** Send and receive messages instantly.
- **Search Users:** Find other users by username or name.
- **Message History:** View past messages with each friend.
- **Admin Panel:** Manage users and messages from Django admin.

---

## Technologies Used

- **Backend:** Django, Django REST Framework
- **Frontend:** HTML, CSS, JavaScript
- **Database:** SQLite (default for Django)
- **Other:** CSRF protection, JSON API, Django serializers

---

## Installation & Setup

1. **Clone the repository**

````bash
git clone https://github.com/Vipsa28/real-time-chat-django.git
cd real-time-chat-django
Create and activate virtual environment

2. **Create and activate virtual environment**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate

3. **Install dependencies**
```bash
pip install -r requirements.txt

4. **Apply migrations**
```bash
python manage.py migrate

5. **Create superuser for admin panel**
```bash
python manage.py createsuperuser

6. **Run the development server**
```bash
python manage.py runserver

7. **Open the application in a browser**
```bash
Go to http://127.0.0.1:8000/ to access your app.

## Usage

- Register or login with existing credentials
- Search for friends and add them
- Click a friend to start chat
- View chat history with each friend
- Admin can manage users and messages from http://127.0.0.1:8000/admin


````
