# Employee Burnout Risk Detection System

> **AI-Powered Task-Level Employee Wellness Analysis** — A full-stack web application with secure authentication that predicts employee burnout risk using a Random Forest model and explains the results with SHAP (SHapley Additive exPlanations).

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6-F7931E?logo=scikit-learn&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-0.46-blueviolet)
![License](https://img.shields.io/badge/License-MIT-green)

---

##  Table of Contents

- [About the Project](#-about-the-project)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Authentication System](#-authentication-system)
- [ML Model & Pipeline](#-ml-model--pipeline)
- [Input Features](#-input-features)
- [Data Cleaning Pipeline](#-data-cleaning-pipeline)
- [Upload Section — How It Works](#-upload-section--how-it-works)
- [Application Workflow](#-application-workflow)
- [Getting Started](#-getting-started)
- [API Endpoints](#-api-endpoints)
- [Sample Data](#-sample-data)
- [Screenshots](#-screenshots)

---

##  About the Project

The **Employee Burnout Risk Detection System** is an end-to-end machine learning web application built as a **Major Project for MCA**. It analyses task-level work metrics — such as workload intensity, context switching, overtime, and missed deadlines — to predict an employee's burnout risk on a 0–100 scale with four risk levels:

| Score Range | Level        | Indicator |
|:-----------:|:------------:|:---------:|
| 0 – 30      | **Low**      | ✅        |
| 31 – 55     | **Moderate** | ⚠️        |
| 56 – 75     | **High**     | 🔶        |
| 76 – 100    | **Critical** | 🔴        |

Beyond just a score, the system provides **SHAP-based explanations** showing exactly which factors are pushing the risk up or down, along with **actionable recommendations** for managers and HR teams.

---

##  Key Features

###  Manual Input Mode
- Interactive slider + number inputs for all 7 work metrics
- Instant single-employee burnout analysis
- Animated gauge visualization with needle and arc
- SHAP factor impact bars (sorted by absolute contribution)
- Personalized actionable recommendations
- Expandable technical details panel

###  Batch Upload Mode
- Upload raw company CSV or Excel (.xlsx/.xls) files
- **Automatic data cleaning** — handles messy column names, missing values, extra columns
- Batch predictions for all employees in one click
- Risk distribution summary cards (Low / Moderate / High / Critical counts)
- Sortable results table with per-employee risk scores
- **Per-employee detail modal** with full SHAP breakdown and recommendations
- Downloadable sample CSV for reference

### 🤖 AI Chat & Context Advisor
- **Context-Aware Burnout Advisor**: Ask specific questions about an employee's burnout analysis (e.g., "Why is this employee at high risk?"). The AI has full context of the risk score, SHAP factors, and recommendations.
- **General AI Chat**: An embedded chat assistant powered by Gemini 2.5 Flash for general queries.
- Fully integrated with the backend using the official `google-genai` SDK.

###  Premium UI/UX
- Dark-themed, glassmorphic design with animated background particles
- Smooth micro-animations and transitions throughout
- Responsive layout that works on all screen sizes
- Tab-based navigation between Manual and Upload modes
- Drag-and-drop file upload zone
- Loading spinners and progress indicators

---

## 🛠 Tech Stack

| Layer           | Technology                                                       |
|:---------------:|:-----------------------------------------------------------------|
| **Frontend**    | HTML5, CSS3 (custom properties, glassmorphism), Vanilla JavaScript |
| **Backend**     | Python 3.10+, Flask 3.1, Flask-CORS, Flask Sessions              |
| **Authentication**| Flask Sessions with configurable username/password                |
| **AI Integration**| Google Gemini 2.5 Flash API (`google-genai`, `python-dotenv`)    |
| **ML Model**    | scikit-learn `RandomForestRegressor` (100 trees)                  |
| **Explainability** | SHAP `TreeExplainer`                                           |
| **Data Processing** | Pandas, NumPy                                                |
| **Serialization** | Joblib (model persistence as `.pkl`)                            |
| **Fonts**       | Google Fonts — Inter (weights 300–900)                            |

---

## 📁 Project Structure

```
Employee-Burnout-Detection-System/
├── app.py                        # Flask backend — API routes, auth & SHAP logic
├── train_model.py                # Model training script (RandomForest)
├── data_cleaner.py               # Raw data → model-ready feature cleaner
├── generate_sample_data.py       # Generates sample messy CSV for testing
├── burnout_model.pkl             # Pre-trained model (~18 MB)
├── burnout_dataset_6000.csv      # Training dataset (6,000 records)
├── sample_raw_company_data.csv   # Sample upload file (25 employees)
├── requirements.txt              # Python dependencies
├── .env                          # Environment variables (API keys, auth)
├── README.md                     # You are here
├── Procfile                      # Heroku deployment configuration
└── static/
    ├── index.html                # Dashboard — burnout analysis interface
    ├── landing.html              # Landing page — app introduction
    ├── login.html                # Login page — authentication form
    ├── style.css                 # Full styling (dark theme, animations)
    └── script.js                 # Frontend logic (tabs, upload, rendering)
```

---

## 🔐 Authentication System

The application includes a secure session-based authentication system to protect sensitive employee data and analysis results.

### Features
- **Session Management**: Flask sessions with configurable timeout
- **Protected Routes**: All analysis and API endpoints require authentication
- **Configurable Credentials**: Username and password set via environment variables
- **Secure Logout**: Proper session cleanup and redirection
- **Responsive UI**: Mobile-friendly login and landing pages

### Default Credentials
- **Username**: `admin`
- **Password**: `Burnout123!`

### Environment Variables
Configure authentication in your `.env` file:
```bash
APP_USERNAME=your_username
APP_PASSWORD=your_secure_password
APP_SECRET_KEY=your_random_secret_key_here
```

### User Flow
```
Landing Page → Login Page → Dashboard → Analysis Tools → Logout
     │              │              │
     └──────────────┴──────────────┘
            (Session Required)
```

---

##  ML Model & Pipeline

### Model: Random Forest Regressor

The system uses a **Random Forest Regressor** with the following configuration:

```python
RandomForestRegressor(n_estimators=100, random_state=42)
```

### Training Pipeline (`train_model.py`)

1. **Load** the `burnout_dataset_6000.csv` dataset containing 6,000 synthetically generated employee records
2. **Split** into 80% training / 20% testing sets (`train_test_split`, `random_state=42`)
3. **Train** a Random Forest model with 100 decision trees
4. **Evaluate** using:
   - **MAE** (Mean Absolute Error) — average point deviation
   - **R² Score** — percentage of variance explained
5. **Save** the trained model as `burnout_model.pkl` using Joblib
6. **Validate SHAP** by running TreeExplainer on a test sample to verify factor explanations

### Why Random Forest?

- Handles non-linear feature interactions naturally
- Robust to outliers and noise in work metrics data
- Provides reliable feature importance rankings
- Compatible with SHAP's `TreeExplainer` for fast, exact explanations
- No feature scaling required — works directly with raw numeric values

### SHAP Explainability

Every prediction is accompanied by a **SHAP (SHapley Additive exPlanations)** breakdown:

- Uses `shap.TreeExplainer` initialized once at server startup
- For each prediction, computes per-feature SHAP values showing how much each feature pushes the score above or below the base value (average risk across training data)
- Results are sorted by absolute impact and displayed as horizontal bars
- Positive SHAP values → "Increases risk" (red bars)
- Negative SHAP values → "Decreases risk" (green bars)

---

##  Input Features

The model expects exactly **7 task-level features**:

| # | Feature Name                  | Description                                      | Range      |
|:-:|:------------------------------|:-------------------------------------------------|:----------:|
| 1 | `Tasks_Assigned`              | Total tasks assigned in the period                | 5 – 50     |
| 2 | `Tasks_Completed`             | Number of tasks actually completed                | 3 – 50     |
| 3 | `Context_Switches_Per_Day`    | How often the employee switches between tasks     | 1 – 25     |
| 4 | `Avg_Uninterrupted_Work_Mins` | Average duration of uninterrupted focus time (min)| 10 – 120   |
| 5 | `Standard_Hours_Logged`       | Weekly standard working hours                     | 30 – 50    |
| 6 | `After_Hours_Mins`            | Total minutes worked outside regular hours        | 0 – 600    |
| 7 | `Missed_Deadlines`            | Number of deadlines missed in the period          | 0 – 5      |

---

##  Data Cleaning Pipeline

The `data_cleaner.py` module transforms messy, real-world company data into the model's expected format. Here's exactly what it does:

### 1. Column Name Mapping
- Normalizes column names (lowercase, strip whitespace, collapse multiple spaces)
- Matches against an **extensive alias dictionary** with 60+ common variants
- Examples: `"tasks assigned"`, `"Total Tasks"`, `"task_assigned"` → `Tasks_Assigned`
- `"focus_time"`, `"deep_work_mins"`, `"Avg Focus Time (mins)"` → `Avg_Uninterrupted_Work_Mins`
- `"overtime"`, `"extra_hours_mins"` → `After_Hours_Mins`

### 2. Employee ID Extraction
- Automatically detects identifier columns (`Employee_ID`, `emp_id`, `name`, `Employee Name`, etc.)
- Falls back to `"Employee 1"`, `"Employee 2"`, ... if no ID column is found

### 3. Missing Column Defaults
- If a required feature column is missing from the upload, it fills with the **midpoint** of that feature's valid range
- Example: Missing `Missed_Deadlines` → defaults to `2.5` (midpoint of 0–5)
- Every default is logged as a warning shown to the user

### 4. Numeric Coercion
- Converts all feature columns to numeric using `pd.to_numeric(errors='coerce')`
- Non-numeric values (text in numeric columns) become `NaN`

### 5. Missing Value Imputation
- Fills `NaN` values with the **column median**
- If the entire column is `NaN`, falls back to the midpoint of the valid range
- Reports exactly how many values were filled per column

### 6. Empty Row Removal
- Drops rows where **all** feature values are `NaN` after conversion

### 7. Range Clipping
- Clips all values to their valid range (e.g., `After_Hours_Mins` clamped to [0, 600])
- Reports how many out-of-range values were clipped per feature

### 8. Type Rounding
- Integer features (`Tasks_Assigned`, `Tasks_Completed`, `Context_Switches_Per_Day`, `Missed_Deadlines`, `After_Hours_Mins`, `Avg_Uninterrupted_Work_Mins`) → rounded to whole numbers
- `Standard_Hours_Logged` → rounded to 1 decimal place

> All cleaning steps produce **user-visible warnings** displayed in the UI under "Data Cleaning Notes".

---

##  Upload Section — How It Works

The upload workflow is a complete pipeline from raw file to per-employee risk analysis:

### System Architecture

```mermaid
graph TD
    subgraph Frontend ["Frontend Interface"]
        UI["Dashboard UI HTML/CSS/JS"]
        Login["Login Page"]
    end

    subgraph Backend ["Flask Server"]
        API_Predict["/predict API"]
        API_Upload["/upload API"]
        API_Chat["/chat APIs"]
        Cleaner["data_cleaner.py"]
    end

    subgraph ML_Pipeline ["Machine Learning"]
        RF["Random Forest Model"]
        SHAP["SHAP Explainer"]
    end

    subgraph External ["External Services"]
        Gemini["Google Gemini 2.5 API"]
    end

    Login -->|Auth| UI
    UI -->|JSON Data| API_Predict
    UI -->|CSV File| API_Upload
    UI -->|Chat Context| API_Chat
    
    API_Upload --> Cleaner
    Cleaner --> RF
    API_Predict --> RF
    
    RF --> SHAP
    SHAP -->|"Risk & Factors"| Backend
    
    API_Chat <-->|"Prompt & Response"| Gemini
```

### Data Flow Diagram

```mermaid
flowchart LR
    User(["User"])
    
    subgraph System ["System"]
        UI["Web Interface"]
        Backend["Flask App"]
        ML["ML Models"]
    end
    
    User -- "Enters Data / Uploads CSV" --> UI
    UI -- "Validates & Sends JSON/FormData" --> Backend
    Backend -- "Cleans & Formats Data" --> ML
    ML -- "Scores & SHAP Values" --> Backend
    Backend -- "Risk Level & Recommendations" --> UI
    UI -- "Visualizes Results" --> User
```

### Application Workflow Flowchart

```mermaid
flowchart TD
    Start(["Start"]) --> Login{"Authenticated?"}
    Login -- No --> LoginPage["Login Page"]
    LoginPage --> Auth["Authenticate"]
    Auth --> Login
    Login -- Yes --> Dashboard["Dashboard"]
    
    Dashboard --> InputMode{"Select Mode"}
    
    InputMode -- Manual --> ManualInput["Enter 7 Metrics"]
    ManualInput --> Submit["Submit Data"]
    
    InputMode -- Batch --> UploadFile["Upload CSV/Excel"]
    UploadFile --> Cleaner["data_cleaner.py"]
    Cleaner --> Submit
    
    Submit --> ModelPredict["Random Forest Predicts Score"]
    ModelPredict --> ShapExplain["SHAP Explains Factors"]
    
    ShapExplain --> ClassifyRisk["Classify Risk & Add Recommendations"]
    ClassifyRisk --> Display["Render UI Dashboards"]
    
    Display --> Chat{"Ask AI?"}
    Chat -- Yes --> Prompt["Send Context to Gemini"]
    Prompt --> AI["AI Responds"]
    AI --> Chat
    
    Chat -- No --> End(["End Session"])
```


---

##  Getting Started

### Prerequisites

- **Python 3.10+** installed ([Download](https://www.python.org/downloads/))
- **pip** (comes with Python)
- **Git** (to clone the repository)

### Installation & Running

```bash
# 1. Clone the repository
git clone https://github.com/soypremshandilya/Employee-Burnout-Detection-System.git
cd Employee-Burnout-Detection-System

# 2. (Optional but recommended) Create a virtual environment
python -m venv venv

# Activate it:
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up Environment Variables
# Create a .env file in the root directory:
touch .env

# Add the following variables to .env:
# Gemini API key (Required for AI Chat features):
GEMINI_API_KEY=your_api_key_here

# Authentication credentials (Optional - defaults provided):
APP_SECRET_KEY=change-this-to-a-random-secret-key

# 5. Run the application
python app.py
```

The server will start on **http://localhost:5000**. Open this URL in your browser to access the landing page.

### What Happens at Startup

1. Flask loads and serves the static frontend
2. The pre-trained `burnout_model.pkl` (~18 MB) is loaded into memory
3. SHAP `TreeExplainer` is initialized (takes a few seconds on first load)
4. Authentication system is configured with your credentials
5. The server prints `Ready!` when fully initialized

### First Time Setup

1. **Visit the landing page** at `http://localhost:5000`
2. **Click "Get Started"** to go to the login page
3. **Login** with the credentials from your `.env` file (or defaults)
4. **Access the dashboard** to start analyzing employee burnout risk

### (Optional) Retrain the Model

If you want to retrain the model from scratch:

```bash
# Generate fresh training data (optional)
python generate_sample_data.py

# Train the model
python train_model.py
# This will output MAE and R² scores and save a new burnout_model.pkl
```

---

##  API Endpoints

### Authentication Endpoints

### `GET /`
Serves the landing page (`static/landing.html`) - public access.

### `GET /login`
Serves the login page (`static/login.html`) - public access.

### `POST /login`
Processes login authentication.

**Request Body:**
```json
{
  "username": "admin",
  "password": "Burnout123!"
}
```

**Response (Success):**
```json
{
  "success": true,
  "redirect": "/dashboard"
}
```

**Response (Failure):**
```json
{
  "success": false,
  "error": "Invalid credentials"
}
```

### `GET /dashboard`
Serves the main application dashboard (`static/index.html`) - **requires authentication**.

### `GET /logout`
Logs out the current user and redirects to landing page - **requires authentication**.

### Analysis Endpoints (All Require Authentication)

### `POST /predict`
Single-employee prediction via JSON - **requires authentication**.

**Request Body:**
```json
{
  "Tasks_Assigned": 30,
  "Tasks_Completed": 18,
  "Context_Switches_Per_Day": 15,
  "Avg_Uninterrupted_Work_Mins": 25,
  "Standard_Hours_Logged": 45,
  "After_Hours_Mins": 300,
  "Missed_Deadlines": 3
}
```

**Response:**
```json
{
  "risk_score": 72.4,
  "risk_level": "High",
  "risk_color": "#f97316",
  "risk_emoji": "🔶",
  "factors": [
    {
      "feature": "After_Hours_Mins",
      "label": "After-Hours Work (min)",
      "value": 300,
      "impact": 12.5,
      "direction": "Increases risk"
    }
  ],
  "recommendations": [
    {
      "title": "Reduce After-Hours Work",
      "desc": "Excessive after-hours work is a major burnout driver...",
      "icon": "🌙"
    }
  ],
  "base_value": 45.2
}
```

### `POST /upload`
Batch prediction via file upload (`multipart/form-data`) - **requires authentication**.

**Request:** Form data with a `file` field containing a CSV or Excel file.

**Response:**
```json
{
  "results": [ /* array of per-employee results (same structure as /predict) */ ],
  "total_employees": 25,
  "warnings": ["Filled 2 missing value(s) in 'After_Hours_Mins' with median (180.0)"],
  "base_value": 45.2
}
```

### `GET /download-sample`
Downloads the `sample_raw_company_data.csv` file for testing the upload feature - **requires authentication**.

### `POST /chat/context`
Context-aware AI chat that answers questions based on the current employee's burnout analysis - **requires authentication**. Requires a valid `GEMINI_API_KEY`.

### `POST /chat/general`
General-purpose AI chat assistant that provides helpful answers on any topic - **requires authentication**. Requires a valid `GEMINI_API_KEY`.

---

## 📋 Sample Data

The project includes two datasets:

| File                            | Purpose                           | Rows | Description                                                                |
|:--------------------------------|:----------------------------------|:----:|:---------------------------------------------------------------------------|
| `burnout_dataset_6000.csv`      | Model training data               | 6,000| Clean dataset with all 7 features + `Burnout_Risk_Score` + `Employee_ID`    |
| `sample_raw_company_data.csv`   | Upload testing                    | 25   | Messy data with inconsistent column names, extra columns, missing values   |

The sample raw data (`generate_sample_data.py`) intentionally includes:
- **Messy column names**: `"tasks assigned"`, `" Avg Focus Time (mins) "`, `"Deadlines Missed"`
- **Extra non-model columns**: `Employee Name`, `Department`, `Email`, `Join Date`
- **Missing values**: 5 randomly placed `NaN` cells
- All of these are handled automatically by the data cleaning pipeline

---

## 📸 Screenshots

> Run the application locally and explore the two modes:
> - **Manual Input** — adjust sliders and click "Analyze Burnout Risk"
> - **Upload Data** — upload a CSV and view batch results with per-employee modals

<details>
  <summary>View Dashboard Screenshots</summary>
  
  ![Dashboard Top](screenshot-1.png)
  <br/>
  ![Input Section](screenshot-2.png)
  <br/>
  ![Analysis Results](screenshot-3.png)
  <br/>
  ![Batch Upload](screenshot-4.png)
  <br/>
  ![AI Chat](screenshot-5.png)
</details>

---

<p align="center">
  <strong>Built with ❤️ as a Major Project for MCA</strong><br/>
  Powered by Random Forest & SHAP Explainability
</p>
