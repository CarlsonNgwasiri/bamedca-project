# BAMEDCA Website

A Django website project organized as a Django project package (`bamedca`) and a content application (`bamedcacontent`). It includes Django models, views, URL routing, templates, static assets, and media files for a content-driven site.

## Project structure

```text
bamedca-project/
├── bamedca/          # Django settings and project-level URL/WSGI configuration
├── bamedcacontent/   # Content models, admin, views, and application URLs
├── media/            # Uploaded or project media
├── static/           # Static assets
├── templates/        # HTML templates
├── manage.py
└── requirements.txt
```

## Run locally

1. Install a supported Python version and create a virtual environment.
2. Install the repository's dependencies:

   ```bash
   python -m venv .venv
   # Activate the environment for your operating system
   python -m pip install -r requirements.txt
   ```

3. Apply migrations and create an administrator:

   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```

4. Start the development server:

   ```bash
   python manage.py runserver
   ```

Open `http://127.0.0.1:8000/` in a browser. Configure secret values, database settings, allowed hosts, static files, and media storage appropriately before deployment. Do not commit production credentials or a local virtual environment.
