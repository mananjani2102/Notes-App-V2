<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=DC143C&height=320&section=header&text=Notes%20API%20V2&fontSize=90&fontAlignY=38&animation=twinkling&fontColor=ffffff&desc=REST+API+%C2%B7+Node.js+%C2%B7+Express+%C2%B7+MongoDB+%C2%B7+MVC&descAlignY=58&descSize=20&descColor=FFCDD5" />

<br>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=2800&pause=900&color=DC143C&center=true&vCenter=true&random=false&width=980&lines=Notes+Management+REST+API+V2+%E2%80%94+Node.js+%2B+Express+%2B+MongoDB;19+Endpoints+%7C+CRUD+%7C+Route+Params+%7C+Query+Params;Pagination+%7C+Sorting+%7C+Clean+MVC+Architecture;Filtering+%7C+Date+Range+%7C+Bulk+Operations;Backend+Assignment+02+%E2%80%94+CodingGita)](https://github.com/mananjani2102/Notes-App-V2)

<br>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-v18%2B-DC143C?style=for-the-badge&logo=nodedotjs&logoColor=white&labelColor=6B0015" />
  &nbsp;
  <img src="https://img.shields.io/badge/Express-4.x-C41230?style=for-the-badge&logo=express&logoColor=white&labelColor=6B0015" />
  &nbsp;
  <img src="https://img.shields.io/badge/MongoDB-Atlas-A8001E?style=for-the-badge&logo=mongodb&logoColor=white&labelColor=6B0015" />
  &nbsp;
  <img src="https://img.shields.io/badge/Mongoose-ODM-8B0000?style=for-the-badge&logo=mongoose&logoColor=white&labelColor=6B0015" />
  &nbsp;
  <img src="https://img.shields.io/badge/License-MIT-DC143C?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=6B0015" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Endpoints-19-DC143C?style=flat-square&labelColor=6B0015" />
  &nbsp;
  <img src="https://img.shields.io/badge/Architecture-MVC-C41230?style=flat-square&labelColor=6B0015" />
  &nbsp;
  <img src="https://img.shields.io/badge/Features-CRUD%20%7C%20Pagination%20%7C%20Sorting%20%7C%20Filtering-A8001E?style=flat-square&labelColor=6B0015" />
  &nbsp;
  <img src="https://img.shields.io/badge/Status-Live-8B0000?style=flat-square&labelColor=6B0015" />
</p>

<br>

<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">

</div>

<br>

<div align="center">

## Live Services

| Service | Platform | URL |
|:-------:|:--------:|:----|
| Backend API | Render | _link after deploy_ |
| Database | MongoDB Atlas | Managed Cloud Cluster |
| API Docs | Postman | _link after publishing_ |

</div>

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## What This API Does

</div>

```
  An extended Notes Management REST API — built from scratch. No frontend. No auth.
  Covers everything from basic CRUD to advanced querying techniques.

  CRUD        ->  Create, Read, Update (full & partial), Delete — single & bulk
  Route Params->  Filter by category, pin status, or fetch note summary via URL path
  Query Params->  Dynamic filtering by category, pin status, and date range
  Pagination  ->  Page-by-page results with total, hasNextPage, hasPrevPage metadata
  Sorting     ->  Order results by title, createdAt, updatedAt, or category
```

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Tech Stack

<br>

<img src="https://img.shields.io/badge/Node.js-Runtime_Environment-DC143C?style=for-the-badge&logo=nodedotjs&logoColor=white&labelColor=6B0015" />
&nbsp;
<img src="https://img.shields.io/badge/Express-Web_Framework-C41230?style=for-the-badge&logo=express&logoColor=white&labelColor=6B0015" />

<br><br>

<img src="https://img.shields.io/badge/MongoDB-Document_Database-A8001E?style=for-the-badge&logo=mongodb&logoColor=white&labelColor=6B0015" />
&nbsp;
<img src="https://img.shields.io/badge/Mongoose-ODM_Layer-8B0000?style=for-the-badge&logo=mongoose&logoColor=white&labelColor=6B0015" />

<br><br>

<img src="https://img.shields.io/badge/JavaScript-ES6%2B_Language-DC143C?style=for-the-badge&logo=javascript&logoColor=white&labelColor=6B0015" />
&nbsp;
<img src="https://img.shields.io/badge/Postman-API_Testing-C41230?style=for-the-badge&logo=postman&logoColor=white&labelColor=6B0015" />
&nbsp;
<img src="https://img.shields.io/badge/dotenv-Config_Manager-A8001E?style=for-the-badge&logo=dotenv&logoColor=white&labelColor=6B0015" />
&nbsp;
<img src="https://img.shields.io/badge/Nodemon-Dev_Watcher-8B0000?style=for-the-badge&logo=nodemon&logoColor=white&labelColor=6B0015" />

<br><br>

| Layer | Technology | Role |
|:-----:|:----------:|:-----|
| **Server** | Node.js + Express | HTTP server, routing, and JSON middleware |
| **Database** | MongoDB + Mongoose | Document storage with typed schema and validation |
| **Config** | dotenv | Environment variable management for URI and port |
| **Dev** | nodemon | Auto-restart on file changes during development |

</div>

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Project Structure

</div>

```
notes-app-v2/
|
+-- src/
|   +-- config/
|   |   +-- db.js                  <-  mongoose.connect() only
|   |
|   +-- models/
|   |   +-- note.model.js          <-  Mongoose schema + model
|   |
|   +-- controllers/
|   |   +-- note.controller.js     <-  All logic, DB queries, responses
|   |
|   +-- routes/
|   |   +-- note.routes.js         <-  Route definitions only, zero logic
|   |
|   +-- middlewares/               <-  Reserved for future middleware
|   |
|   +-- app.js                     <-  Express setup, json middleware, mount routes
|
+-- index.js                       <-  app.listen() only
+-- .env                           <-  Never committed
+-- .env.example                   <-  Committed as reference
+-- package.json
```

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Request Lifecycle

</div>

```
  Incoming HTTP Request
         |
         v
  [ Express Router ]   ->   note.routes.js
         |                  maps URL + HTTP method to a controller function
         v
  [ Controller ]       ->   note.controller.js
         |                  validates input, queries the DB, builds the response
         v
  [ Mongoose Model ]   ->   note.model.js
         |                  enforces schema, validates ObjectId, applies defaults
         v
  [ MongoDB Atlas ]         persists or retrieves documents in the cloud
         |
         v
  [ JSON Response ]         { success, message, data }  sent back to the client
```

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Mongoose Schema

</div>

```js
const noteSchema = new mongoose.Schema(
  {
    title:    { type: String,  required: [true, "Title is required"]   },
    content:  { type: String,  required: [true, "Content is required"] },
    category: { type: String,  enum: ["work", "personal", "study"],
                               default: "personal"                     },
    isPinned: { type: Boolean, default: false                          },
  },
  { timestamps: true }
);
```

<br>

| Field | Type | Required | Details |
|:------|:----:|:--------:|:--------|
| `title` | String | Yes | Cannot be empty |
| `content` | String | Yes | Cannot be empty |
| `category` | String | No | Enum: `work` / `personal` / `study` — Default: `personal` |
| `isPinned` | Boolean | No | Default: `false` |
| `createdAt` | Date | Auto | Generated by `timestamps: true` |
| `updatedAt` | Date | Auto | Generated by `timestamps: true` |

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## API Endpoints

<img src="https://img.shields.io/badge/Base%20URL-%2Fapi%2Fnotes-DC143C?style=for-the-badge&labelColor=6B0015" />

</div>

<br>

### CRUD

| # | Method | Endpoint | Action |
|:-:|:------:|:---------|:-------|
| 1 | ![POST](https://img.shields.io/badge/POST-DC143C?style=flat-square&labelColor=6B0015) | `/api/notes` | Create a single note |
| 2 | ![POST](https://img.shields.io/badge/POST-DC143C?style=flat-square&labelColor=6B0015) | `/api/notes/bulk` | Create multiple notes at once |
| 3 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes` | Retrieve all notes |
| 4 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/:id` | Retrieve a single note by ID |
| 5 | ![PUT](https://img.shields.io/badge/PUT-C41230?style=flat-square&labelColor=6B0015) | `/api/notes/:id` | Fully replace a note |
| 6 | ![PATCH](https://img.shields.io/badge/PATCH-C41230?style=flat-square&labelColor=6B0015) | `/api/notes/:id` | Partially update a note |
| 7 | ![DELETE](https://img.shields.io/badge/DELETE-8B0000?style=flat-square&labelColor=6B0015) | `/api/notes/:id` | Delete a single note |
| 8 | ![DELETE](https://img.shields.io/badge/DELETE-8B0000?style=flat-square&labelColor=6B0015) | `/api/notes/bulk` | Delete multiple notes by ID array |

### Route Parameters

| # | Method | Endpoint | Action |
|:-:|:------:|:---------|:-------|
| 9 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/category/:category` | Get notes by category |
| 10 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/status/:isPinned` | Get notes by pin status |
| 11 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/:id/summary` | Get note summary (selected fields only) |

### Query Parameters

| # | Method | Endpoint | Action |
|:-:|:------:|:---------|:-------|
| 12 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/filter` | General filter (category + isPinned) |
| 13 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/filter/pinned` | Get pinned notes, optionally by category |
| 14 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/filter/category` | Filter by category via query param |
| 15 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/filter/date-range` | Filter by `from` and `to` date |

### Pagination

| # | Method | Endpoint | Action |
|:-:|:------:|:---------|:-------|
| 16 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/paginate` | Paginate all notes |
| 17 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/paginate/category/:category` | Paginate notes within a category |

### Sorting

| # | Method | Endpoint | Action |
|:-:|:------:|:---------|:-------|
| 18 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/sort` | Sort all notes by field + direction |
| 19 | ![GET](https://img.shields.io/badge/GET-A8001E?style=flat-square&labelColor=6B0015) | `/api/notes/sort/pinned` | Sort pinned notes only |

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Key Concepts Explained

</div>

<br>

### Route Param vs Query Param

> **The most important distinction in REST API design.**

| | Route Parameter | Query Parameter |
|:---|:---:|:---:|
| **Location** | Inside the URL path | After `?` in the URL |
| **Example** | `/category/work` | `/filter?category=work` |
| **Read via** | `req.params` | `req.query` |
| **Use when** | Identifying **what** resource | Modifying or filtering the **result** |
| **Required?** | Always part of route | Always optional |

<br>

**Same data, different REST style:**
```
GET /api/notes/category/work        ← route param  (Endpoint 9)
GET /api/notes/filter/category?name=work  ← query param  (Endpoint 14)
```

Both return the same notes — knowing when to use each is real backend thinking.

<br>

### Pagination

```
Core formula:  skip = (page - 1) * limit

GET /api/notes/paginate?page=2&limit=5
→ skips first 5, returns next 5

Response always includes:
{
  "pagination": {
    "total": 21,
    "page": 2,
    "limit": 5,
    "totalPages": 5,
    "hasNextPage": true,
    "hasPrevPage": true
  }
}
```

<br>

### Sorting

```
GET /api/notes/sort?sortBy=title&order=asc
GET /api/notes/sort?sortBy=createdAt&order=desc

Allowed fields: title | createdAt | updatedAt | category
Default: createdAt desc

User input is always validated before being passed to .sort()
```

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Request & Response Examples

</div>

**POST** `/api/notes` — Create a single note

```json
// Request body
{
  "title": "Team standup agenda",
  "content": "Discuss sprint blockers and deployment plan",
  "category": "work",
  "isPinned": true
}

// Response  201 Created
{
  "success": true,
  "message": "Note created successfully",
  "data": {
    "_id": "665f1a2b3c4d5e6f7a8b9c0d",
    "title": "Team standup agenda",
    "content": "Discuss sprint blockers and deployment plan",
    "category": "work",
    "isPinned": true,
    "createdAt": "2025-06-04T10:22:14.000Z",
    "updatedAt": "2025-06-04T10:22:14.000Z"
  }
}
```

<br>

**GET** `/api/notes/paginate?page=1&limit=5` — Paginated response

```json
{
  "success": true,
  "message": "Notes fetched successfully",
  "data": [],
  "pagination": {
    "total": 21,
    "page": 1,
    "limit": 5,
    "totalPages": 5,
    "hasNextPage": true,
    "hasPrevPage": false
  }
}
```

<br>

**GET** `/api/notes/filter/date-range?from=2024-01-01&to=2024-12-31`

```json
{
  "success": true,
  "message": "Notes fetched between 2024-01-01 and 2024-12-31",
  "count": 6,
  "data": []
}
```

<br>

**Error Responses** — same consistent shape always

```json
// 400 — Invalid ObjectId or missing required field
{ "success": false, "message": "Invalid note ID",                       "data": null }

// 400 — Invalid category
{ "success": false, "message": "Invalid category. Allowed: work, personal, study", "data": null }

// 404 — Document does not exist
{ "success": false, "message": "Note not found",                        "data": null }

// 500 — Unexpected server failure
{ "success": false, "message": "Internal server error",                 "data": null }
```

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Response Format

</div>

Every endpoint returns this exact shape — success or error, no exceptions.

```json
{
  "success": true,
  "message": "Human-readable description of what happened",
  "count": 5,
  "data": []
}
```

| Field | Type | Value |
|:------|:----:|:------|
| `success` | Boolean | `true` on success, `false` on any failure |
| `message` | String | Always a readable, descriptive string |
| `count` | Number | Included on list endpoints |
| `data` | Object / Array / null | The document, list, or `null` on delete |
| `pagination` | Object | Included only on paginated endpoints |

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## HTTP Status Codes

</div>

| Code | Meaning | When it fires |
|:----:|:-------:|:--------------|
| ![200](https://img.shields.io/badge/200-OK-DC143C?style=flat-square&labelColor=6B0015) | OK | Successful GET, PUT, PATCH, DELETE |
| ![201](https://img.shields.io/badge/201-Created-C41230?style=flat-square&labelColor=6B0015) | Created | Successful POST — note(s) created |
| ![400](https://img.shields.io/badge/400-Bad_Request-A8001E?style=flat-square&labelColor=6B0015) | Bad Request | Missing fields / invalid ObjectId / invalid params / empty arrays |
| ![404](https://img.shields.io/badge/404-Not_Found-8B0000?style=flat-square&labelColor=6B0015) | Not Found | No note exists with the given `_id` or filter |
| ![500](https://img.shields.io/badge/500-Server_Error-6B0015?style=flat-square&labelColor=3D0008) | Server Error | Unexpected database or runtime failure |

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Getting Started

</div>

### 1 — Clone

```bash
git clone https://github.com/mananjani2102/Notes-App-V2.git
cd Notes-App-V2
```

### 2 — Install dependencies

```bash
npm install
```

### 3 — Configure environment

```env
MONGO_URI=your_mongodb_atlas_connection_string
PORT=5000
```

### 4 — Start development server

```bash
npm run dev
```

> Server live at `http://localhost:5000` · MongoDB connected

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Environment Variables

| Variable | Required | Description |
|:---------|:--------:|:------------|
| `MONGO_URI` | Yes | MongoDB Atlas connection string |
| `PORT` | Yes | HTTP port for the Express server |

</div>

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Deployment

<img src="https://img.shields.io/badge/Backend-Render-DC143C?style=for-the-badge&logo=render&logoColor=white&labelColor=6B0015" />
&nbsp;
<img src="https://img.shields.io/badge/Database-MongoDB%20Atlas-A8001E?style=for-the-badge&logo=mongodb&logoColor=white&labelColor=6B0015" />

</div>

<br>

**Backend — Render**

1. Create a Web Service on [render.com](https://render.com) and connect your GitHub repository.
2. Set Build Command to `npm install` and Start Command to `node index.js`.
3. Add `MONGO_URI` and `PORT` as environment variables in the Render dashboard.
4. Deploy — your API goes live automatically.

**Database — MongoDB Atlas**

1. Create a free M0 cluster on [MongoDB Atlas](https://www.mongodb.com/atlas).
2. Create a database user with read/write access.
3. Add `0.0.0.0/0` to the IP allowlist for full Render compatibility.
4. Copy the connection string and set it as `MONGO_URI`.

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

## Scripts

| Script | Command | Description |
|:------:|:-------:|:------------|
| `start` | `node index.js` | Production server |
| `dev` | `nodemon index.js` | Development with auto-restart |

</div>

<br>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=DC143C&height=4" width="100%">
</div>

<br>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=2500&pause=1000&color=DC143C&center=true&vCenter=true&random=false&width=820&lines=Once+you+understand+Route+Params+vs+Query+Params...;...you+understand+how+real+REST+APIs+are+designed.)](https://github.com/mananjani2102)

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=DC143C&height=200&section=footer&text=Clean+REST+V2&fontSize=48&fontAlignY=70&animation=twinkling&fontColor=ffffff" />

</div>
