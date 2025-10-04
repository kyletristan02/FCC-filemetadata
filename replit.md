# File Metadata Microservice

## Overview
This is a freeCodeCamp File Metadata Microservice project. It's a Node.js/Express application that allows users to upload files and receive metadata information (name, type, and size) about the uploaded file.

## Project Architecture
- **Backend**: Node.js with Express framework
- **File Upload Handling**: Multer middleware
- **Frontend**: Static HTML form served from views/index.html
- **Port**: 5000 (configured for Replit environment)

## Recent Changes
- 2025-10-04: Initial setup for Replit environment
  - Added multer dependency for file upload handling
  - Implemented /api/fileanalyse endpoint to return file metadata
  - Updated server to bind to 0.0.0.0:5000 for Replit compatibility
  - Created workflow for running the app
  - Added uploads/ directory to .gitignore

## Key Files
- `index.js`: Main server file with Express routes and multer configuration
- `views/index.html`: Frontend form for file uploads
- `public/style.css`: Styling for the frontend
- `package.json`: Project dependencies and scripts

## API Endpoints
- `GET /`: Serves the main HTML page with file upload form
- `POST /api/fileanalyse`: Accepts file upload and returns JSON with file metadata
  - Returns: `{ name: string, type: string, size: number }`

## Dependencies
- express: Web framework
- cors: CORS middleware
- multer: File upload middleware
- dotenv: Environment variable management

## Running the Project
The project runs automatically via the configured workflow on port 5000.
