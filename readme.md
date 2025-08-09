# Finance Tracker Pro

## Descrizione
Finance Tracker Pro è un'applicazione web Dockerizzata per gestire le tue spese personali e analizzare i tuoi dati finanziari in modo semplice e sicuro.

---

## Architettura
- **Backend:** API REST sviluppate in Spring Boot (Java 17)  
- **Frontend:** Single Page Application Angular  
- **Database:** PostgreSQL  
- **Proxy:** Nginx per servire il frontend e fare proxy alle API backend  
- **Containerizzazione:** Docker + Docker Compose per orchestrazione locale  

---

## Setup e avvio

1. Clona il repository:
```bash
git clone <url-repo>
cd finance-tracker-pro