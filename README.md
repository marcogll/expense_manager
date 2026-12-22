<p align="center">
  <a href="https://soul23.mx">
    <picture>
      <source
        media="(prefers-color-scheme: dark)"
        srcset="https://raw.githubusercontent.com/marcogll/mg_data_storage/refs/heads/main/soul23/logo/soul23_logo_wh.png">
      <source
        media="(prefers-color-scheme: light)"
        srcset="https://raw.githubusercontent.com/marcogll/mg_data_storage/refs/heads/main/soul23/logo/soul23_logo_blk.png">
      <img
        src="https://raw.githubusercontent.com/marcogll/mg_data_storage/refs/heads/main/soul23/logo/soul23_logo_blk.png"
        width="110"
        alt="Soul:23">
    </picture>
  </a>
</p>

<h1 align="center">Expense Manager</h1>


[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

<p align="center">
  Sistema de gestión de gastos con procesamiento de IA y reportes por Telegram.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-3a3a3a?style=flat-square&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/OpenAI-3a3a3a?style=flat-square&logo=openai&logoColor=white">
  <img src="https://img.shields.io/badge/Python-3a3a3a?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Telegram-3a3a3a?style=flat-square&logo=telegram&logoColor=white">
</p>

---

## Description

Sistema de control de gastos con registro de ingresos y envío de reportes: ecosistema contable con IA, componentes claramente separados (qué hace cada quién), variables de entorno configurables y despliegue por Telegram.

Construido con FastAPI, OpenAI y Python.

## ✨ ¿Qué hace cada quién?

| | Talia | C.A.R.O.L. |
|---|---|---|
| **Rol** | Contadora oficial · interfaz de Telegram | Motor interno · procesadora de documentos |
| **Hace** | Recibe mensajes, confirma registros, envía reportes y recordatorios | OCR, extracción, clasificación, webhook a n8n |
| **Habla con** | El usuario | n8n / Google Sheets / BD local |

---

## ⚙️ Variables de Entorno

```env
# .env.example
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=
TELEGRAM_USER_ID=
LLM_PROVIDER=openai
OPENAI_API_KEY=
OPENROUTER_API_KEY=
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
OPENROUTER_MODEL=openai/gpt-4o
N8N_WEBHOOK_URL=https://tu-n8n.com/webhook/carol
N8N_WEBHOOK_SECRET=
TOPIC_ID=4
TZ=America/Monterrey
DATABASE_URL=sqlite:///carol.db
CLASSIFICATION_CONFIDENCE_THRESHOLD=0.85
```

---

## 🗂️ Estructura del Proyecto

```
expense_manager/
├── main.py                  # Entry point · inicializa Talia + scheduler
├── talia/
│   ├── bot.py               # Handlers de Telegram
│   └── messages.py          # Plantillas de respuesta
├── carol/
│   ├── processor.py         # Orquesta el flujo de C.A.R.O.L.
│   ├── ocr.py               # Extracción via GPT-4o Vision
│   ├── classifier.py        # Motor Personal / Negocio
│   ├── learner.py           # Reglas y excepciones
│   └── schemas.py           # Modelos Pydantic del JSON estándar
├── integrations/
│   └── n8n.py               # Cliente webhook
├── db/
│   ├── models.py            # SQLAlchemy models
│   └── session.py           # Configuración de BD
├── scheduler/
│   └── jobs.py              # CRONs de recordatorios y reporte semanal
├── .env.example
├── requirements.txt
└── README.md
```

---

## 📦 Dependencias

```txt
python-telegram-bot>=21.0
openai>=1.0
requests
apscheduler
sqlalchemy
pypdf
pydantic
loguru
python-dotenv
```

---

## 🚀 Inicio Rápido

```bash
git clone https://github.com/marcogll/expense_manager.git
cd expense_manager
cp .env.example .env        # Llena tus credenciales
pip install -r requirements.txt
python main.py
```

---

*Talia habla. C.A.R.O.L. trabaja. Tú solo envías el ticket.*



