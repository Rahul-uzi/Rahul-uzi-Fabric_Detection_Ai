# FabricAI Project Analysis

## 1. Project Overview

FabricAI is a web-based AI fabric recognition application. The system allows a user to upload a fabric image from the browser, sends that image to a Python backend, runs an AI model prediction, and returns the most likely fabric classes with confidence scores.

The project is organized as a two-part application:

- `Frontend/`: React single-page application built with Vite and Tailwind CSS.
- `Backend/`: FastAPI service that loads a trained YOLO model and exposes image classification endpoints.

The core purpose of the project is to identify fabric types such as Cotton, Silk, Wool, Polyester, or other model-defined classes from an uploaded image.

## 2. Business / Product Goal

The application is positioned as a smart fabric recognition tool for:

- Fashion designers
- Textile sourcing teams
- Tailors
- Fabric sellers
- Students or researchers working with textile classification
- Fabric enthusiasts and archive maintainers

The product flow is intentionally simple:

1. User uploads a fabric image.
2. AI model analyzes the image.
3. User receives top predictions with confidence values.
4. User can share, save, or export the result.

## 3. High-Level Architecture

```text
User Browser
    |
    | Upload image using React UI
    v
Frontend: React + Vite + Tailwind
    |
    | POST multipart/form-data
    | /classify/
    v
Backend: FastAPI + Uvicorn
    |
    | Temporary image file
    v
YOLO Model: best.pt
    |
    | Top-5 class predictions
    v
FastAPI JSON Response
    |
    v
React Results UI
```

The architecture is a classic client-server model:

- The frontend handles user interaction, image preview, loading states, result visualization, theme toggling, and local history.
- The backend handles model loading, file upload processing, AI inference, confidence formatting, and JSON API responses.
- The AI model is stored locally inside the backend folder as `best.pt`.

## 4. Technology Stack

### Frontend Stack

| Area | Technology | Purpose |
| --- | --- | --- |
| UI framework | React 19 | Component-based frontend development |
| Build tool | Vite 8 | Fast development server and production build |
| Styling | Tailwind CSS 4 | Utility-first responsive UI styling |
| Language | JavaScript / JSX | Frontend logic and components |
| Icons | Font Awesome CDN | UI icons used throughout the interface |
| PDF export | jsPDF CDN | Generates downloadable result reports |
| State storage | localStorage | Stores theme and recent prediction history |
| Package manager | npm | Dependency and script management |
| Linting | ESLint | Static code quality checks |

### Backend Stack

| Area | Technology | Purpose |
| --- | --- | --- |
| API framework | FastAPI | REST API for health checks and classification |
| Server | Uvicorn | ASGI server for running FastAPI |
| AI model library | Ultralytics YOLO | Loads and runs the trained fabric model |
| Image processing support | OpenCV Python | Image-related dependency used by ML stack |
| Upload handling | python-multipart | Enables multipart file uploads in FastAPI |
| Environment config | python-dotenv | Loads `.env` values for host/port |
| Model artifact | `best.pt` | YOLO model used for prediction |
| Additional ML assets | `fabric_model.pth` | Extra PyTorch model file present in backend |

### Development / Tooling

| Tool | Purpose |
| --- | --- |
| Git | Version control |
| npm scripts | Frontend dev/build/lint/preview |
| Python virtual environment | Recommended backend dependency isolation |
| `.env` | Optional backend host/port configuration |

## 5. Repository Structure

```text
Fabric/
  Backend/
    main.py
    requirements.txt
    best.pt
    fabric_model.pth
    __pycache__/

  Frontend/
    index.html
    package.json
    package-lock.json
    vite.config.ts
    tsconfig.json
    eslint.config.js
    README.md
    public/
      favicon.svg
      icons.svg
    src/
      main.jsx
      App.jsx
      App.css
      index.css
      assets/
        hero.png
        react.svg
        vite.svg
      components/
        Navbar.jsx
        Hero.jsx
        HowItWorks.jsx
        Results.jsx
        About.jsx
        Testimonials.jsx
        Pricing.jsx
        Contact.jsx
        Footer.jsx
    dist/
```

Important note: `node_modules/`, `dist/`, `__pycache__/`, and temporary/cache folders are generated outputs and should usually not be committed to production repositories.

## 6. Frontend Architecture

The frontend is a React single-page application.

### Entry Point

`Frontend/src/main.jsx`

- Imports global CSS.
- Renders the root React app into `#root`.
- Wraps the app in `StrictMode`.

### Main Application Container

`Frontend/src/App.jsx`

Responsibilities:

- Maintains dark mode state.
- Maintains selected image file and preview URL.
- Maintains prediction state.
- Maintains loading state.
- Sends uploaded image to the backend.
- Stores the latest prediction in localStorage history.
- Coordinates all page sections.

Key frontend state:

