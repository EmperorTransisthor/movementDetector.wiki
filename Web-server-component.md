# Overview

Web server is a component that will serve to show where our second component is. Web app listen to socket where LoRa component send location information.

# Technical information

We are using Python 3.6, so the latest version of flask (2.2) is not available with this python version. In our case we used flask version 1.1.4. Python package Jinja2 (template engine) in version 3.0.x is not compatible with Python 3.6 too, so it was downgraded to the last compatible version: 2.11.3.
It is suggested to migrate project to newer version of Python (at least 3.7) as Python Foundation ended support of Python 3.6


# Installation

The best choice is to use poetry package installer. Alternatively, you can create virtual environment and install dependencies from requirements.txt. This steps are shown here:
```shell
python -m venv env
source env/bin/activate
pip install -r requirements.txt
flask run
```
# Deployment

[Deployment instructions](https://plainenglish.io/blog/how-to-securely-deploy-flask-with-apache-in-a-linux-server-environment)

# Endpoints

| Endpoint | Method | UI/API | Explanation |
|----------|--------|--------|-------------|
| `/` | GET | UI | Map with a point where your sensor is now, there is a link to the photo if exist and if it's not old (older than 4 hours) |
| `/photo` | GET | UI | Download photo from the movement detector |
| `/photo-upload` | POST | API | Post photo from the movement detector as 'photo' file |

