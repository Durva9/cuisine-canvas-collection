# 🍽️ CuisineCanvas

**Discover. Create. Save. Share your love for food.**

CuisineCanvas is a full-stack recipe discovery and management web application designed to bring food lovers together. It allows users to explore recipes, create their own dishes, save favorites, and personalize their culinary experience through dietary preferences.

Built with React, TypeScript, Python, FastAPI, and PostgreSQL, CuisineCanvas combines an interactive frontend with a backend API for authentication and recipe management.

## ✨ Features

### 🔐 User Authentication
- Create an account using your name, email, and password.
- Log in using registered credentials.
- Password hashing using bcrypt.
- JWT-based authentication.
- Store authentication details in browser LocalStorage.
- Protect application pages from unauthenticated access.

### 🍲 Recipe Discovery
- Browse a collection of featured recipes.
- Explore sample recipes and user-created recipes.
- Search recipes by title.
- Filter recipes using dietary tags.
- View recipe descriptions, cooking time, servings, and ratings.
- Open individual recipe detail pages.

### 📝 Create Your Own Recipes
- Add custom recipe titles and descriptions.
- Specify cooking time and serving count.
- Upload a recipe photo.
- Dynamically add or remove ingredients.
- Dynamically add or remove cooking instructions.
- Assign dietary tags:
  - Vegetarian
  - Non-Vegetarian
  - Vegan
  - Keto
  - Egg-Free
  - Dairy-Free
  - Gluten-Free
- Save created recipes through the backend API.

### ❤️ Favorites
- Save recipes to your favorites list.
- Remove recipes from favorites.
- Search saved recipes by title or tags.
- View favorite recipe statistics.
- Persist favorites using browser LocalStorage.

### 📖 Recipe Details
- View recipe ingredients and instructions.
- Check off ingredients while preparing a dish.
- Identify ingredients that are still unchecked.
- Open an ingredient-order dialog for missing ingredients.
- View cooking time and serving information.

### 👤 User Profile
- View and update your name.
- Update your displayed email address.
- Save profile information locally.

### ⚙️ Personalized Settings
Customize your food preferences through selectable options.

**Diet Types**
- Vegetarian
- Non-Vegetarian
- Vegan
- Keto
- Egg-Free
- Dairy-Free
- Gluten-Free

**Ingredient Avoidances**
- Nuts
- Shellfish
- Dairy
- Eggs
- Gluten
- Soy
- Fish

**Food Dislikes**
- Spicy Food
- Sweet Food
- Sour Food
- Very Salty
- Bitter
- Raw Food

**Favorite Cuisines**
- Italian
- Mexican
- Indian
- Chinese
- Japanese
- Thai
- Mediterranean
- American
- French
- Korean

### 🎨 Modern User Interface
- Responsive layouts for different screen sizes.
- Recipe cards with food photography.
- Interactive dietary preference badges.
- Toast notifications for user feedback.
- Smooth transitions and hover effects.
- Reusable UI components.
- Clean, food-inspired design.

## 🛠️ Tech Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 18 | User interface development |
| TypeScript | Type-safe JavaScript |
| Vite | Development server and build tool |
| Tailwind CSS | Styling and responsive design |
| shadcn/ui | Reusable UI components |
| Radix UI | Accessible interface primitives |
| React Router | Client-side navigation |
| TanStack React Query | Server-state management |
| Recharts | Data visualization components |
| Lucide React | Icons |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| SQLAlchemy | Database ORM |
| PostgreSQL | Relational database |
| Psycopg 3 | PostgreSQL connectivity |
| Pydantic | Request validation and settings |
| bcrypt | Password hashing |
| python-jose | JWT generation and handling |
| Uvicorn | ASGI application server |

## 📂 Project Structure

```text
cuisine-canvas-collection/
│
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── db.py
│   │   ├── init_db.py
│   │   ├── main.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   ├── security.py
│   │   │
│   │   └── routers/
│   │       ├── __init__.py
│   │       ├── auth.py
│   │       └── recipes.py
│   │
│   ├── .env.example
│   ├── requirements.txt
│   └── start_backend.ps1
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   └── ui/
│   │   ├── hooks/
│   │   ├── lib/
│   │   │   └── api.ts
│   │   ├── pages/
│   │   ├── App.tsx
│   │   ├── App.css
│   │   └── index.css
│   │
│   ├── .env.example
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.ts
│   └── tailwind.config.ts
│
└── README.md
```

## 🚀 Installation and Setup

CuisineCanvas requires both the frontend and backend to run.

### Prerequisites

Install the following:

- Python 3.10 or higher
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Durva9/cuisine-canvas-collection.git
```

### 2. Navigate to the Project

```bash
cd cuisine-canvas-collection
```

## 🐍 Backend Setup

### 3. Navigate to the Backend Folder

```bash
cd backend
```

### 4. Create a Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 5. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file inside the `backend/` directory by copying `.env.example`.

```bash
copy .env.example .env
```

For macOS/Linux:

```bash
cp .env.example .env
```

Update the `.env` file with your PostgreSQL credentials:

```env
DATABASE_URL=postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/cuisine_canvas

JWT_SECRET=replace-with-a-long-random-secret
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=10080

CORS_ORIGINS=http://localhost:5173
```

Replace `YOUR_PASSWORD` with your PostgreSQL password.

Make sure the PostgreSQL server is running and the configured database user has permission to create databases. The backend startup process checks for the configured database and creates it if it does not exist.

### 7. Start the Backend Server

From the `backend/` directory, run:

```bash
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The backend API will be available at:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

Backend health check:

