# AgriFarm Web — Farm Management Platform with Predictive Maintenance

Symfony web platform for managing a farm end to end: crops and studies, livestock, sales and orders, machinery maintenance, subscriptions and billing. It includes a machine-learning model that predicts equipment failures from operating data.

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
cp .env .env.local          # then set DATABASE_URL, MAILER_DSN, STRIPE_* and HUGGING_FACE_API_KEY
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

## Author

**Mohamed Yassine Abidi** — [GitHub](https://github.com/Yacineeeen) · [LinkedIn](https://www.linkedin.com/in/mohamed-yassine-abidi/)