```text
darkMode      -> true/false, persisted in localStorage as "theme"
imageFile     -> uploaded File object
imageSrc      -> browser preview data URL
predictions   -> null, "error", or prediction array
loading       -> true/false during API request
```

### Component Breakdown

| Component | Role |
| --- | --- |
| `Navbar.jsx` | Sticky header, navigation links, dark mode toggle, classifier shortcut |
| `Hero.jsx` | Main upload area, drag-and-drop handling, image preview |
| `HowItWorks.jsx` | Explains upload, AI analysis, and result flow |
| `Results.jsx` | Shows uploaded image, prediction list, confidence bars, loading skeletons, export/share/save actions |
| `About.jsx` | Product description |
| `Testimonials.jsx` | Marketing/social proof section |
| `Pricing.jsx` | Basic and Pro plan cards |
| `Contact.jsx` | Contact email and social icons |
| `Footer.jsx` | Footer navigation and copyright |

### Frontend API Integration

In `App.jsx`, the app sends the selected file to:

```text
POST {VITE_API_URL}/classify/
```

If `VITE_API_URL` is not set, it falls back to:

```text
http://127.0.0.1:8000
```

Request format:

```text
Content-Type: multipart/form-data
Field name: file
```

Expected response:

```json
{
  "success": true,
  "predictions": [
    {
      "fabric_type": "Cotton",
      "confidence": 0.92
    }
  ],
  "mode": "AI"
}
```

### Frontend User Workflow

```text
Open app
  |
  v
Choose or drag image
  |
  v
Preview appears in Hero and Results section
  |
  v
Click "Identify Fabric"
  |
  v
React sends FormData to FastAPI
  |
  v
Loading skeleton appears
  |
  v
Predictions render with confidence bars
  |
  v
User may share, save image, export PDF, or upload another image
```

## 7. Backend Architecture

The backend is a FastAPI application in `Backend/main.py`.

### Backend Startup

At import time:

1. Loads environment variables using `load_dotenv()`.
2. Creates a FastAPI app titled `FabricAI Backend`.
3. Enables CORS for all origins.
4. Resolves the model path dynamically from the backend directory.
5. Loads the YOLO model from `best.pt`.

Model path logic:

```python
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
model_path = os.path.join(BASE_DIR, "best.pt")
model = YOLO(model_path)
```

This is good because the app can be started from different working directories and still find the model file.

### Backend API Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/` | Basic backend status message |
| `GET` | `/health` | Health check response |
| `POST` | `/classify/` | Accepts an uploaded image and returns predictions |

### Classification Flow

```text
Receive uploaded file
  |
  v
Save as temp_<filename>
  |
  v
Run model.predict(file_path)
  |
  v
Read prediction probabilities
  |
  v
Extract top 5 classes
  |
  v
Map labels to main fabric categories
  |
  v
Delete temporary file
  |
  v
Return JSON predictions
```

### Fabric Class Mapping

The backend includes a helper function:

```python
def map_to_main_class(label):
    if "cotton" in label.lower():
        return "Cotton"
    elif "silk" in label.lower():
        return "Silk"
    elif "wool" in label.lower():
        return "Wool"
    elif "polyester" in label.lower():
        return "Polyester"
    else:
        return label
```

This normalizes model labels into broader user-facing categories.

## 8. Data Flow

### Upload Request

```text
Browser File object
  -> FormData
  -> fetch()
  -> FastAPI UploadFile
  -> temporary image file
  -> YOLO model prediction
```

### Prediction Response

```text
YOLO probabilities
  -> top5 class IDs
  -> class names from model.names
  -> mapped fabric categories
  -> rounded confidence scores
  -> JSON response
  -> React state
  -> Results component UI
```

### Local Client Storage

The frontend uses localStorage for:

- Theme preference: `theme`
- Recent predictions: `fabricai_history`

The history currently stores only the top prediction and timestamp. There is no visible history UI yet.

## 9. Runtime Workflow

### Frontend Development

```bash
cd Frontend
npm install
npm run dev
```

Default Vite dev server is usually:

```text
http://localhost:5173
```

### Backend Development