```text
http://127.0.0.1:8000/health
```

## ⚛️ Frontend Setup

### 8. Open a New Terminal

Navigate to the frontend directory from the project root:

```bash
cd frontend
```

### 9. Install Dependencies

```bash
npm install
```

### 10. Configure Frontend Environment Variables

Create a `.env` file inside `frontend/`:

```env
VITE_API_URL=http://localhost:8000
```

### 11. Start the Frontend

```bash
npm run dev
```

The Vite development server is configured to run at:

```text
http://localhost:8080
```

Open this address in your browser to use CuisineCanvas.

## 🔌 API Reference

The FastAPI backend exposes authentication and recipe endpoints.

### Health Check

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check backend availability |

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/signup` | Register a new user |
| POST | `/auth/login` | Authenticate an existing user |

**Signup Request**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Login Request**

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

Successful authentication returns an access token and user information.

### Recipe APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/recipes` | Retrieve all recipes |
| POST | `/recipes` | Create a recipe |

**Create Recipe Request**

```json
{
  "title": "Vegetable Pasta",
  "description": "A delicious homemade vegetable pasta.",
  "cook_time": "30 min",
  "servings": 2,
  "image_url": null,
  "tags": ["Vegetarian"],
  "ingredients": [
    "Pasta",
    "Tomatoes",
    "Olive Oil",
    "Garlic"
  ],
  "instructions": [
    "Boil the pasta.",
    "Prepare the vegetables.",
    "Mix everything together and serve."
  ]
}
```

## 🗄️ Database Design

CuisineCanvas uses PostgreSQL with SQLAlchemy for database management.

### Users Table

Stores registered user information.

| Field | Description |
|---|---|
| `id` | Unique user identifier |
| `name` | User's name |
| `email` | Unique email address |
| `password_hash` | Hashed password |
| `created_at` | Account creation timestamp |

### Recipes Table

Stores recipe information.

| Field | Description |
|---|---|
| `id` | Unique recipe identifier |
| `title` | Recipe name |
| `description` | Recipe description |
| `cook_time` | Preparation or cooking time |
| `servings` | Number of servings |
| `image_url` | Optional recipe image URL |
| `tags` | Dietary tags |
| `ingredients` | Recipe ingredients |
| `instructions` | Cooking instructions |
| `rating` | Recipe rating |
| `created_at` | Recipe creation timestamp |

The backend creates the database tables automatically during application startup.

## 💾 Data Storage

CuisineCanvas uses a combination of PostgreSQL and browser LocalStorage.

**PostgreSQL stores:**
- Registered user accounts.
- Hashed passwords.
- Recipe records.
- Recipe ingredients and instructions.
- Recipe tags and metadata.

**Browser LocalStorage stores:**
- Authentication token and displayed user information.
- Favorite recipes.
- Local recipe overrides, including uploaded recipe images.

Dietary settings currently use component state and display a save confirmation; they are not persisted to the backend.

## 🔄 Application Workflow

1. Users visit the landing page.
2. New users register or existing users log in.
3. The frontend communicates with the FastAPI backend.
4. The backend validates credentials and returns a JWT.
5. Users access the protected recipe application.
6. Recipes are retrieved from the backend and displayed alongside sample recipes.
7. Users can search, filter, save favorites, and create recipes.
8. Favorite recipes and selected local overrides are saved in browser LocalStorage.

## 🔒 Security Notes

- Passwords are hashed using bcrypt.
- JWT access tokens are generated using python-jose.
- Pydantic validates incoming request data.
- CORS is configured for local frontend development.
- Protected frontend routes require a stored authentication token.

**Before production deployment:**
- Replace the development JWT secret with a strong, randomly generated secret.
- Store secrets in environment variables.
- Disable development reload settings.
- Enforce JWT authentication and user authorization on protected backend endpoints.
- Restrict CORS to trusted origins.
- Use HTTPS and secure token storage.
- Add authorization checks to recipe creation and other user-specific operations.

## ⚠️ Current Limitations

- The recipe collection includes predefined sample recipes alongside backend recipes.
- Recipe favorites are stored locally and are not synchronized across devices.
- Uploaded recipe images are stored as browser-side LocalStorage overrides rather than uploaded to backend storage.
- Dietary preferences are not yet persisted between sessions.
- Profile edits update locally stored user information and do not update the backend account.
- The backend currently exposes recipe listing and creation endpoints; update and delete endpoints are not implemented.
- Recipe API endpoints do not currently enforce authenticated user ownership.
- Ratings are stored as recipe data; a complete user review and rating system is not implemented.
- The missing-ingredient ordering interface does not integrate with an actual shopping or payment service.

## 🔮 Future Enhancements

- AI-powered recipe recommendations.
- Nutrition and calorie information.
- Advanced ingredient and allergen filtering.
- Persistent user dietary preferences.
- Cloud-based image uploads.
- Recipe editing and deletion.
- User reviews and rating submissions.
- Shopping list generation.
- Meal planning and weekly menus.
- Recipe sharing and community interactions.
- Personalized dashboards.
- Mobile application support.

## 🎯 Learning Objectives

This project demonstrates practical implementation of:

- Full-stack web application development.
- React and TypeScript.
- REST API development using FastAPI.
- PostgreSQL database integration.
- SQLAlchemy ORM.
- User registration and login.
- Password hashing and JWT authentication.
- CRUD operations.
- React Router and protected routes.
- LocalStorage integration.
- Form handling and validation.
- Responsive UI development.
- Frontend and backend communication.


⭐ If you find this project useful, consider giving the repository a star!
