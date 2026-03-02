**Polls App (Django Tutorial Project)**
This project is a simple Polls web application built with Django, following the official Django tutorial:

https://docs.djangoproject.com/en/6.0/intro/tutorial01/
through
https://docs.djangoproject.com/en/6.0/intro/tutorial08/

It demonstrates the core concepts of Django, including models, views, templates, forms, URL routing, the admin interface, and basic testing.

**Features**
Create, edit, and manage polls via the Django admin site
Display a list of recent questions
View poll details and vote on choices
Display poll results
Use of Django generic views
Automated tests for the polls app

**Project Structure**
mysite/
│
├── manage.py
├── db.sqlite3
├── mysite/ (project configuration)
└── polls/ (main application)

**Requirements**
Python 3.10+ (recommended)
Django 6.0

**Setup Instructions**
1. Clone the repository:
git clone https://github.com/Daniel-Loaiza/polls-app.git
cd polls-app/mysite

2. Create and activate a virtual environment:

On Windows:
python -m venv venv
venv\Scripts\activate

On macOS/Linux:
python3 -m venv venv
source venv/bin/activate

3. Install Django:
pip install django

4. Apply migrations:
python manage.py migrate

5. Create a superuser (for admin access):
python manage.py createsuperuser

6. Run the development server:
python manage.py runserver

7. Open your browser and go to:
http://127.0.0.1:8000/polls/
http://127.0.0.1:8000/admin/

**Running Tests**
To run the test suite:
python manage.py test polls

**What I Learned**
Django project vs app structure
Models and database migrations
URL routing and view functions
Django templates and template inheritance
Forms and POST handling
Admin site customization
Writing basic tests in Django

**Notes**
This project was created for learning purposes by following the official Django tutorial. It serves as a foundation for building more complex Django applications.