```bash
cd Backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Default backend URL:

```text
http://127.0.0.1:8000
```

Alternative backend command:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

### Environment Configuration

Backend supports:

```text
HOST=127.0.0.1
PORT=8000
```

Frontend can support:

```text
VITE_API_URL=http://127.0.0.1:8000
```

## 10. API Contract

### `GET /`

Response:

```json
{
  "message": "FabricAI Backend is running!",
  "mode": "AI"
}
```

### `GET /health`

Response:

```json
{
  "status": "healthy",
  "mode": "AI",
  "message": "Using trained YOLO model"
}
```

### `POST /classify/`

Request:

```text
multipart/form-data
file: image file
```

Response:

```json
{
  "success": true,
  "predictions": [
    {
      "fabric_type": "Cotton",
      "confidence": 0.92
    },
    {
      "fabric_type": "Polyester",
      "confidence": 0.05
    }
  ],
  "mode": "AI"
}
```

## 11. Strengths of Current Implementation

- Clear separation between frontend and backend.
- Simple and understandable upload-to-prediction workflow.
- FastAPI is a good fit for ML inference APIs.
- YOLO model loading is path-safe through `BASE_DIR`.
- Frontend has a polished user journey with upload preview, loading state, prediction bars, and export/share options.
- Dark mode is implemented and persisted.
- Backend exposes health endpoints useful for deployment checks.
- API URL is configurable with `VITE_API_URL`.

## 12. Current Gaps and Risks

### Security

- CORS allows all origins with `allow_origins=["*"]`.
- Uploaded filenames are used directly in temporary file paths.
- There is no backend validation for file type, file size, or image integrity.
- Temporary files may remain if prediction fails before cleanup.

### Reliability

- `os.remove(file_path)` only runs on the success path.
- API errors are hidden from the frontend because the catch block does not expose error details.
- Model is loaded during module import, so startup fails completely if `best.pt` is missing.
- No automated tests are present.

### Performance

- Backend handles inference synchronously in the request cycle.
- No request queue, timeout handling, or concurrency guard is implemented.
- Large images are not resized or optimized before inference.

### Maintainability

- Backend code is currently all in one file.
- Frontend API logic is embedded directly in `App.jsx`.
- Some text appears with encoding issues, such as `âœ…`, `ðŸ”¥`, and `Â©`.
- `App.css` appears to contain unused Vite template styles.
- `node_modules/` and `dist/` are present in the project folder and should generally be ignored in Git.

### Product Completeness

- The pricing and testimonial sections are static.
- Prediction history is saved but not displayed.
- Contact/social links are placeholders.
- No authentication, account system, billing, or scan limit enforcement exists despite pricing UI.

## 13. Recommended Improved Architecture

For a more production-ready version, the project can evolve into this architecture:

```text
React Frontend
  |
  | HTTPS
  v
API Gateway / Reverse Proxy
  |
  v
FastAPI Backend
  |
  | validate upload
  | preprocess image
  v
Inference Service
  |
  v
YOLO / PyTorch Model
  |
  v
Structured Prediction Response
  |
  v
Database / Object Storage / Analytics
```

Recommended backend modules:

```text
Backend/
  app/
    main.py
    api/
      routes.py
    core/
      config.py
      cors.py
    services/
      model_service.py
      file_service.py
    schemas/
      prediction.py
    utils/
      class_mapping.py
  models/
    best.pt
  requirements.txt
```

Recommended frontend modules:

```text
Frontend/src/
  api/
    fabricApi.js
  components/
  hooks/
    useTheme.js
    useFabricPrediction.js
  pages/
    Home.jsx
  utils/
    history.js
```

## 14. Suggested Improvements

### High Priority

- Add `.gitignore` for `node_modules`, `dist`, `__pycache__`, temporary uploads, `.env`, and virtual environments.
- Sanitize uploaded filenames or use `tempfile.NamedTemporaryFile`.
- Wrap temporary file cleanup in `try/finally`.
- Add backend file validation for image type and size.
- Restrict CORS to the actual frontend domain in production.
- Fix encoding issues in source files.

### Medium Priority

- Move frontend API calls into a separate service file.
- Add a visible prediction history section.
- Add backend response models using Pydantic.
- Add frontend and backend error messages that are helpful but safe.
- Add tests for API health, invalid upload, and successful prediction shape.
- Add a loading/error boundary around model startup.

### Future Enhancements

- Add user accounts and scan limits.
- Store prediction history in a database.
- Add admin dashboard for model performance.
- Add model versioning and confidence thresholding.
- Add image preprocessing and compression.
- Add Docker support for easier deployment.
- Deploy frontend to Vercel/Netlify and backend to Render/Railway/AWS/GCP.

## 15. Deployment View

### Simple Deployment

```text
Frontend build:
  npm run build
  deploy Frontend/dist

Backend:
  install Python dependencies
  run uvicorn main:app
  keep best.pt beside main.py
```

### Production Deployment Recommendation

```text
Frontend:
  Static hosting/CDN

Backend:
  Containerized FastAPI app
  CPU/GPU instance depending on model performance needs
  Environment variables for CORS, host, port, model path

Storage:
  Temporary local files only, or object storage if keeping uploads

Monitoring:
  Health check on /health
  API logs
  Inference latency tracking
```

## 16. Final Summary

FabricAI is a practical AI image classification project with a clean user workflow and a straightforward full-stack architecture. The React frontend provides an approachable upload and result experience, while the FastAPI backend performs model inference using a local YOLO model file.

The current project is suitable as a prototype or academic/demo application. To make it production-ready, the biggest priorities are upload security, temporary file handling, CORS restriction, code modularization, environment setup, testing, and deployment hardening.

