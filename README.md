# Folio Commons · StudyHub

A Django platform for finding study groups, scheduling sessions, group chat, and notifications.

The initial version was built as StudyHub in six hours at COMBITS 2025 and finished as runner-up. The CV lists Python, Django, PostgreSQL, HTML, CSS, JavaScript, and Vercel.

- Live website: https://studyhub-fahad.vercel.app/
- Repository: https://github.com/Fahad13-jpg/studyhub

## Quick start

The repository root contains manage.py and requirements.txt. The current repository README documents this installation flow:

~~~bash
python -m venv venv
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
~~~

The main Django project and app folders are at the repository root, alongside StudyGroupFinder/, static/, and templates/.

## Configuration

The current README refers to a root .env.example, but that file is absent from the root file listing. TODO: verify settings.py environment requirements, then add a safe .env.example and document the configuration.
