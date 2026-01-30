# dj_chat - Social Media & Chat App

This is a real time chat-app built with Django and JavaScript (Ajax) that now includes full social media functionality.

## Features

### Chat Features
- Real-time messaging between users
- Friend requests and acceptance
- Online status indicators
- Message notifications

### Social Media Features
- **User Profiles**: Customizable profiles with profile pictures
- **Posts**: Create, view, and delete posts with text and images
- **Comments**: Comment on posts with real-time updates
- **Likes**: Like/unlike posts and comments
- **Follow System**: Follow/unfollow other users
- **Feed**: Personalized feed showing posts from followed users
- **Notifications**: Real-time notifications for interactions

## Tech Stack
- **Backend**: Django 3.2.23
- **Frontend**: HTML, CSS, JavaScript, Bootstrap 5
- **Database**: SQLite3
- **Real-time**: AJAX for dynamic content updates
- **Authentication**: Django built-in authentication

## Getting Started

1. Clone the repository
2. Install requirements: `pip install -r requirements.txt`
3. Run migrations: `python manage.py migrate`
4. Start server: `python manage.py runserver`
5. Visit `http://127.0.0.1:8000`

## URLs
- `/` - Chat dashboard
- `/feed/` - Social media feed
- `/profile/<id>/` - User profiles
- `/register` - User registration
- `/login` - User login


## Jimoh Abdulquyum