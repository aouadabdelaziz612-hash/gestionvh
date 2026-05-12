# 📚 Gestion du Volume Horaire

> Système de gestion et suivi du volume horaire du département d'informatique

**Stack:** React + Vite (Frontend) · FastAPI + SQLAlchemy (Backend) · SQLite / PostgreSQL

---

## 🚀 Démarrage rapide

### Backend (Python)

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --port 8000
```

API disponible sur → http://localhost:8000  
Docs Swagger → http://localhost:8000/docs

### Frontend (React)

```bash
cd frontend
npm install
npm run dev
```

Application disponible sur → http://localhost:5173

---

## 🌍 Langues supportées

| Langue | Code | Direction |
|--------|------|-----------|
| 🇫🇷 Français | `fr` | LTR |
| 🇲🇦 العربية | `ar` | RTL |
| 🇬🇧 English | `en` | LTR |

---

## 📁 Structure du projet

```
volume-horaire/
├── frontend/
│   ├── src/
│   │   ├── App.jsx          # Application principale
│   │   ├── main.jsx         # Point d'entrée React
│   │   └── index.css        # Styles globaux
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
├── backend/
│   ├── main.py              # API FastAPI
│   ├── requirements.txt
│   └── .env.example
└── .gitignore
```

---

## 📊 Fonctionnalités

- ✅ Gestion des filières (CRUD)
- ✅ Gestion des enseignants (CRUD)
- ✅ Gestion des cours (CM / TD / TP)
- ✅ Répartition du volume horaire
- ✅ Statistiques et tableaux de bord
- ✅ Prévisions pour l'année suivante
- ✅ Interface multilingue (FR / AR / EN)

---

## 🔌 API Endpoints

| Méthode | Route | Description |
|---------|-------|-------------|
| GET | `/api/filieres` | Liste des filières |
| POST | `/api/filieres` | Créer une filière |
| PUT | `/api/filieres/{id}` | Modifier une filière |
| DELETE | `/api/filieres/{id}` | Supprimer une filière |
| GET | `/api/enseignants` | Liste des enseignants |
| POST | `/api/enseignants` | Créer un enseignant |
| GET | `/api/cours` | Liste des cours |
| POST | `/api/cours` | Créer un cours |
| GET | `/api/stats` | Statistiques globales |

---

## 👨‍💻 Développé avec

- [React](https://react.dev) + [Vite](https://vitejs.dev)
- [FastAPI](https://fastapi.tiangolo.com)
- [SQLAlchemy](https://sqlalchemy.org)
- [Recharts](https://recharts.org)
