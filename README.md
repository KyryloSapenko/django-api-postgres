# Django REST API

Django REST Framework API for managing items with PostgreSQL database.

## Tech Stack

- **Django 5.2.8** - Web framework
- **Django REST Framework** - API toolkit
- **PostgreSQL** - Database
- **psycopg2** - PostgreSQL adapter
- **python-dotenv** - Environment variable management

## Project Structure

```
myapi/                  # Main project configuration
├── settings.py         # Django settings with PostgreSQL config
├── urls.py            # Root URL routing
├── wsgi.py            # WSGI application
└── asgi.py            # ASGI application

core/                   # Main application
├── models.py          # Item model definition
├── views.py           # API views (ItemListCreateView)
├── serializers.py     # DRF serializers
├── admin.py           # Django admin configuration
└── migrations/        # Database migrations
```

## Models

### Item
- `id` (AutoField) - Primary key
- `name` (CharField) - Item name, max 100 characters
- `created_at` (DateTimeField) - Auto-generated timestamp

## API Endpoints

### Items
- **GET** `/items/` - List all items
- **POST** `/items/` - Create new item

**Response Schema:**
```json
{
  "id": 1,
  "name": "Item name",
  "created_at": "2025-11-28T10:30:00Z"
}
```

### Admin
- **GET** `/admin/` - Django admin interface

## Setup

### Environment Variables
Create `.env` file:
```env
POSTGRES_DB=demo
POSTGRES_USER=user
POSTGRES_PASSWORD=secret
DB_HOST=localhost
DB_PORT=5432
```

### Installation
```bash
pip install django djangorestframework psycopg2-binary python-dotenv
```

### Database Migration
```bash
python manage.py migrate
```

### Create Admin User
```bash
python manage.py createsuperuser
```
Enter username, email (optional), and password when prompted.

### Run Server
```bash
python manage.py runserver
```

Server runs at `http://127.0.0.1:8000/`

## Database Configuration

PostgreSQL connection configured in `settings.py`:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('POSTGRES_DB'),
        'USER': os.environ.get('POSTGRES_USER'),
        'PASSWORD': os.environ.get('POSTGRES_PASSWORD'),
        'HOST': os.environ.get('DB_HOST'),
        'PORT': os.environ.get('DB_PORT'),
    }
}
```

## API Usage Examples

### List Items
```bash
curl http://localhost:8000/items/
```

### Create Item
```bash
curl -X POST http://localhost:8000/items/ \
  -H "Content-Type: application/json" \
  -d '{"name": "New Item"}'
```
