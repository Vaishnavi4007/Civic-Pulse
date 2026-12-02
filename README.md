# Civic-Pulse

Civic-Pulse is an AI-powered pothole detection, reporting, and tracking system. It enables citizens to submit pothole reports with images and GPS coordinates, uses a TensorFlow CNN to assist verification, and provides role-based dashboards for super administrators, regional administrators, workers, and citizens.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [User Roles](#user-roles)
- [AI Pothole Detection](#ai-pothole-detection)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Database](#database)
- [Application Routes](#application-routes)
- [Workflow](#workflow)
- [Security and Limitations](#security-and-limitations)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Overview

Civic-Pulse provides a complete workflow for pothole management:

1. Citizens register and submit pothole reports.
2. Uploaded images are analyzed by a pre-trained CNN.
3. GPS location, severity, and AI confidence determine report priority.
4. Nearby reports are detected as possible duplicates.
5. Super and regional administrators verify, review, and assign reports.
6. Workers accept assignments and submit repair evidence.
7. Regional administrators approve or reject repair submissions.

The project uses Flask for the web application and SQLite for local data storage. The frontend is built with HTML templates and static CSS/JavaScript assets.

## Key Features

- Citizen registration and secure login
- Pothole image upload with a 5 MB size limit
- JPG, JPEG, PNG, and WEBP image support
- TensorFlow-based pothole classification
- AI confidence and priority score calculation
- GPS-based duplicate detection within 50 metres
- 2-kilometre geographic area grouping
- Role-based access control
- Regional report filtering
- Worker assignment and reassignment
- Before-and-after repair image tracking
- Regional repair approval workflow
- Interactive map view for authorized management users
- SQLite database initialization and migrations
- Secure uploaded-image access

## User Roles

| Role | Responsibilities |
|---|---|
| **Citizen** | Register, submit pothole reports, view personal reports, and track status |
| **Regional Admin** | Manage reports in an assigned region, create workers, verify reports, assign workers, and approve repairs |
| **Super Admin** | Manage the complete system, configure regions, and create regional administrators |
| **Worker** | Accept assignments, update repair progress, upload repair evidence, and complete assigned work |

## AI Pothole Detection

The repository includes a TensorFlow Keras CNN model:

- Model file: `ai_model/pothole_cnn.keras`
- Prediction module: `ai_model/predict.py`
- Input size: `128 × 128 × 3`
- Output threshold: `0.5`

Prediction labels:

- **Pothole** — model score is 0.5 or greater
- **Normal Road** — model score is below 0.5

The application converts the prediction into a percentage confidence and uses it when calculating the pothole priority score.

> The AI prediction is a decision-support feature. It does not replace human inspection or official public-infrastructure verification.
> Data set - https://www.kaggle.com/code/farzadnekouei/pothole-segmentation-for-road-damage-assessment/log

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Database | SQLite |
| AI/ML | TensorFlow, Keras, NumPy |
| Image Processing | Pillow, TensorFlow Keras utilities |
| Authentication | Werkzeug password hashing and Flask sessions |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Gunicorn-compatible WSGI application |

## Repository Structure

```text
.
├── ai_model/
│   ├── pothole_cnn.keras
│   ├── predict.py
│   ├── split_dataset.py
│   └── train_cnn.py
├── static/
│   ├── css/
│   └── js/
├── templates/
│   ├── dashboard.html
│   ├── index.html
│   ├── login.html
│   ├── map.html
│   ├── register.html
│   ├── regional_admin_dashboard.html
│   ├── report.html
│   ├── super_admin_dashboard.html
│   └── worker_dashboard.html
├── app.py
├── database.py
├── check_data.py
├── check_db.py
├── create_admin.py
├── reset_admin.py
├── requirements.txt
├── .python-version
└── .gitignore
```

## Getting Started

### Prerequisites

- Python 3.11 or newer
- `pip`
- A virtual environment tool such as `venv`
- TensorFlow-compatible system libraries

### Installation

Clone the repository:

```bash
git clone https://github.com/Vaishnavi4007/Civic-Pulse.git
cd Civic-Pulse
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Run the Application

Initialize the database if needed:

```bash
python database.py
```

Start the Flask development server:

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

For production-style hosting, the app may be started with Gunicorn:

```bash
gunicorn app:app
```

## Environment Variables

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Session signing secret; defaults to a local development value if unset |
| `INITIAL_SUPER_ADMIN_EMAIL` | Email of the initial super administrator |
| `INITIAL_SUPER_ADMIN_SETUP_KEY` | Required setup key used during super-admin registration |

Example:

```bash
export SECRET_KEY="replace-this-with-a-long-random-secret"
export INITIAL_SUPER_ADMIN_EMAIL="admin@example.com"
export INITIAL_SUPER_ADMIN_SETUP_KEY="replace-with-a-private-setup-key"
python app.py
```

On Windows PowerShell:

```powershell
$env:SECRET_KEY="replace-this-with-a-long-random-secret"
$env:INITIAL_SUPER_ADMIN_EMAIL="admin@example.com"
$env:INITIAL_SUPER_ADMIN_SETUP_KEY="replace-with-a-private-setup-key"
python app.py
```

## Database

Civic-Pulse uses SQLite and creates `civicpulse.db` in the project directory.

The database module initializes tables for:

- Users and account roles
- Regions and regional administrators
- Pothole reports
- AI predictions and verification status
- Duplicate report links
- Geographic area groups
- Worker assignments
- Repair updates and approval history

Default regions include:

- Hyderabad, Telangana
- Visakhapatnam, Andhra Pradesh
- Vijayawada, Andhra Pradesh
- Guntur, Andhra Pradesh

Useful database utility scripts:

```bash
python check_db.py
python check_data.py
python create_admin.py
python reset_admin.py
```

Review utility scripts before running them because some may create or reset account records.

## Application Routes

Representative routes include:

| Route | Function |
|---|---|
| `/` | Public landing page |
| `/register` | Citizen or configured super-admin registration |
| `/login` | User authentication |
| `/dashboard` | Citizen dashboard or role-based redirect |
| `/report` | Submit a pothole report |
| `/map-view` | Map view for administrators |
| `/super-admin` | Super-admin dashboard |
| `/regional-admin` | Regional-admin dashboard |
| `/worker` | Worker dashboard |
| `/logout` | End the current session |

## Workflow

### Citizen Reporting

1. Citizen logs in and selects a region.
2. Citizen uploads an image and enters a severity level.
3. Browser or device GPS coordinates are submitted.
4. The CNN predicts whether the image contains a pothole.
5. The system detects duplicates within a 50-metre radius.
6. A priority score is assigned to the report.

### Administration

1. Regional or super administrators verify the report.
2. Management users can confirm a pothole, reject it, or request more information.
3. A regional administrator assigns a confirmed report to a worker in the same region.

### Repair Tracking

1. Worker accepts or starts the assignment.
2. Worker uploads an after-repair image and optional notes.
3. Regional administrator approves or rejects the repair.
4. Approved reports are marked resolved and linked to the repair image.

## Security and Limitations

- Change `SECRET_KEY` and the initial-admin setup key before deployment.
- The application should be served over HTTPS in production.
- SQLite is suitable for development and small deployments but may require migration to PostgreSQL or another database for horizontal scaling.
- Uploaded content should be backed by antivirus scanning and stricter media validation for public deployment.
- GPS coordinates can be inaccurate or omitted by a user/device.
- AI predictions should not be treated as authoritative civic-district inspection results.
- Add CSRF protection, rate limiting, audit logging, and automated tests before public production use.
- Replace development account setup scripts with a managed administrative provisioning process in production.

## Contributing

Contributions are welcome. Suggested improvements include:

- Add automated unit and integration tests.
- Add a `.env.example` file and environment configuration library.
- Improve AI model validation and report model metrics.
- Move to a production database for multi-instance deployment.
- Add notifications for report status changes.
- Improve accessibility and mobile responsiveness.
- Add image metadata validation and malware scanning.
- Implement CSRF tokens, rate limiting, and audit logs.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make focused changes.
4. Test the application.
5. Open a pull request.

## Author

**Vaishnavi4007**

GitHub: [@Vaishnavi4007](https://github.com/Vaishnavi4007)

## License

No license has been specified for this repository. Reuse, redistribution, or commercial use requires permission from the repository owner until a license is added.
