# Recipe Manager

<div align="center">

![Recipe Manager Banner](https://images.unsplash.com/photo-1466637574441-749b8f19452f?w=1200&h=400&fit=crop&crop=center)

**A modern web application for meal planning, recipe management, and smart shopping list generation**

[![React](https://img.shields.io/badge/React-18.x-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://reactjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

</div>

---

## Welcome

Welcome to the **Recipe Manager** documentation wiki. This comprehensive guide provides everything you need to understand, set up, and contribute to the project.

Recipe Manager is designed to streamline your cooking experience by providing a centralized platform for storing recipes, planning weekly meals, and automatically generating shopping lists.

---

## Quick Navigation

<table>
<tr>
<td width="50%" valign="top">

### Getting Started
- [Installation Guide](Installation-Guide)
- [Configuration](Configuration)
- [Running the Application](Running-the-Application)
- [Troubleshooting](Troubleshooting)

### Architecture
- [System Overview](Architecture)
- [Database Schema](Database-Schema)
- [API Design](API-Reference)

</td>
<td width="50%" valign="top">

### Development
- [Development Guide](Development-Guide)
- [Code Style](Code-Style)
- [Testing](Testing)
- [Contributing](Contributing)

### User Documentation
- [User Guide](User-Guide)
- [Features Overview](Features)
- [FAQ](FAQ)

</td>
</tr>
</table>

---

## Key Features

<table>
<tr>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/lock-2.png" width="64"/>
<br/>
<strong>Secure Authentication</strong>
<br/>
<sub>JWT-based authentication with secure password hashing</sub>
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/cookbook.png" width="64"/>
<br/>
<strong>Recipe Management</strong>
<br/>
<sub>Create, organize, and tag your favorite recipes</sub>
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/calendar.png" width="64"/>
<br/>
<strong>Meal Planning</strong>
<br/>
<sub>Plan your meals for the entire week</sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/shopping-cart.png" width="64"/>
<br/>
<strong>Smart Shopping Lists</strong>
<br/>
<sub>Auto-generated lists from your meal plan</sub>
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/search.png" width="64"/>
<br/>
<strong>Search & Filter</strong>
<br/>
<sub>Find recipes quickly by name or tags</sub>
</td>
<td align="center" width="33%">
<img src="https://img.icons8.com/fluency/96/000000/ingredients.png" width="64"/>
<br/>
<strong>Ingredient Aggregation</strong>
<br/>
<sub>Smart merging with unit conversion</sub>
</td>
</tr>
</table>

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                            │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    React Frontend                         │  │
│  │         (Vite + CSS Modules + React Router)               │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ HTTP/REST API
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         SERVER LAYER                            │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                   FastAPI Backend                         │  │
│  │         (Pydantic + SQLAlchemy + JWT Auth)                │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ SQL Queries
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         DATA LAYER                              │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    PostgreSQL                             │  │
│  │         (Users, Recipes, Meal Plans, Ingredients)         │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

<table>
<tr>
<th align="center">Frontend</th>
<th align="center">Backend</th>
<th align="center">Database</th>
<th align="center">Tools</th>
</tr>
<tr>
<td valign="top">

![React](https://img.shields.io/badge/-React_18-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/-Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![CSS Modules](https://img.shields.io/badge/-CSS_Modules-000000?style=flat-square&logo=css3&logoColor=white)

</td>
<td valign="top">

![Python](https://img.shields.io/badge/-Python_3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/-SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Pydantic](https://img.shields.io/badge/-Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)

</td>
<td valign="top">

![PostgreSQL](https://img.shields.io/badge/-PostgreSQL_15-336791?style=flat-square&logo=postgresql&logoColor=white)

</td>
<td valign="top">

![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/-GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/-VS_Code-007ACC?style=flat-square&logo=visual-studio-code&logoColor=white)

</td>
</tr>
</table>

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/YarikMaydebura/PBL4_GroupG.git
cd PBL4_GroupG

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Frontend setup
cd ../frontend
npm install

# Run the application
# Terminal 1: uvicorn main:app --reload
# Terminal 2: npm run dev
```

For detailed instructions, see the [Installation Guide](Installation-Guide).

---

## Project Status

| Component | Status | Progress |
|-----------|--------|----------|
| User Authentication | Complete | ![100%](https://progress-bar.dev/100) |
| Recipe Management | Complete | ![100%](https://progress-bar.dev/100) |
| Meal Planning | Complete | ![100%](https://progress-bar.dev/100) |
| Shopping List | In Progress | ![80%](https://progress-bar.dev/80) |
| Unit Conversion | Planned | ![20%](https://progress-bar.dev/20) |

---

## Team

<table>
<tr>
<td align="center">
<strong>Kanato Nishiura</strong>
<br/>
<sub>2600240283-0</sub>
</td>
<td align="center">
<strong>Jordan Keiwein Lay</strong>
<br/>
<sub>2600240467-1</sub>
</td>
<td align="center">
<strong>Maydebura Yaroslav</strong>
<br/>
<sub>2600240001-3</sub>
</td>
<td align="center">
<strong>Deng Jiajun</strong>
<br/>
<sub>260024******</sub>
</td>
<td align="center">
<strong>Islam Md Refadul</strong>
<br/>
<sub>2600240464-7</sub>
</td>
</tr>
</table>

**Course:** PBL 4
**Institution:** Ritsumeikan University
**Academic Year:** 2025

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](../blob/main/LICENSE) file for details.

---

<div align="center">

**[Back to Top](#recipe-manager)** | **[View Repository](https://github.com/YarikMaydebura/PBL4_GroupG)**

</div>
