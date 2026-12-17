# Folio Commons · StudyHub

A Django platform for finding study groups, scheduling sessions, group chat, and notifications.

The initial version was built as StudyHub in six hours at COMBITS 2025 and finished as runner-up. **Stack:** Python, Django, PostgreSQL, HTML, CSS, JavaScript, Vercel

- Live website: https://studyhub-fahad.vercel.app/
- Repository: https://github.com/Fahad13-jpg/studyhub

![Folio Commons landing page](screenshots/home.png)

## Quick start

From the repository root:

~~~bash
python -m venv venv
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
~~~

The main Django project and app folders are at the repository root, alongside StudyGroupFinder/, static/, and templates/.
