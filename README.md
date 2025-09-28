# Simple Python Request Listener

A super simple Python Flask application that listens to HTTP requests and returns responses.

## Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the application:
   ```bash
   python app.py
   ```

## Endpoints

- `GET /` - Returns "Hello World!"
- `GET /hello` - Returns "Hello from Python!"
- `GET /hello/<name>` - Returns "Hello {name}!" where {name} is the path parameter

The application will be available at `http://localhost:5000`