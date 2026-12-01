# Multimedia File Search Engine

A web-based application designed to simplify the storage, management, and searching of multimedia files and book-related documents.

This project provides a centralized platform where users can upload, organize, search, preview, and manage files through a user-friendly interface.

## Key Features

- **Dashboard** – View an overview of stored files, file types, and recent uploads.
- **Multimedia File Upload** – Upload and manage multimedia files.
- **File Search** – Search for uploaded files.
- **PDF Text Search** – Search for content within PDF documents.
- **File Preview** – Preview supported files.
- **File Download** – Download stored files.
- **File Management** – Rename and delete files.
- **Book Management** – Add and manage book information.
- **PDF Attachments** – Attach optional PDF documents to book records.
- **Keyword Management** – Support keyword-based file searching.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, JavaScript, CSS |
| Backend | Java 21, Spring Boot |
| Database | MySQL |
| PDF Processing | Apache PDFBox |
| Build Tool | Maven |

## System Architecture

The application follows a frontend-backend architecture.

1. **Frontend:** React.js provides the user interface.
2. **Backend:** Spring Boot handles application logic and API requests.
3. **Database:** MySQL stores application data and book information.
4. **File Processing:** Apache PDFBox supports PDF text extraction and searching.

## Project Structure

```text
Multimedia-File-Search-Engine/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── App.js
│       ├── api.js
│       └── styles.css
│
└── backend/
    ├── src/
    │   └── main/
    │       └── java/
    └── pom.xml
```

## Project Screenshots

Screenshots of the application will be added here.

## Repository Information

This repository is a public portfolio presentation of the project.

The actual application source code is maintained separately in a private repository.

## Author

**T123-dew**

GitHub: https://github.com/T123-dew

## Project Screenshots

### 1. Upload File
![Upload File](01-upload-file.jpeg)

### 2. Manage Books
![Manage Books](02-manage-books.jpeg)

### 3. Add New Book
![Add New Book](03-add-new-book.jpeg)

### 4. All Files
![All Files](04-all-files.jpeg)

### 5. Search Results
![Search Results](05-search-results.jpeg)

### 6. Dashboard
![Dashboard](06-dashboard.jpeg)
