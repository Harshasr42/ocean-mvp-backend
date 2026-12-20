# FastAPI backend

FastAPI service prototype for the marine data projects. This is the backend, not the dashboard.

**Related repos:** [Integrated dashboard](https://github.com/Harshasr42/ocean-integrated-platform) · [Model training and tests](https://github.com/Harshasr42/ocean-mvp-streamlit) · [Earlier demo with mock storage](https://github.com/Harshasr42/-ocean-mvp-streamlit-demo)

## Features

- Species data management
- Vessel tracking
- eDNA data processing
- Catch report submission
- ML predictions for species abundance
- User authentication

## API Endpoints

- `GET /api/species` - Get species data
- `GET /api/vessels` - Get vessel information
- `GET /api/edna` - Get eDNA data
- `POST /api/catch-reports` - Submit catch reports
- `POST /api/predict` - Get ML predictions
- `POST /api/auth/login` - User authentication

## Deployment

This backend is designed to be deployed on Render.com.

## Local Development

```bash
pip install -r requirements.txt
uvicorn simple_main:app --reload
```

The API will be available at `http://localhost:8001`
