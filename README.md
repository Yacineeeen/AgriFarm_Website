<div align="center">

# AgriFarm Web — Farm Management Platform with Predictive Maintenance

Symfony web platform for managing a farm end to end: crops and studies, livestock, sales and orders, machinery maintenance, subscriptions and billing. It includes a machine-learning model that predicts equipment failures from operating data.

<img src="https://img.shields.io/badge/ESPRIT-Team_project-14B8A6?style=flat-square" alt="ESPRIT · Team project"> <img src="https://img.shields.io/badge/Symfony-0B2233?style=flat-square&logo=symfony&logoColor=5EEAD4" alt="Symfony"> <img src="https://img.shields.io/badge/PHP-0B2233?style=flat-square&logo=php&logoColor=5EEAD4" alt="PHP"> <img src="https://img.shields.io/badge/MySQL-0B2233?style=flat-square&logo=mysql&logoColor=5EEAD4" alt="MySQL"> <img src="https://img.shields.io/badge/scikit--learn-0B2233?style=flat-square&logo=scikitlearn&logoColor=5EEAD4" alt="scikit-learn"> <img src="https://img.shields.io/badge/Flask-0B2233?style=flat-square&logo=flask&logoColor=5EEAD4" alt="Flask"> <img src="https://img.shields.io/badge/Stripe-0B2233?style=flat-square&logo=stripe&logoColor=5EEAD4" alt="Stripe">

[Demo](#-demo) · [Features](#features) · [AI components](#ai-components) · [Tech stack](#tech-stack) · [Run it locally](#run-it-locally)

</div>

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## 🎬 Demo

> 📸 Screenshots and a demo video are on the way.

<!-- ✏️ TO ADD from "Projects Github": 2–3 screenshots (docs/screenshots/), demo video or live link -->

> ESPRIT team project. ✏️ **To fill in:** the year, your role and the modules you built.

## Features

- **Crops & studies** — register crops and run studies with assigned experts
- **Livestock** — track animals and veterinary follow-up
- **Sales** — products, orders, order details and invoices
- **Machinery** — machines, technicians and maintenance scheduling
- **Subscriptions & payments** — plans, invoices and Stripe test payments
- **Extras** — email notifications, calendar, map, PDF / Excel reports, statistics, search and pagination

## AI components

| Component | What it does | Files |
|---|---|---|
| Predictive maintenance | Random Forest classifier that predicts a machine's status from cost, temperature, humidity, fuel and energy use, served by a small Flask API | `train_model.py`, `app.py`, `maintenance_data.csv` |
| Yield estimate | Script that estimates crop yield from planting density, water needs and cost, and charts it | `analyse_rendement.py` |
| Text generation | Calls a Hugging Face hosted model from the AI controller | `src/Controller/aiController.php` |

## Tech stack

PHP 8.1 · Symfony 6.4 · Doctrine ORM · Twig · MySQL · Python (scikit-learn, Flask, pandas) · Stripe · Dompdf · PhpSpreadsheet

## Run it locally

```bash
composer install
npm install
# create .env with APP_SECRET, DATABASE_URL, MAILER_DSN, STRIPE_* and HUGGING_FACE_API_KEY
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
symfony server:start        # or: php -S localhost:8000 -t public

# predictive maintenance API
pip install flask pandas scikit-learn joblib
python train_model.py       # trains and saves maintenance_model.pkl
python app.py               # POST /predict
```

> ✏️ **To fill in:** 2–3 screenshots and the model's test accuracy (`train_model.py` prints it).

## Related

Desktop version (JavaFX): [AgriFarm_Desktop_App](https://github.com/Yacineeeen/AgriFarm_Desktop_App)

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

<div align="center">

**Mohamed Yassine Abidi** — Data Science & AI Engineering student at ESPRIT

<a href="https://github.com/Yacineeeen"><img src="https://img.shields.io/badge/More_projects-0B2233?style=for-the-badge&logo=github&logoColor=5EEAD4" alt="More projects"></a>
<a href="https://www.linkedin.com/in/mohamed-yassine-abidi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>

</div>
