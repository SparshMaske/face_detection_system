# Smart Visitor Monitoring & Verification System

A comprehensive AI-powered visitor monitoring system with face recognition, real-time tracking, and automated reporting.

## Features

- **Real-time Face Recognition**: AI-powered face detection and recognition using InsightFace
- **Staff Exclusion**: Automatically exclude registered staff from visitor logs
- **Live Monitoring**: Real-time camera feeds with face detection overlays
- **Session Tracking**: Accurate entry/exit time logging with duration tracking
- **Comprehensive Reports**: PDF and Excel reports with visitor thumbnails and timestamps
- **Analytics Dashboard**: Visualize visitor trends, peak hours, and footfall data
- **Multi-camera Support**: Manage multiple camera feeds simultaneously
- **Role-based Access**: Admin and viewer roles with appropriate permissions
- **Dark Mode**: Eye-friendly interface for control room environments 


## Technology Stack

### Backend
- Flask (Python web framework)
- PostgreSQL (Database)
- InsightFace (Face recognition)
- OpenCV (Image processing)
- ReportLab (PDF generation)
- JWT (Authentication)
- SocketIO (Real-time updates)

### Frontend
- React 19
- React Router
- Axios (HTTP client)
- Recharts (Data visualization)
- Plain CSS with light/dark themes
- Polling for live updates

## Installation

### Prerequisites
- Python 3.9+ (Docker image uses 3.11)
- Node.js 16+
- PostgreSQL 12+
- Webcam or RTSP camera

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Set up database
createdb visitor_monitoring
psql visitor_monitoring < ../database/schema.sql

# Configure environment: create backend/.env (see Configuration below)

# Run backend
python app.py
```

### Frontend Setup

```bash
cd frontend-stable
npm install
npm start
```

## Configuration

### Environment Variables

Create `.env` file in backend directory:

```
DATABASE_URL=postgresql://visitor_user:visitor_pass@localhost:5432/visitor_monitoring
SECRET_KEY=your-secret-key
JWT_SECRET_KEY=your-jwt-secret
FLASK_ENV=development
```

### Default Credentials

- **Username**: admin
- **Password**: admin123
- ⚠️ Change immediately in production!

## Usage

1. **Login**: Access the system at `http://localhost:3000`
2. **Add Staff**: Navigate to Staff Management and upload staff photos
3. **Configure Cameras**: Set up camera streams in Settings
4. **Start Monitoring**: View live feed and track visitors
5. **Generate Reports**: Create PDF reports for any date range

## API Documentation

See [docs/API.md](docs/API.md) for complete API documentation.

## Docker Deployment

```bash
docker compose up --build -d
```

## Raspberry Pi Offline Access Point Deployment

Use this mode for fully offline operation with Raspberry Pi hosting:
- frontend
- backend
- database
- its own Wi-Fi AP

You can boot the Pi, scan Wi-Fi + App QR from phone, and use the system without internet.

Detailed steps:
- `docs/LOCAL_AND_RPI_OFFLINE_DEPLOY.md`

## Project Structure

```
backend/          Flask API: routes/, services/ (face recognition, reports, LED), models/
frontend-stable/  React dashboard
database/         schema.sql + seed.sql
docker/           Dockerfiles + nginx config
raspberry_pi/     Offline access-point deployment scripts
docs/             API, deployment and project docs
```

## License

Proprietary - All rights reserved

## Support

For issues and questions, please contact the development team.
