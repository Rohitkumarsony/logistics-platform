# Logistics Platform

A modern web-based logistics and moving services platform built with FastAPI. This application provides a seamless interface for customers to request moving services, get quotes, and schedule pickups.

## Features

- **Multi-page Website**: Home, About, Services, Location, and Contact pages
- **Contact Form**: User-friendly form for service requests with validation
- **Email Notifications**: Automated email notifications for new service requests
- **Date Validation**: Ensures shifting dates are not in the past
- **Location Management**: Pickup and drop-off location tracking
- **Image Serving**: Optimized image delivery system
- **Background Tasks**: Asynchronous email processing using FastAPI BackgroundTasks

## Project Structure

```
logistics-platform/
├── src/
│   ├── app/
│   │   ├── models.py       # Pydantic models for data validation
│   │   ├── routers.py      # API routes and endpoints
│   │   └── services.py     # Business logic and email services
│   ├── static/
│   │   ├── home.html       # Landing page
│   │   ├── about.html      # About us page
│   │   ├── service.html    # Services offered
│   │   ├── location.html   # Service locations
│   │   ├── contact.html    # Contact form page
│   │   └── image/          # Static images directory
│   └── main.py             # Application entry point
├── Dockerfile              # Docker configuration
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## Technology Stack

- **Backend**: FastAPI (Python)
- **Validation**: Pydantic models
- **Email**: Background task processing
- **Frontend**: HTML/CSS/JavaScript
- **Containerization**: Docker

## Installation

### Prerequisites

- Python 3.8+
- pip

### Local Setup

1. Clone the repository:
```bash
git clone https://github.com/Rohitkumarsony/logistics-platform.git
cd logistics-platform
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run the application:
```bash
cd src
uvicorn main:app --reload
```

5. Access the application at `http://localhost:8000`

### Docker Setup

1. Build the Docker image:
```bash
docker build -t logistics-platform .
```

2. Run the container:
```bash
docker run -p 8000:8000 logistics-platform
```

## API Endpoints

### Web Pages
- `GET /` - Home page
- `GET /about` - About page
- `GET /services` - Services page
- `GET /location` - Location page
- `GET /contact` - Contact page

### Resources
- `GET /images/{image_name}` - Serve static images

### Form Submission
- `POST /send-email` - Submit contact form with service request

#### Request Body (Form Data)
```
form_fields[field_1712b6c]: Phone number (10 digits)
form_fields[field_5e7c41d]: Pickup location
form_fields[field_30c420f]: Shifting date (YYYY-MM-DD)
form_fields[name]: Name (optional)
```

## Form Validation Rules

1. **Phone Number**: Must be exactly 10 digits
2. **Pickup/Drop Location**: Cannot contain "test" keyword
3. **Locations**: Pickup and drop-off locations must be different
4. **Shifting Date**: Must be today or a future date
5. **All Fields**: Required fields must not be empty

## Environment Variables

Configure the following environment variables for email functionality:

- `SMTP_HOST` - SMTP server hostname
- `SMTP_PORT` - SMTP server port
- `SMTP_USER` - Email username
- `SMTP_PASSWORD` - Email password
- `FROM_EMAIL` - Sender email address
- `TO_EMAIL` - Recipient email address for notifications

## Development

### Running Tests
```bash
pytest tests/
```

### Code Formatting
```bash
black src/
```

### Linting
```bash
flake8 src/
```

## Security Features

- UUID-based request tracking
- Input validation and sanitization
- Protection against test/spam submissions
- Form field validation
- Background task processing for security

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, email support@logistics-platform.com or create an issue in the repository.

## Acknowledgments

- FastAPI framework for rapid API development
- Pydantic for data validation
- The open-source community for various tools and libraries used in this project