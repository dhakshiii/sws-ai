# Document Management Dashboard

**React · Java 17 · Spring Boot · WebSocket · H2 / MySQL**

Drop five PDFs into the dashboard and watch each upload finish independently. When the batch completes, the server sends one summary to the notification centre. You can switch pages or reload and still find the uploaded documents.

[Upload logic](frontend/src/pages/DashboardPage.jsx) · [Java service](backend/src/main/java/com/swsai/dashboard/service/impl/DocumentServiceImpl.java) · [Database schema](database/schema.sql) · [Run locally](#run-locally)

![The upload queue shows five completed PDFs, with size and progress for each file.](Screenshot%202026-05-29%20160112.png)

<details>
<summary><b>View the upload screen and document library</b></summary>

![Drag-and-drop area and document totals](Screenshot%202026-05-29%20155956.png)

![Uploaded PDFs with size, date, status and a download action](Screenshot%202026-05-29%20160151.png)

</details>

## How one batch becomes one notification

1. **React** sends a request per PDF, tracks individual progress and waits for every result with `Promise.allSettled`. Files in a large selection share a batch ID.
2. **Spring Boot** saves the file on disk and persists its metadata through Spring Data JPA. The [batch tracker](backend/src/main/java/com/swsai/dashboard/service/impl/BulkUploadTrackerServiceImpl.java) counts completed requests for batches of four or more files.
3. **The notification centre** [subscribes to updates](frontend/src/contexts/NotificationsContext.jsx) over STOMP at `/topic/notifications`. The REST API restores notification history and the unread count on refresh.

Batch counters live in memory. A server restart during a batch can interrupt its summary. Completed documents and saved notifications persist separately.

## Run locally

Use JDK 17, Maven 3.9, Node.js 22 and npm. Start each command block from the repository root in a separate terminal.

**Spring Boot API** · [localhost:8080/api/documents](http://localhost:8080/api/documents)

```sh
cd backend
mvn test
mvn spring-boot:run
```

**React interface** · [localhost:5173](http://localhost:5173)

```sh
cd frontend
npm ci
npm run dev
```

Upload four small sample PDFs together. Check the progress bars, open Notifications, mark the summary as read and reload. Download one document to check the complete flow. The default upload limit is 20 MB per file.

<details>
<summary><b>Database options, configuration and API reference</b></summary>

H2 is the default file database. For MySQL, create a database named `document_dashboard`, then set `SPRING_PROFILES_ACTIVE=mysql`, `DB_URL`, `DB_USERNAME` and `DB_PASSWORD` in the backend environment. Keep credentials out of Git.

For a different host or port, check `VITE_API_BASE_URL`, `VITE_WS_URL` and `APP_WEBSOCKET_ALLOWED_ORIGIN`. See the [application settings](backend/src/main/resources/application.properties) and [deployment notes](docs/deployment-guide.md).

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/documents/upload` | Upload a PDF |
| GET | `/api/documents` | List files |
| GET | `/api/documents/{id}/download` | Download the original |
| GET | `/api/notifications` | Read the notification history |
| GET | `/api/notifications/unread-count` | Refresh the badge |
| PATCH | `/api/notifications/{id}/read` | Mark one as read |
| PATCH | `/api/notifications/read-all` | Mark all as read |

Run `npm run build` in `frontend` for a production build. Use sample documents when trying the app.

</details>

---

[**Dhakshinesh R**](https://github.com/dhakshiii)  ·  [InvoiceFlow](https://github.com/dhakshiii/InvoiceFlow)  ·  [Mutual Fund Analytics](https://github.com/dhakshiii/mutual-fund-analytics)  ·  [Supply Chain Analytics](https://github.com/dhakshiii/supply-chain-and-inventory-management)
