# Proco

Proco is a full-stack project with a Java Spring Boot backend and a React frontend.

## Project Structure

```
Proco/
  backend/      # Java Spring Boot backend
    app/
    gradle/
    ...
  frontend/     # React frontend
    public/
    src/
    ...
```

## Backend
- **Framework:** Java Spring Boot
- **Build Tool:** Gradle
- **Location:** `backend/`

### Running the Backend
```bash
cd backend
./gradlew bootRun
```

### Configuration
- Main application: `backend/app/src/main/java/org/example/App.java`
- Application properties: `backend/app/src/main/resources/application.properties`

## Frontend
- **Framework:** React
- **Location:** `frontend/`

### Running the Frontend
```bash
cd frontend
npm install
npm start
```

## Development
- Backend and frontend run independently.
- Update backend endpoints in frontend as needed.

## License
MIT
