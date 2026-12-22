# Yousef Fawzy

I'm a Python backend engineer in Cairo. I build Django REST APIs for booking, CRM and real-time messaging, and I built a FastAPI chatbot gateway that serves three live clients.

I'm Python Backend Engineer and Team Lead at TNZEEM. I own the production Django/DRF services behind its travel site, CRM and reservation system, and I lead a five-person team of backend and frontend developers.

## Code you can read here

- [pos](https://github.com/yousefmfawzy/pos): the public version of a multi-tenant point-of-sale backend that a client uses commercially. One PostgreSQL schema per tenant, JWTs bound to the tenant, and regression tests that run on PostgreSQL. Team project; I built the product, sales, purchasing and returns APIs.
- [easy-money-backend](https://github.com/yousefmfawzy/easy-money-backend) and [easy-money-frontend](https://github.com/yousefmfawzy/easy-money-frontend): a simulated market for a scout camp, with a FastAPI and SQLAlchemy API and a React and TypeScript client.

## Work in private repositories

- **WhatsApp Communication System, TNZEEM.** I built the backend as its sole backend developer: signature-verified Meta webhooks, Celery and Valkey queues, and WebSocket delivery to agents. When broadcasts slowed down inbound messages, I traced it to a shared queue, database contention and receipts arriving out of order. I split the message and receipt queues, made receipt updates atomic in Redis and batched the writes.
- **21estates, real estate platform.** DRF APIs for its web and mobile apps, documented with OpenAPI, with PostgreSQL query and index tuning. I led its seven-person project team.

## Stack

Python, Django, Django REST Framework, FastAPI, Celery, Django Channels, PostgreSQL, Redis/Valkey, Docker, GitHub Actions, DigitalOcean

## Contact

[LinkedIn](https://www.linkedin.com/in/yousefmfawzy) or youseffawzy249@gmail.com. I'm open to Python backend roles in Egypt or the Gulf, or remote.
