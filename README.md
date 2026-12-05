# Ideafy — AI-Powered Startup Analysis Platform

**GitHub Repository:** [Ideafy](https://github.com/NikhilShah15/Ideafy)

---

## Project Overview

Ideafy is a web-based startup analysis platform designed to help entrepreneurs and innovators evaluate their business ideas through structured AI-generated insights.

Users provide information about their startup, including its industry, target market, problem statement, unique value proposition, business model, funding status, implementation timeline, and relevant experience.

The backend uses the Google Gemini API to generate a structured startup evaluation report. The frontend presents the generated information through dedicated report sections, including an executive overview, market and competition analysis, product validation, financial projections, and strategic recommendations.

The application also includes user registration and login functionality, an informational section, pricing page, and report-related actions.

## Live Demo

[Try Ideafy Live](https://ideafy-ai-startup-validator.onrender.com/)

<img width="1899" height="886" alt="image" src="https://github.com/user-attachments/assets/6afdbb86-cc85-4420-aee9-b082596b2b02" />

## Application Workflow

### 1. Submit a Startup Idea

The startup submission form is divided into four steps.

**Step 1 — Startup Information**

- Business Name
- Industry
- Business Description

**Step 2 — Market and Problem Analysis**

- Target Market
- Problem Being Solved

**Step 3 — Value Proposition and Business Model**

- Unique Value Proposition
- Business Model

**Step 4 — Implementation and Background**

- Funding Status
- Implementation Timeline
- Relevant Experience

### 2. AI-Based Startup Analysis

After completing the form, the frontend sends the submitted startup information to the backend validation endpoint.

The backend constructs a structured prompt and sends it to the Google Gemini API using the `gemini-2.0-flash` model.

The generated response is expected in JSON format so that the frontend can use the returned data to populate the report sections.

### 3. Explore the Startup Report

The generated report is organized into six sections:

1. **Executive Overview:** Displays a startup summary, key metrics, and highlights.
2. **Market & Competition:** Presents market-related statistics, growth drivers, competitor information, and competitive comparison charts.
3. **Product Validation:** Displays validation metrics, feature-interest trends, and feedback highlights.
4. **Financials:** Presents revenue projections, key financial indicators, and financial insights.
5. **Recommendations:** Provides strategic recommendations, action items, risks, and mitigation suggestions.
6. **Business Terms Reference:** Provides searchable business and startup-related terminology, definitions, examples, and external learning links.

### 4. Report Actions

The report interface includes the following actions:

- **Export PDF:** Uses `html2canvas` and `jsPDF` to export the report content as a PDF.
- **Share:** Uses the browser's native sharing functionality when available, or copies the current page URL to the clipboard.
- **Regenerate:** Returns the user to the startup submission form to enter an idea again.

The Share action shares the current page URL; the application does not currently implement persistent report-link storage.

## Key Features

### AI-Powered Startup Evaluation

- Collects structured startup information through a multi-step form.
- Sends the submitted information to a backend API.
- Uses Google Gemini to generate a JSON-based startup evaluation.
- Organizes the response into separate report sections.

### Interactive Report Visualizations

The report uses Recharts components to display:

- Line charts for revenue projections and feature-interest trends.
- Pie charts for market-share-style distributions.
- Radar charts for competitive comparisons.

<img width="1894" height="968" alt="image" src="https://github.com/user-attachments/assets/a30fc807-6d79-43f9-b3bb-022b23727ff7" />

### User Authentication

The application provides signup and login interfaces connected to backend authentication endpoints.

The backend:

- Checks whether an account already exists.
- Hashes passwords using bcrypt during registration.
- Compares submitted credentials during login.
- Generates a JSON Web Token (JWT) after successful login.
- Returns user information with the login response.

The user model stores email and password fields in MongoDB.

### Additional Application Pages

The frontend includes:

- Home page
- Startup idea submission form
- Login page
- Signup page
- Dashboard
- About page
- Pricing page
- Startup report page

## Technical Architecture

Ideafy is organized into two main application parts.

### Frontend

The frontend is a React application built with Vite.

It handles:

- Page navigation through React Router.
- Startup information collection.
- API communication using Axios and Fetch.
- Report rendering and chart visualizations.
- PDF export and browser-based sharing.
- UI animations and responsive page layouts.

### Backend

The backend uses Node.js and Express.

It handles:

- Startup validation requests.
- Prompt construction and communication with the Gemini API.
- Signup and login endpoints.
- Password hashing and JWT generation.
- MongoDB connection through Mongoose.

### API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/validate-startup` | Generates a startup evaluation report using the submitted startup information. |
| POST | `/api/auth/signup` | Registers a user account. |
| POST | `/api/auth/login` | Authenticates a user and returns a JWT. |

The startup validation endpoint expects the following fields:

```json
{
  "businessName": "Business name",
  "industry": "Industry",
  "description": "Business description",
  "targetMarket": "Target market",
  "problemSolving": "Problem being solved",
  "uniqueValue": "Unique value proposition",
  "businessModel": "Business model",
  "funding": "Funding status",
  "timeline": "Implementation timeline",
  "experience": "Relevant experience"
}
```

The response is structured into the following main objects:

- `executiveOverview`
- `financials`
- `marketCompetition`
- `productValidation`
- `recommendations`

## Tools and Technologies

| Category | Technology |
|---|---|
| Frontend framework | React 19 |
| Frontend build tool | Vite 7 |
| Styling | Tailwind CSS 4 |
| Backend runtime | Node.js |
| Backend framework | Express 5 |
| Database | MongoDB |
| Database ODM | Mongoose |
| AI integration | Google Gemini API (`gemini-2.0-flash`) |
| API communication | Axios and Fetch |
| Authentication | bcrypt and JSON Web Token |
| Charts | Recharts |
| UI animations | Framer Motion |
| Routing | React Router DOM |
| Icons | Lucide React |
| PDF generation | jsPDF and html2canvas |
| Configuration | dotenv |

## Project Structure

```text
Ideafy/
│
├── README.md
│
└── ideafy-ai-startup-validator-main/
    │
    ├── README.md
    ├── package.json
    │
    ├── backend/
    │   ├── package.json
    │   ├── index.js
    │   │
    │   ├── config/
    │   │   └── db.js
    │   │
    │   ├── models/
    │   │   └── User.js
    │   │
    │   └── routes/
    │       └── auth.js
    │
    └── frontend/
        ├── package.json
        ├── index.html
        ├── vite.config.js
        │
        └── src/
            ├── App.jsx
            ├── main.jsx
            ├── index.css
            │
            ├── assets/
            │
            ├── components/
            │   ├── Header.jsx
            │   ├── Footer.jsx
            │   ├── Hero.jsx
            │   ├── IdeaForm.jsx
            │   ├── ScrollToTop.jsx
            │   │
            │   ├── ui/
            │   │   ├── Button.jsx
            │   │   └── Card.jsx
            │   │
            │   └── StartupReport/
            │       ├── StartupReport.jsx
            │       ├── actions/
            │       ├── charts/
            │       ├── pages/
            │       └── utils/
            │
            ├── pages/
            │   ├── Home.jsx
            │   ├── About.jsx
            │   ├── Pricing.jsx
            │   ├── Login.jsx
            │   ├── Signup.jsx
            │   └── Dashboard.jsx
            │
            └── lib/
                └── utils.js
```

## Getting Started

The project contains separate frontend and backend applications. Run them in separate terminals.

### Prerequisites

- Node.js and npm
- MongoDB database
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/NikhilShah15/Ideafy.git
cd Ideafy/ideafy-ai-startup-validator-main
```

### 2. Set Up the Backend

Open a terminal and navigate to the backend directory:

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend/` directory with the configuration values used by the backend:

```env
MONGO_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
JWT_SECRET=your_jwt_secret
PORT=5000
```

Start the backend:

```bash
npm start
```

The backend uses port `5000` by default when `PORT` is not provided.

### 3. Set Up the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd Ideafy/ideafy-ai-startup-validator-main/frontend
npm install
npm run dev
```

Open the local Vite development URL shown in the terminal. The default Vite development port is `5173`.

## Configuration Notes

The backend reads the following environment variables:

| Variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string. |
| `GEMINI_API_KEY` | API key used for Google Gemini requests. |
| `JWT_SECRET` | Secret used to sign authentication tokens. |
| `PORT` | Backend server port; defaults to `5000`. |

Do not commit the `.env` file or expose API credentials in the repository.

## Current Implementation Notes and Limitations

The following points describe boundaries visible in the current committed source code.

### 1. Startup Report Persistence

The startup validation endpoint generates and returns a report, but the current backend does not define a database model or route for saving startup ideas and their generated reports.

The report page receives startup information through frontend route state and makes another request to the validation endpoint to retrieve report data. The report is therefore not implemented as a persisted, user-specific record.

### 2. Dashboard Data

The Dashboard component accepts a `userIdeas` property and defaults to an empty array. The current source does not connect this component to a backend endpoint that retrieves saved startup ideas.

### 3. Local Startup Validation API Configuration

The Vite configuration proxies `/api` requests to `http://localhost:5000`.

However, the startup form and report page currently use the deployed backend URL directly for startup validation requests. Local authentication requests use the `/api/auth` proxy paths.

Therefore, the local development setup does not automatically route startup validation requests to the locally running backend without adjusting the hard-coded API URL in the frontend.

### 4. Report Sharing and Regeneration

The Share action shares or copies the current browser URL. It does not create a stored report or a unique persistent sharing link.

The Regenerate action navigates back to the startup form rather than directly making a new generation request.

### 5. Pricing and Dashboard Navigation

The Pricing page displays Free, Pro, and Enterprise plan information, but the current source does not implement a payment or subscription processing flow.

The Dashboard also contains navigation links to Analytics, Resources, and individual idea routes that are not defined in the current application routes.

### 6. Environment Configuration

The repository does not include a backend `.env.example` file. The environment variable names listed above are taken from the backend source code.

---

## Conclusion

Ideafy brings together a React-based frontend, an Express backend, MongoDB-based user authentication, and Google Gemini-powered startup analysis.

The platform collects structured startup information and presents AI-generated insights through dedicated report sections and interactive visualizations. It also includes account interfaces, business-term references, and report export and sharing actions.

The current implementation provides the core startup-analysis workflow, while report persistence, dashboard data integration, payment processing, and some navigation actions remain outside the functionality implemented in the committed source.
