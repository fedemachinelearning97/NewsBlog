# News CMS

## Overview

This is a simple News Content Management System (CMS) built with Flask. It allows editors to create, manage, and publish news articles through a web interface. The application features a clean, Bootstrap-based UI with dark theme and provides basic authentication for content management.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: HTML templates with Jinja2 templating engine
- **UI Framework**: Bootstrap 5 with dark theme and Font Awesome icons
- **Design Pattern**: Server-side rendered templates extending a base layout
- **Responsive Design**: Mobile-first approach using Bootstrap's grid system

### Backend Architecture
- **Framework**: Flask (Python web framework)
- **Architecture Pattern**: Monolithic application with MVC-like structure
- **Database ORM**: SQLAlchemy with Flask-SQLAlchemy extension
- **Session Management**: Flask's built-in session handling with server-side storage

### Authentication System
- **Method**: Simple username/password authentication
- **Password Security**: Werkzeug's password hashing (PBKDF2)
- **Session Storage**: Flask sessions with configurable secret key
- **Default Credentials**: admin/1234 for initial setup

## Key Components

### Models (models.py)
- **User Model**: Stores editor/admin credentials and metadata
- **Post Model**: Stores news articles with title, content, timestamps, and author relationships
- **Relationships**: One-to-many relationship between Users and Posts

### Application Structure (app.py)
- **Flask Application**: Main application factory with configuration
- **Database Configuration**: SQLite database with connection pooling
- **Middleware**: ProxyFix for handling reverse proxy headers
- **Initialization**: Automatic table creation and default admin user setup

### Templates
- **base.html**: Master template with navigation and common layout
- **index.html**: Public homepage displaying published news articles
- **login.html**: Authentication form for editors
- **dashboard.html**: Admin interface showing post statistics and management
- **new_post.html**: Form for creating new news articles

## Data Flow

### Authentication Flow
1. User accesses login page
2. Credentials validated against User model
3. Successful login creates session with user_id and username
4. Session enables access to protected routes (dashboard, new_post)

### Content Management Flow
1. Authenticated user creates new post via form
2. Post data saved to database with author relationship
3. Published posts appear on public homepage
4. Dashboard provides overview of all posts and statistics

### Public Access Flow
1. Visitors access homepage without authentication
2. All published posts displayed in chronological order
3. Clean, readable format with author and timestamp information

## External Dependencies

### Python Packages
- **Flask**: Web framework and core functionality
- **Flask-SQLAlchemy**: Database ORM integration
- **Werkzeug**: Security utilities and WSGI helpers

### Frontend Dependencies (CDN)
- **Bootstrap 5**: UI framework with dark theme variant
- **Font Awesome 6**: Icon library for enhanced UI
- **Bootstrap Agent Dark Theme**: Replit-specific styling

### Database
- **SQLite**: File-based database for simplicity and portability
- **Configuration**: Connection pooling and ping checks for reliability

## Deployment Strategy

### Development Setup
- **Entry Point**: main.py runs Flask development server
- **Host Configuration**: Binds to 0.0.0.0:5000 for external access
- **Debug Mode**: Enabled for development with detailed error reporting

### Production Considerations
- **Session Secret**: Environment variable (SESSION_SECRET) for security
- **Database**: SQLite suitable for small-scale deployments
- **WSGI**: ProxyFix middleware configured for reverse proxy deployment
- **Logging**: Debug logging configured for troubleshooting

### Database Migration
- **Automatic Setup**: Tables created automatically on first run
- **Default Data**: Admin user created if not exists
- **Schema**: Simple two-table design (Users, Posts) with foreign key relationship

The application follows Flask best practices with a clear separation between models, views (templates), and application logic. The architecture is designed for simplicity and ease of deployment while providing essential CMS functionality.