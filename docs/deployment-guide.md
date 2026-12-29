# Running the document dashboard

Use JDK 17 and Maven 3.9 for the API. Use Node.js 22 and npm for the interface. The repository does not bundle Maven.

## Backend

From `backend/`, run `mvn test` and then `mvn spring-boot:run`. Check [the document list](http://localhost:8080/api/documents). The default H2 profile stores metadata in `backend/data/`. PDF files go in `backend/uploads/`.

For MySQL, create a `document_dashboard` database and set these variables in the server environment before starting the API.

| Variable | Value |
| --- | --- |
| `SPRING_PROFILES_ACTIVE` | `mysql` |
| `DB_URL` | `jdbc:mysql://localhost:3306/document_dashboard` for a local instance |
| `DB_USERNAME` and `DB_PASSWORD` | Credentials for the application database user |

## Frontend

From `frontend/`, run `npm ci` and then `npm run dev`. Open [the dashboard](http://localhost:5173). Run `npm run build` to produce the static files in `dist/`.

When hosting the services separately, set `VITE_API_BASE_URL` and `VITE_WS_URL` before building the interface. Configure the backend's allowed origin for the frontend host. Keep database credentials on the server.

[Back to the project](../README.md)
