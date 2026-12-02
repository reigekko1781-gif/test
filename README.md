# Django app

## Deploy to Render

Create a Render PostgreSQL database and a Python web service for this repository.

- Build command: `pip install -r requirements.txt && python manage.py collectstatic --noinput`
- Start command: `python manage.py migrate && gunicorn testing.wsgi:application`
- Set `DEBUG` to `False`, `DJANGO_SECRET_KEY` to a generated secret, and
  `ALLOWED_HOSTS` to the service hostname (for example, `your-service.onrender.com`).
- Set `DATABASE_URL` to the PostgreSQL database's connection string.

After deployment, create an admin login from the Render Shell with
`python manage.py createsuperuser`.
