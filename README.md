# Broken Image Checker — Django web UI

A small Django app that wraps a broken-image scan in a web form: enter a URL template and a page range, submit, and get a list of images that fail to load.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.x-092E20?style=flat-square&logo=django&logoColor=white)

## Stack

Django · requests · BeautifulSoup

## Run locally

```bash
pip install django requests beautifulsoup4
python manage.py migrate
python manage.py runserver
```

Then open `http://127.0.0.1:8000/parser/`.

## Structure

```
Prop/            Django project (settings, root urls)
Site/            the app
  views.py       scanning logic + form handling
  templates/     index.html (form), result.html (results)
manage.py
```

## How it works

1. The form posts a base URL (`{}` is replaced by the page number) and a page range
2. For every page, the view parses `<img>` tags and requests each image
3. Images that return a non-200 status are collected and shown on the results page

## Notes

- Learning project: written to try Django views/templates after the CLI version
- `db.sqlite3` is committed for convenience — it should not be in version control
- No license yet
