# Blogging website using Flask

A Flask application for reading, adding and deleting blog posts. It uses SQLAlchemy to connect to the database selected by `DATABASE_URL`. [Application](app.py)

## Run locally with SQLite

```sh
git clone https://github.com/KushalGupta05/blogging-website.git
cd blogging-website
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS or Linux. Install Flask and its database integration using the versions pinned for this project.

```sh
python -m pip install -c requirements.txt Flask Flask-SQLAlchemy
```

Set the database URL in the same terminal. In PowerShell, use `$env:DATABASE_URL = "sqlite:///local-blog.db"`. On macOS or Linux, use `export DATABASE_URL="sqlite:///local-blog.db"`.

Run `python app.py` and open [the local blog](http://127.0.0.1:5000). The application creates the database tables at startup. [Deployment dependencies](requirements.txt)

![Blog home page](templates/website.JPG)

## References

[Original Flask blogging project by Nikita Rath](https://github.com/nikita9604/Blogging-Website-using-Flask) · [MIT license and copyright](LICENSE) · [Flask tutorial](https://www.tutorialspoint.com/flask/index.htm) · [Flask-RESTful documentation](https://flask-restful.readthedocs.io/en/latest/)
