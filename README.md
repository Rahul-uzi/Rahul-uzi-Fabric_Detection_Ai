# FabricAI Frontend

FabricAI is a smart fabric recognition web app. Users can upload a fabric image, send it to the AI backend, and view predicted fabric types with confidence scores.

## Features

- Image upload with click-to-browse and drag-and-drop support
- Live image preview
- Fabric prediction through FastAPI backend
- Top prediction list with confidence progress bars
- Loading skeleton while the model is processing
- Dark mode toggle with localStorage persistence
- Share, save image, and download PDF result actions
- Responsive single-page layout

## Tech Stack

- React 19
- Vite 8
- Tailwind CSS 4
- JavaScript / JSX
- Font Awesome icons
- jsPDF for PDF export
- FastAPI backend integration through `VITE_API_URL`

## Screenshots

### Home / Hero Section

<img width="1902" height="1078" alt="Screenshot 2026-05-10 201445" src="https://github.com/user-attachments/assets/72e8e9ef-f247-460a-8b09-e937cdb24025" />

### Upload Interface

<img width="1901" height="1077" alt="Screenshot 2026-05-10 201506" src="https://github.com/user-attachments/assets/00880208-d3a7-4c9b-a161-b861c0021414" />

### Results Section

<img width="1901" height="1077" alt="Screenshot 2026-05-10 201520" src="https://github.com/user-attachments/assets/62369487-272b-4b10-bd4a-cdf654d1780a" />

### How It Works

<img width="1901" height="1075" alt="Screenshot 2026-05-10 201538" src="https://github.com/user-attachments/assets/000773b5-e766-4cc6-9c77-e28a1d84b4bf" />

### About / Details

<img width="1900" height="1077" alt="Screenshot 2026-05-10 201554" src="https://github.com/user-attachments/assets/7f69fbd9-a4ea-4c2a-84aa-1ca5e88bd877" />

### Pricing / Contact

<img width="1897" height="1078" alt="Screenshot 2026-05-10 201605" src="https://github.com/user-attachments/assets/cbaa3a7a-3a5c-4f6c-86f0-e46ad0a3ecd2" />

### Dark Mode

<img width="1896" height="1078" alt="Screenshot 2026-05-10 201624" src="https://github.com/user-attachments/assets/0ae4d81f-bfe2-488a-9692-21fe8c54d9cd" />


## Frontend Workflow

```text
User opens the app
  -> uploads a fabric image
  -> React stores the selected file and preview URL
  -> user clicks Identify Fabric
  -> frontend sends FormData to the backend
  -> backend returns fabric predictions
  -> Results component displays confidence scores
```

## API Configuration

Create a `.env` file in the `Frontend/` folder if the backend is not running on the default URL:

```text
VITE_API_URL=http://127.0.0.1:8000
```

If `VITE_API_URL` is not set, the app uses:

```text
http://127.0.0.1:8000
```

## Run Locally

```bash
npm install
npm run dev
```

The Vite development server usually runs at:

```text
http://localhost:5173
```

## Build

```bash
npm run build
```

## Preview Production Build

```bash
npm run preview
```

