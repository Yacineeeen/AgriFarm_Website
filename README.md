<div align="center">

# AgriFarm Web — Farm Management Platform with Machine Learning

Symfony web platform for managing a farm end to end: crops and studies, livestock, sales and orders, machinery maintenance, subscriptions and billing. It includes a machine-learning model that predicts maintenance status from machine operating data.

<img src="https://img.shields.io/badge/ESPRIT-Team_project-14B8A6?style=flat-square" alt="ESPRIT · Team project"> <img src="https://img.shields.io/badge/Symfony-0B2233?style=flat-square&logo=symfony&logoColor=5EEAD4" alt="Symfony"> <img src="https://img.shields.io/badge/PHP-0B2233?style=flat-square&logo=php&logoColor=5EEAD4" alt="PHP"> <img src="https://img.shields.io/badge/MySQL-0B2233?style=flat-square&logo=mysql&logoColor=5EEAD4" alt="MySQL"> <img src="https://img.shields.io/badge/scikit--learn-0B2233?style=flat-square&logo=scikitlearn&logoColor=5EEAD4" alt="scikit-learn"> <img src="https://img.shields.io/badge/Flask-0B2233?style=flat-square&logo=flask&logoColor=5EEAD4" alt="Flask"> <img src="https://img.shields.io/badge/Stripe-0B2233?style=flat-square&logo=stripe&logoColor=5EEAD4" alt="Stripe">

[Demo](#-demo) · [My part](#my-part-crop-studies) · [Features](#features) · [AI components](#ai-components) · [Tech stack](#tech-stack) · [Run it locally](#run-it-locally)

</div>

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## 🎬 Demo

<img src="docs/screenshots/demo.gif" width="100%" alt="AgriFarm web demo">

Back office, public site and subscription flow. Interface mockups:

| Front office | Back office |
|---|---|
| <img src="docs/screenshots/front-office.jpg" alt="Front office"> | <img src="docs/screenshots/back-office.jpg" alt="Back office"> |

<details>
<summary><b>Class diagram</b></summary>

<br>

<img src="docs/screenshots/class-diagram.jpg" width="100%" alt="Class diagram">

</details>

ESPRIT team project.

## My part: crop studies

I built the studies module (*gestion des études*), which links a farmer's crop to an agricultural expert.

- **Studies** — each study records climate, soil type, irrigation, fertilisation, rainfall, labour, price and yield
- **Expert assignment** — when a study is created, its expert is marked unavailable and notified by email
- **Two views** — farmers see only their own studies; the back office sees them all
- **Search and export** — filter by climate or expert, and download a study as a PDF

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
| Maintenance status | Random Forest classifier that predicts whether a maintenance job is pending or completed from cost, temperature, humidity, fuel and energy use, served by a small Flask API | `train_model.py`, `app.py`, `maintenance_data.csv` |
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

# maintenance status API
pip install flask pandas scikit-learn joblib
python train_model.py       # trains and saves maintenance_model.pkl
python app.py               # POST /predict
```

**Model accuracy:** about 0.93 on a 40-row test split (one run, 200-row dataset). With so little data, treat it as a proof of concept.

## Related

Desktop version (JavaFX): [AgriFarm_Desktop_App](https://github.com/Yacineeeen/AgriFarm_Desktop_App)

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

<div align="center">

**Mohamed Yassine Abidi** — Data Science & AI Engineering student at ESPRIT

<a href="https://github.com/Yacineeeen"><img src="https://img.shields.io/badge/More_projects-0B2233?style=for-the-badge&logo=github&logoColor=5EEAD4" alt="More projects"></a>
<a href="https://www.linkedin.com/in/mohamed-yassine-abidi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>

</div>
