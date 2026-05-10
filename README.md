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

![FabricAI screenshot 1](https://github.com/user-attachments/assets/8b3972c6-b63a-4e1d-8036-cb85974c58e6)

### Upload Interface

![FabricAI screenshot 2](https://github.com/user-attachments/assets/eec08ce4-a486-4dad-b95c-123287c165e4)

### Results Section

![FabricAI screenshot 3](https://github.com/user-attachments/assets/0ccf3c69-3b41-4fa7-acc1-e498020b5629)

### How It Works

![FabricAI screenshot 4](https://github.com/user-attachments/assets/7b1062b4-cd29-44ed-918f-3ac9847fd496)

### About / Details

![FabricAI screenshot 5](https://github.com/user-attachments/assets/79c20906-1ea3-4a97-8b5d-f2eebc286ca2)

### Pricing / Contact

![FabricAI screenshot 6](https://github.com/user-attachments/assets/9d39a518-586a-4b15-88e8-c71bebfc750a)

### Footer / Final View

![FabricAI screenshot 7](https://github.com/user-attachments/assets/fe43abfc-28a4-4375-9b53-7b98c33e05e6)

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

