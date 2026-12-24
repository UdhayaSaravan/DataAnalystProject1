# Employee Data Analytics Application

A web-based data analytics application built using Python and Django that allows users to upload CSV datasets, analyze data, perform numerical calculations, and generate user-selected visualizations through a user-friendly interface.

## Live Demo

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Application-brightgreen?style=for-the-badge)](https://dataanalystproject1.onrender.com)

**Live Application:** https://dataanalystproject1.onrender.com

The application is successfully deployed on Render.

> Note: The application is hosted on Render's free plan. Initial loading may take 50–60 seconds or longer due to server inactivity.

## Features

### CSV File Management

- Upload employee datasets in CSV format.
- Store uploaded files using Django FileSystemStorage.
- Maintain the selected dataset using Django sessions.
- Automatically retrieve dataset column names.

### Pandas - Data Analysis

- Display the complete dataset.
- View the first and last five records.
- Identify the number of rows and columns.
- Retrieve column names.
- Generate descriptive statistical summaries.

### NumPy - Numerical Operations

- Convert numerical data into arrays.
- Calculate sum and average.
- Find maximum and minimum values.
- Handle missing and non-numeric values during numerical conversion.

### Matplotlib - Data Visualization

- Generate bar charts.
- Generate line charts.
- Generate pie charts.
- Dynamically select X-axis and Y-axis columns.
- Display generated charts as Base64-encoded images.

### User Interface

- Responsive web design.
- Dynamic dropdown menus.
- Simple navigation between modules.
- Tabular data and chart visualization.
- Custom color theme.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Backend programming |
| Django | Web application framework |
| Pandas | Data analysis and manipulation |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive design |
| SQLite | Django database and session management |
| Gunicorn | Production WSGI server |
| WhiteNoise | Static file management |
| Git and GitHub | Version control |
| Render | Cloud hosting and deployment |

## Project Structure

```text
DataAnalystProject1/
├── DataAnalytics/
│   ├── app1/
│   │   ├── views.py
│   │   ├── urls.py
│   │   ├── models.py
│   │   └── apps.py
│   ├── DataAnalytics/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── asgi.py
│   │   └── wsgi.py
│   ├── templates/
│   │   ├── home.html
│   │   ├── pandas.html
│   │   ├── numpy.html
│   │   └── matplotlib.html
│   ├── static/
│   │   └── style.css
│   └── manage.py
├── .python-version
├── requirements.txt
├── .gitignore
└── README.md
```

## Application Workflow

1. The user uploads a CSV dataset.
2. Django stores the uploaded file in the media directory.
3. The uploaded filename is maintained using sessions.
4. Pandas reads the CSV file and creates a DataFrame.
5. The user selects Pandas, NumPy, or Matplotlib.
6. The backend performs the selected operation.
7. The result is displayed through Django HTML templates.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/UdhayaSaravan/DataAnalystProject1.git
cd DataAnalystProject1
```

### 2. Create a virtual environment

```powershell
python -m venv .venv
```

### 3. Activate the virtual environment

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```powershell
pip install -r requirements.txt
```

### 5. Configure the Django secret key

```powershell
$env:DJANGO_SECRET_KEY = python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

### 6. Apply database migrations

```powershell
python .\DataAnalytics\manage.py migrate
```

### 7. Run the development server

```powershell
python .\DataAnalytics\manage.py runserver
```

Open the application in your browser:

http://127.0.0.1:8000/

## Sample Dataset

The application supports CSV files with customizable columns.

Example employee dataset:

| Employee_ID | Name | Department | Age | Salary |
|-------------|------|------------|-----|--------|
| 101 | Ravi | IT | 24 | 35000 |
| 102 | Priya | HR | 25 | 45000 |
| 103 | Arun | Finance | 28 | 55000 |

The above dataset is illustrative. Users can upload their own non-sensitive CSV files for analysis.

## Concepts Implemented

- Django web application development
- URL routing and function-based views
- GET and POST requests
- Session management
- File handling and CSV processing
- Django Template Language
- Data analysis and numerical computation
- Data visualization
- Base64 image encoding
- Responsive frontend development
- Environment-based configuration
- Cloud deployment using Render

## Deployment

The application is deployed on Render using Gunicorn as the production WSGI server and WhiteNoise for serving static files.

- Hosting Platform: Render
- Runtime: Python 3
- Web Server: Gunicorn
- Static File Management: WhiteNoise
- Version Control: GitHub

The free hosting instance uses temporary local storage. Uploaded files and SQLite data may be lost when the service restarts.

## Future Enhancements

- Advanced data cleaning and filtering
- Excel file support
- Additional statistical operations
- Interactive charts using Plotly
- User authentication and personalized dashboards
- Export analytical reports as PDF or Excel
- Machine learning integration
- Persistent cloud storage and PostgreSQL integration

## Learning Outcomes

This project demonstrates the practical integration of Python data analytics libraries with Django web development. It strengthened my understanding of backend development, dataset processing, numerical analysis, data visualization, frontend-backend communication, version control, and cloud deployment.

## Author

**Udhaya Saravanan**

IT Graduate | Aspiring Software Developer and Data Analyst

- GitHub: https://github.com/UdhayaSaravan
- Source Code: https://github.com/UdhayaSaravan/DataAnalystProject1
- Live Application: https://dataanalystproject1.onrender.com
