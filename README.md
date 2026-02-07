# SWRO — System Wsparcia Recyklingu Odpadów

SWRO to projekt demonstracyjny wspierający segregację odpadów: aplikacja mobilna (Flutter) komunikuje się z zestawem mikroserwisów (FastAPI) przez API Gateway. System wykonuje klasyfikację odpadu ze zdjęcia, zapisuje historię skanów, udostępnia zasady segregacji i materiały edukacyjne oraz generuje statystyki i raporty. Dodatkowo zawiera EkoAsystenta (RAG) opartego o lokalny LLM (Ollama).
## ▶️ Demo (YouTube)

[Obejrzyj demo na YouTube](https://youtu.be/_pbpT7KY2jw)
## Funkcje

- Klasyfikacja odpadu ze zdjęcia (ML) + zapis wyniku do bazy
- Historia skanów (lista, szczegóły, usuwanie, statystyki użytkownika)
- Zasady segregacji per lokalizacja + zasady ogólne dla AI
- Materiały edukacyjne powiązane z kategorią odpadu
- Raportowanie i statystyki (agregacje, cache, eksport CSV/PDF)
- Powiadomienia i mechanizmy motywacyjne (kamienie milowe)
- EkoAsystent (AI): odpowiedzi generowane na podstawie kontekstu z usług (RAG)

## Architektura (skrót)

- Frontend (Flutter): `src/swro_front/`
- Backend (Docker Compose + FastAPI): `src/swro_backend/`
- Wspólna baza danych: PostgreSQL (`postgres-waste`, host port `8010`)
- API Gateway (`api-gateway`, host port `8000`) jako fasada i routing w formie `/{SERVICE}/{path}`

### Serwisy i porty (docker-compose)

- API Gateway: `api-gateway` (http://localhost:8000)
- Auth: `auth-service` (http://localhost:8001)
- Waste/Scan (ML): `waste-service` (http://localhost:8002)
- Report (statystyki): `report-service` (http://localhost:8003)
- Education: `waste-education-service` (http://localhost:8004)
- History + Notifications: `history-service` (http://localhost:8005)
- Segregation Rules: `segregation-service` (http://localhost:8006)
- AI Service: `ai-service` (http://localhost:8007)
- Ollama (LLM): `ollama` (http://localhost:11434)

Schemat bazy jest inicjalizowany przez skrypty SQL w:
`src/swro_backend/auth-service/docker-entrypoint-initdb.d/`

## Uruchomienie (Docker Compose)

Wymagania: Docker + Docker Compose.

```bash
cd src/swro_backend
docker-compose up --build
```

Po starcie:

- Swagger UI dla API Gateway: http://localhost:8000/docs
- Postgres na hoście: `localhost:8010`

Konfiguracja (zmienne środowiskowe) jest w: `src/swro_backend/.env`.

## Przykładowe wywołania (przez API Gateway)

- Klasyfikacja odpadu: `POST /WASTE/predict?user_id=1` (multipart/form-data z plikiem)
- Historia skanów: `GET /HISTORY/api/history?user_id=1`
- Statystyki: `GET /REPORT/api/statistics?zakres=30d`

AI Service w tej wersji jest zwykle wywoływany bezpośrednio (nie przez Gateway):

- Chat: `POST http://localhost:8007/ai/chat/`
- Health: `GET http://localhost:8007/ai/chat/health`
