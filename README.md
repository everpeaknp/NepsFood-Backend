# Hamro Pasal - Backend API Documentation

A comprehensive Django REST Framework backend for a modern eCommerce platform with advanced features including CMS, page builder, analytics dashboard, and complete product management.

## Table of Contents

1. [Features](#features)
2. [Technology Stack](#technology-stack)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [API Documentation](#api-documentation)
6. [Complete API Endpoints](#complete-api-endpoints)
7. [Admin Dashboard](#admin-dashboard)
8. [Page Builder System](#page-builder-system)
9. [Project Structure](#project-structure)
10. [Database Models](#database-models)
11. [Authentication](#authentication)
12. [Testing](#testing)
13. [Deployment](#deployment)
14. [Troubleshooting](#troubleshooting)

---

## Features

### Core eCommerce Features
- **Product Management** - Complete product catalog with categories, tags, variants
- **Order Processing** - Full order lifecycle with status tracking and history
- **Cart System** - Session-based and user-based cart management
- **User Authentication** - JWT-based auth with custom user model
- **Wishlist** - User wishlist functionality with product tracking
- **Reviews & Ratings** - Product reviews with verified purchase badges
- **Search & Filters** - Advanced product search with multiple filters
- **Inventory Management** - Stock tracking with low stock alerts

### CMS & Page Builder
- **Dynamic Page Builder** - Create custom pages with 21+ widget types
- **Widget System** - Reusable content blocks (Hero, Text, Products, FAQ, etc.)
- **Navigation Management** - Dynamic header and footer menus with mega menu support
- **Site Settings** - Centralized configuration for site-wide settings
- **Blog System** - Complete blog with categories, tags, and comments
- **Banner Management** - Hero banners, promo banners, marketplace banners

### Analytics & Reporting
- **Professional Analytics Dashboard** - Real-time eCommerce analytics
- **KPI Cards** - Revenue, orders, customers, products, conversion rates
- **Interactive Charts** - Revenue trends, order statistics, customer growth
- **Top Products Tracking** - Best sellers and revenue generators
- **Low Stock Alerts** - Automatic inventory monitoring
- **Order Status Distribution** - Visual order pipeline tracking

### Admin Features
- **Jazzmin Admin Theme** - Modern, professional interface with Font Awesome icons
- **Bulk Actions** - Mass operations for products, orders, reviews
- **Advanced Filters** - Complex filtering and search capabilities
- **Inline Editing** - Edit related objects without leaving the page
- **Read-Only Protection** - Customer data protection with controlled access
- **Custom Admin Views** - Analytics dashboard integrated into admin

---

## Technology Stack

### Core Framework
- **Django 4.2.7** - High-level Python web framework
- **Django REST Framework 3.14.0** - Powerful toolkit for building Web APIs
- **Python 3.10+** - Programming language

### Database
- **PostgreSQL** - Primary database (production)
- **SQLite** - Development database (optional)

### Authentication & Security
- **djangorestframework-simplejwt** - JWT authentication
- **django-cors-headers** - CORS handling for frontend integration

### Admin & UI
- **django-jazzmin 2.6.0** - Modern admin interface
- **django-ckeditor 6.7.0** - Rich text editor for content
- **Font Awesome** - Icon library for admin interface

### API Documentation
- **drf-yasg 1.21.7** - Swagger/OpenAPI documentation generator

### Media & Files
- **Pillow 10.1.0** - Image processing library

### Additional Tools
- **django-filter** - Advanced filtering for querysets
- **python-decouple** - Environment variable management

---

## Installation

### Prerequisites

- Python 3.10 or higher
- PostgreSQL 12+ (or SQLite for development)
- pip (Python package manager)
- Virtual environment tool (venv or virtualenv)

### Step 1: Clone Repository

```bash
git clone <repository-url>
cd backend
```

### Step 2: Create Virtual Environment

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Environment Configuration

Create a `.env` file in the backend directory:

```env
# Django Settings
SECRET_KEY=your-secret-key-here-change-in-production
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# Database Configuration (PostgreSQL)
DB_NAME=hamropasal
DB_USER=postgres
DB_PASSWORD=your-password
DB_HOST=localhost
DB_PORT=5432

# For SQLite (Development Only)
# DATABASE_URL=sqlite:///db.sqlite3

# CORS Settings
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000

# Email Configuration (Optional)
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
DEFAULT_FROM_EMAIL=Hamro Pasal <noreply@hamropasal.com>
ADMIN_EMAIL=admin@hamropasal.com
```

### Step 5: Database Setup

```bash
# Run migrations
python manage.py migrate

# Create superuser for admin access
python manage.py createsuperuser

# Collect static files
python manage.py collectstatic --noinput

# (Optional) Seed sample data
python manage.py seed_homepage_content
```

### Step 6: Run Development Server

```bash
python manage.py runserver
```

The server will start at `http://localhost:8000`

### Step 7: Verify Installation

- Admin Panel: `http://localhost:8000/admin/`
- API Documentation: `http://localhost:8000/swagger/`
- Analytics Dashboard: `http://localhost:8000/admin/analyticsDashboard/`

---

## Configuration

### Database Configuration

#### PostgreSQL (Recommended for Production)

1. Install PostgreSQL
2. Create database:
```sql
CREATE DATABASE hamropasal;
CREATE USER hamropasal_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE hamropasal TO hamropasal_user;
```

3. Update `.env`:
```env
DB_NAME=hamropasal
DB_USER=hamropasal_user
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432
```

#### SQLite (Development Only)

SQLite is configured by default for quick development setup. No additional configuration needed.

### Email Configuration

#### Console Backend (Development)
```env
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
```
Emails will be printed to console.

#### SMTP (Production)
```env
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
```

For Gmail, use App Password (not regular password):
1. Enable 2-Factor Authentication
2. Generate App Password: Google Account → Security → App Passwords

### CORS Configuration

Update `CORS_ALLOWED_ORIGINS` in `.env` to match your frontend URL:

```env
CORS_ALLOWED_ORIGINS=http://localhost:3000,https://yourdomain.com
```

### Media Files

Media files (uploads) are stored in `backend/media/`:
- Product images
- Banner images
- Blog images
- User uploads

Configure in `settings.py`:
```python
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'
```

---

## API Documentation

### Interactive Documentation

The API provides two interactive documentation interfaces:

#### Swagger UI
- **URL**: `http://localhost:8000/swagger/`
- **Features**: Interactive API testing, request/response examples
- **Best For**: Testing endpoints, exploring API structure

#### ReDoc
- **URL**: `http://localhost:8000/redoc/`
- **Features**: Clean documentation, better for reading
- **Best For**: API reference, documentation sharing

### API Schema

Download OpenAPI schema:
- JSON: `http://localhost:8000/swagger.json`
- YAML: `http://localhost:8000/swagger.yaml`

---

## Complete API Endpoints

### Authentication Endpoints

**Base URL**: `/api/auth/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/register/` | Register new user | No |
| POST | `/login/` | Login user (get JWT tokens) | No |
| POST | `/logout/` | Logout user (blacklist token) | Yes |
| POST | `/refresh/` | Refresh access token | No |
| GET | `/me/` | Get current user profile | Yes |
| PUT/PATCH | `/me/` | Update user profile | Yes |
| POST | `/change-password/` | Change user password | Yes |
| GET | `/billing-address/` | Get billing address | Yes |
| PUT/PATCH | `/billing-address/` | Update billing address | Yes |

#### Example: Register User

```bash
POST /api/auth/register/
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePass123",
  "password2": "SecurePass123",
  "first_name": "John",
  "last_name": "Doe"
}
```

#### Example: Login

```bash
POST /api/auth/login/
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePass123"
}

Response:
{
  "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "first_name": "John",
    "last_name": "Doe"
  }
}
```

---

### Product Endpoints

**Base URL**: `/api/products/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | List all products (paginated) | No |
| GET | `/featured/` | List featured products | No |
| GET | `/<slug>/` | Get product by slug | No |
| GET | `/by-id/<id>/` | Get product by ID | No |
| GET | `/<slug>/reviews/` | List product reviews | No |
| POST | `/<slug>/reviews/` | Create product review | Yes |
| GET | `/<slug>/reviews/<id>/` | Get specific review | No |
| PUT/PATCH | `/<slug>/reviews/<id>/` | Update review | Yes (Owner) |
| DELETE | `/<slug>/reviews/<id>/` | Delete review | Yes (Owner) |

#### Query Parameters for Product List

```
?search=cheese          # Search in name, description
?category=dairy         # Filter by category slug
?min_price=10          # Minimum price
?max_price=100         # Maximum price
?is_featured=true      # Featured products only
?in_stock=true         # In stock products only
?ordering=-created_at  # Sort by field (- for descending)
?page=2                # Pagination
```

#### Example: Get Products

```bash
GET /api/products/?category=dairy&in_stock=true&ordering=-created_at

Response:
{
  "count": 25,
  "next": "http://localhost:8000/api/products/?page=2",
  "previous": null,
  "results": [
    {
      "id": 1,
      "name": "Cheddar Cheese Block",
      "slug": "cheddar-cheese-block",
      "description": "Premium aged cheddar cheese",
      "price": "12.99",
      "discount_price": "9.99",
      "category": {
        "id": 1,
        "name": "Dairy",
        "slug": "dairy"
      },
      "images": [...],
      "average_rating": 4.5,
      "review_count": 12,
      "stock": 50,
      "is_featured": true
    }
  ]
}
```

---

### Category Endpoints

**Base URL**: `/api/categories/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | List all categories | No |
| GET | `/<slug>/` | Get category details with products | No |

#### Example: Get Category with Products

```bash
GET /api/categories/dairy/

Response:
{
  "id": 1,
  "name": "Dairy",
  "slug": "dairy",
  "description": "Fresh dairy products",
  "image": "http://localhost:8000/media/categories/dairy.jpg",
  "products": [...]
}
```

---

### Cart Endpoints

**Base URL**: `/api/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/cart/` | Get cart items | No* |
| POST | `/cart/add/` | Add item to cart | No* |
| PUT | `/cart/update/` | Update cart item quantity | No* |
| DELETE | `/cart/remove/` | Remove item from cart | No* |
| DELETE | `/cart/clear/` | Clear entire cart | No* |

*Cart uses session for anonymous users, user account for authenticated users

#### Example: Add to Cart

```bash
POST /api/cart/add/
Content-Type: application/json

{
  "product_id": 1,
  "quantity": 2
}

Response:
{
  "message": "Product added to cart",
  "cart": {
    "items": [
      {
        "id": 1,
        "product": {...},
        "quantity": 2,
        "subtotal": "19.98"
      }
    ],
    "total": "19.98",
    "item_count": 1
  }
}
```

#### Example: Update Cart Item

```bash
PUT /api/cart/update/
Content-Type: application/json

{
  "product_id": 1,
  "quantity": 5
}
```

---

### Order Endpoints

**Base URL**: `/api/orders/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | List user orders | Yes |
| POST | `/` | Create new order | Yes |
| GET | `/<id>/` | Get order details | Yes (Owner) |
| PUT/PATCH | `/<id>/` | Update order | Yes (Admin) |
| DELETE | `/<id>/` | Cancel order | Yes (Owner) |

#### Example: Create Order

```bash
POST /api/orders/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "shipping_address": {
    "full_name": "John Doe",
    "address_line1": "123 Main St",
    "city": "New York",
    "state": "NY",
    "postal_code": "10001",
    "country": "USA",
    "phone": "+1234567890"
  },
  "payment_method": "card",
  "notes": "Please deliver after 5 PM"
}

Response:
{
  "id": 1,
  "order_number": "ORD-2026-0001",
  "status": "pending",
  "items": [...],
  "subtotal": "99.99",
  "shipping_cost": "5.00",
  "tax": "8.50",
  "total": "113.49",
  "created_at": "2026-03-28T10:00:00Z"
}
```

---

### Wishlist Endpoints

**Base URL**: `/api/auth/wishlist/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | List wishlist items | Yes |
| POST | `/` | Add product to wishlist | Yes |
| DELETE | `/<id>/` | Remove from wishlist | Yes |

#### Example: Add to Wishlist

```bash
POST /api/auth/wishlist/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "product": 1
}
```

---

### CMS Endpoints

**Base URL**: `/api/cms/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/site-settings/` | Get site settings | No |
| GET | `/navigation/` | Get navigation menu | No |
| GET | `/megamenu-settings/` | Get mega menu settings | No |
| GET | `/megamenu-categories/` | Get mega menu categories | No |
| GET | `/footer/` | Get footer columns and links | No |
| GET | `/stores/` | List store locations | No |
| GET | `/testimonials/` | List testimonials | No |
| GET | `/faqs/` | List FAQs | No |
| GET | `/features/` | List features | No |
| GET | `/vendors/` | List vendors | No |
| GET | `/pages/` | List pages | No |
| GET | `/pages/<slug>/` | Get page with widgets | No |
| GET | `/widgets/` | List widgets | No |
| POST | `/contact/` | Submit contact form | No |

#### Example: Get Page with Widgets

```bash
GET /api/cms/pages/about-us/

Response:
{
  "id": 1,
  "title": "About Us",
  "slug": "about-us",
  "meta_description": "Learn about our company",
  "widgets": [
    {
      "id": 1,
      "name": "Hero Banner",
      "widget_type": "dynamic_hero",
      "order": 1,
      "content": {
        "title": "Welcome",
        "description": "Our story",
        "background_image": "...",
        "button_text": "Learn More"
      }
    },
    {
      "id": 2,
      "name": "Product Section",
      "widget_type": "product_section",
      "order": 2,
      "content": {
        "section_title": "Featured Products",
        "products": [...]
      }
    }
  ]
}
```

---

### Blog Endpoints

**Base URL**: `/api/blog/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/posts/` | List blog posts | No |
| GET | `/posts/<slug>/` | Get blog post details | No |
| GET | `/categories/` | List blog categories | No |
| GET | `/tags/` | List blog tags | No |
| GET | `/comments/` | List comments | No |
| POST | `/comments/` | Create comment | Yes |

#### Example: Get Blog Posts

```bash
GET /api/blog/posts/?category=news&ordering=-published_at

Response:
{
  "count": 10,
  "results": [
    {
      "id": 1,
      "title": "New Product Launch",
      "slug": "new-product-launch",
      "excerpt": "Exciting new products...",
      "content": "Full content here...",
      "featured_image": "...",
      "author": {...},
      "category": {...},
      "tags": [...],
      "published_at": "2026-03-28T10:00:00Z",
      "views": 150
    }
  ]
}
```

---

### Banner Endpoints

**Base URL**: `/api/banners/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/hero/` | List hero banners | No |
| GET | `/marketplace/` | List marketplace banners | No |
| GET | `/promo/` | List promo banners | No |
| GET | `/scrolling/` | List scrolling banners | No |

---

### Core Settings Endpoints

**Base URL**: `/api/`

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/settings/shipping/` | Get shipping settings | No |
| POST | `/newsletter/` | Subscribe to newsletter | No |

---

## Admin Dashboard

### Access Admin Panel

**URL**: `http://localhost:8000/admin/`

Login with superuser credentials created during setup.

### Admin Features

#### 1. Analytics Dashboard

**URL**: `http://localhost:8000/admin/analyticsDashboard/`

Professional analytics dashboard with:

**KPI Cards (10 metrics)**:
- Total Revenue (all-time and today)
- Total Orders (all-time and today)
- Total Customers
- Total Products
- Average Order Value
- Conversion Rate
- Low Stock Alerts
- Pending Orders
- Products Out of Stock
- Active Users (last 30 days)

**Interactive Charts (6 visualizations)**:
- Revenue Trend (Last 30 Days) - Line chart
- Orders by Status - Doughnut chart
- Top 10 Products by Revenue - Bar chart
- Top 10 Products by Orders - Bar chart
- Customer Growth (Last 12 Months) - Line chart
- Revenue by Category - Pie chart

**Low Stock Alert Table**:
- Products with stock below threshold
- Current stock levels
- Quick links to product admin

#### 2. Product Management

Navigate to **Products** → **Products**

Features:
- List view with filters (category, featured, in stock)
- Search by name, SKU, description
- Bulk actions (mark as featured, activate/deactivate)
- Inline image management
- Stock history tracking
- Review management

#### 3. Order Management

Navigate to **Orders** → **Orders**

Features:
- Order status tracking (Pending, Processing, Shipped, Delivered, Cancelled)
- Order details with items
- Customer information
- Shipping address
- Payment status
- Order timeline
- Bulk status updates

#### 4. Page Builder

Navigate to **CMS & Page Builder**

**Two-Step Widget Creation Process**:

**Step 1: Create Widget (Name + Type)**
1. Go to **Widgets** → **Add Widget**
2. Enter widget name (e.g., "Homepage Hero")
3. Select widget type (e.g., "Dynamic Hero Banner")
4. Mark as active
5. Click **Save**

**Step 2: Configure Widget Content**
1. Navigate to specific widget content section:
   - Dynamic Hero → **Widget Dynamic Heros**
   - Text Section → **Widget Text Sections**
   - Product Section → **Widget Product Sections**
   - HTML Content → **Widget HTML Contents**
2. Click **Add** button
3. Select the widget you created in Step 1
4. Fill in all content fields
5. Upload images (if applicable)
6. Select products (if product widget)
7. Click **Save**

**Step 3: Create Page**
1. Go to **Pages** → **Add Page**
2. Enter title and slug
3. Add meta description
4. Click **Save and continue editing**

**Step 4: Add Widgets to Page**
1. Scroll to **Page Widgets** section
2. Click **Add another Page widget**
3. Select widget from dropdown
4. Set display order (10, 20, 30...)
5. Mark as active
6. Click **Save**

**Step 5: Link to Navigation**
1. Go to **Navigation Menus** → **Add Navigation Menu**
2. Enter menu title
3. Set custom path (e.g., `/page/about-us/`)
4. Set order
5. Click **Save**

For complete Page Builder guide, see [PAGE_BUILDER_GUIDE.md](../PAGE_BUILDER_GUIDE.md)

#### 5. User Management

Navigate to **Users** → **Users**

Features:
- User list with filters
- User profile management
- Order history per user
- Wishlist management
- Staff/superuser permissions
- Read-only customer data protection

#### 6. Blog Management

Navigate to **Blog**

Features:
- Blog post creation with rich text editor
- Category and tag management
- Comment moderation
- Featured post selection
- SEO meta fields

---

## Page Builder System

### Overview

The Page Builder allows creating custom pages without coding using 21 widget types.

### Widget Types

**Hero/Banner Widgets**:
1. Dynamic Hero Banner - Full control hero with discount badge
2. Hero Banner (Simple) - Basic hero section
3. Image Banner - Promotional banner

**Text Content Widgets**:
4. Text Section - General content blocks
5. Text with Label - Labeled content sections
6. Text with Statistics - Content with numerical highlights

**Image Widgets**:
7. Single Image - Standalone image display
8. Two Column Images - Side-by-side images
9. Image Gallery - Multiple images in grid

**Feature Widgets**:
10. Features Grid - Service features display
11. Testimonials Slider - Customer reviews
12. Vendors Showcase - Partner/brand display

**Interactive Widgets**:
13. FAQ Accordion - Collapsible Q&A
14. Contact Form - Contact submission form
15. Store Locations - Physical store info

**Product Widgets**:
16. Product Section (Manual) - Handpicked products
17. Featured Products (Auto) - Auto-featured products
18. Product Categories - Category navigation
19. Product Slider - Rotating carousel

**Custom Widgets**:
20. Custom HTML Content - Raw HTML/embeds
21. Spacer/Divider - Vertical spacing

### Widget Configuration Locations

| Widget Type | Configure Content In |
|------------|---------------------|
| Dynamic Hero Banner | Widget Dynamic Heros |
| Hero Banner (Simple) | Widget Hero Banners |
| Text Section | Widget Text Sections |
| Product Section | Widget Product Sections |
| Custom HTML | Widget HTML Contents |
| FAQ/Statistics/Images | Inline (edit widget) |

### Quick Example

```python
# Step 1: Create Widget
Widget.objects.create(
    name="Homepage Hero",
    widget_type="dynamic_hero",
    is_active=True
)

# Step 2: Configure Content
WidgetDynamicHero.objects.create(
    widget=widget,
    title="Welcome to Our Store",
    description="Shop amazing products",
    background_image="hero.jpg",
    button_text="Shop Now",
    button_link="/shop"
)

# Step 3: Create Page
page = Page.objects.create(
    title="Home",
    slug="home",
    is_active=True
)

# Step 4: Add Widget to Page
PageWidget.objects.create(
    page=page,
    widget=widget,
    order=10,
    is_active=True
)
```

---

## Project Structure

```
backend/
├── apps/                          # Django applications
│   ├── banners/                   # Banner management
│   │   ├── models.py             # HeroBanner, PromoBanner, etc.
│   │   ├── serializers.py        # API serializers
│   │   ├── views.py              # API views
│   │   ├── admin.py              # Admin configuration
│   │   └── urls.py               # URL routing
│   │
│   ├── blog/                      # Blog system
│   │   ├── models.py             # BlogPost, BlogCategory, BlogTag
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── admin.py
│   │   └── urls.py
│   │
│   ├── categories/                # Product categories
│   │   ├── models.py             # Category model
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── admin.py
│   │   └── urls.py
│   │
│   ├── cms/                       # CMS & Page Builder
│   │   ├── models.py             # Page, Widget, Navigation, Footer
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── admin.py              # Page Builder admin
│   │   └── urls.py
│   │
│   ├── core/                      # Core functionality
│   │   ├── models.py             # SiteSettings, Newsletter
│   │   ├── services.py           # Analytics services
│   │   ├── views.py              # Analytics dashboard
│   │   ├── admin.py
│   │   └── urls.py
│   │
│   ├── orders/                    # Order management
│   │   ├── models.py             # Order, OrderItem, Cart
│   │   ├── serializers.py
│   │   ├── views.py              # Cart & Order APIs
│   │   ├── admin.py
│   │   └── urls.py
│   │
│   ├── products/                  # Product catalog
│   │   ├── models.py             # Product, ProductImage, Review
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── admin.py
│   │   └── urls.py
│   │
│   └── users/                     # User management
│       ├── models.py             # User, Wishlist
│       ├── serializers.py
│       ├── views.py              # Auth APIs
│       ├── admin.py
│       └── urls.py
│
├── ecommerce/                     # Project configuration
│   ├── settings.py               # Django settings
│   ├── urls.py                   # Main URL configuration
│   ├── wsgi.py                   # WSGI configuration
│   └── asgi.py                   # ASGI configuration
│
├── media/                         # User uploads
│   ├── products/                 # Product images
│   ├── banners/                  # Banner images
│   ├── blog/                     # Blog images
│   └── uploads/                  # CKEditor uploads
│
├── staticfiles/                   # Collected static files
│
├── templates/                     # Custom templates
│   └── admin/                    # Admin templates
│       ├── analytics_dashboard.html
│       └── base_site.html
│
├── manage.py                      # Django management script
├── requirements.txt               # Python dependencies
├── .env                          # Environment variables
├── .env.example                  # Environment template
└── README.md                     # This file
```

---

## Database Models

### User Models

**User** (Custom User Model)
- email (unique, used for login)
- first_name, last_name
- phone_number
- is_active, is_staff, is_superuser
- date_joined, last_login

**Wishlist**
- user (ForeignKey to User)
- product (ForeignKey to Product)
- added_at

### Product Models

**Product**
- name, slug (unique)
- description, short_description
- price, discount_price
- category (ForeignKey to Category)
- tags (ManyToMany to ProductTag)
- sku, barcode
- stock, low_stock_threshold
- is_featured, is_active
- weight, dimensions
- average_rating, review_count
- created_at, updated_at

**ProductImage**
- product (ForeignKey to Product)
- image
- alt_text
- is_primary
- order

**ProductReview**
- product (ForeignKey to Product)
- user (ForeignKey to User)
- rating (1-5)
- title, comment
- is_verified_purchase
- is_approved
- created_at, updated_at

**ProductTag**
- name, slug

**StockHistory**
- product (ForeignKey to Product)
- quantity_changed
- stock_after_change
- reason
- created_at

### Category Models

**Category**
- name, slug (unique)
- description
- image
- parent (self-referential ForeignKey)
- is_active
- order

### Order Models

**Order**
- order_number (unique)
- user (ForeignKey to User, nullable)
- status (pending, processing, shipped, delivered, cancelled)
- subtotal, shipping_cost, tax, total
- shipping_address (JSON)
- billing_address (JSON)
- payment_method
- payment_status
- notes
- created_at, updated_at

**OrderItem**
- order (ForeignKey to Order)
- product (ForeignKey to Product)
- quantity
- price (at time of order)
- subtotal

**Cart**
- user (ForeignKey to User, nullable)
- session_key (for anonymous users)
- created_at, updated_at

**CartItem**
- cart (ForeignKey to Cart)
- product (ForeignKey to Product)
- quantity
- added_at

### CMS Models

**Page**
- title, slug (unique)
- meta_description
- is_active
- created_at, updated_at

**Widget**
- name
- widget_type (21 choices)
- is_active
- created_at, updated_at

**PageWidget** (Junction Table)
- page (ForeignKey to Page)
- widget (ForeignKey to Widget)
- order
- config (JSON)
- is_active

**Widget Content Models** (21 types):
- WidgetDynamicHero
- WidgetHeroBanner
- WidgetTextSection
- WidgetProductSection
- WidgetHTMLContent
- WidgetFAQItem
- WidgetStatistic
- WidgetImage
- ... (and more)

**NavigationMenu**
- title
- url, custom_path
- parent (self-referential)
- order
- is_active
- open_in_new_tab

**FooterColumn**
- title
- order
- is_active

**FooterLink**
- column (ForeignKey to FooterColumn)
- title
- url, custom_path
- order
- is_active

**SiteSettings** (Singleton)
- site_name, site_description
- logo, favicon
- contact_email, contact_phone
- social_media_links (JSON)
- maintenance_mode

### Blog Models

**BlogPost**
- title, slug (unique)
- content, excerpt
- featured_image
- author (ForeignKey to User)
- category (ForeignKey to BlogCategory)
- tags (ManyToMany to BlogTag)
- is_published, published_at
- views
- created_at, updated_at

**BlogCategory**
- name, slug (unique)
- description

**BlogTag**
- name, slug (unique)

**BlogComment**
- post (ForeignKey to BlogPost)
- user (ForeignKey to User)
- content
- is_approved
- created_at

### Banner Models

**HeroBanner**
- title, subtitle
- image
- button_text, button_link
- order, is_active

**MarketplaceBanner**
- title, description
- image
- link
- order, is_active

**PromoBanner**
- title
- image
- link
- start_date, end_date
- is_active

**ScrollingBanner**
- text
- link
- order, is_active

---

## Authentication

### JWT Authentication

The API uses JWT (JSON Web Tokens) for authentication.

#### Getting Tokens

```bash
POST /api/auth/login/
{
  "email": "user@example.com",
  "password": "password123"
}

Response:
{
  "access": "eyJ0eXAiOiJKV1Qi...",  # Valid for 60 minutes
  "refresh": "eyJ0eXAiOiJKV1Qi...", # Valid for 7 days
  "user": {...}
}
```

#### Using Access Token

Include in Authorization header:

```bash
GET /api/auth/me/
Authorization: Bearer eyJ0eXAiOiJKV1Qi...
```

#### Refreshing Token

When access token expires:

```bash
POST /api/auth/refresh/
{
  "refresh": "eyJ0eXAiOiJKV1Qi..."
}

Response:
{
  "access": "new_access_token..."
}
```

#### Token Blacklisting

On logout, refresh token is blacklisted:

```bash
POST /api/auth/logout/
Authorization: Bearer <access_token>
{
  "refresh": "refresh_token_to_blacklist"
}
```

### Session Authentication

Session authentication is also supported for browsable API:
- Login at `/admin/`
- Access API endpoints in browser

### Permissions

**Public Endpoints** (No auth required):
- Product list/detail
- Category list/detail
- CMS content (pages, widgets, navigation)
- Blog posts
- Banners

**Authenticated Endpoints**:
- User profile
- Wishlist
- Create orders
- Create reviews
- Cart (optional, works with sessions too)

**Owner-Only Endpoints**:
- Update/delete own reviews
- View own orders
- Update own profile

**Admin-Only Endpoints**:
- Analytics dashboard
- Update order status
- Approve reviews
- Manage all content

---

## Testing

### Running Tests

```bash
# Run all tests
python manage.py test

# Run specific app tests
python manage.py test apps.products

# Run with coverage
pip install coverage
coverage run --source='.' manage.py test
coverage report
coverage html  # Generate HTML report
```

### Test Database

Tests use a separate test database that is created and destroyed automatically.

### Example Test

```python
from django.test import TestCase
from apps.products.models import Product, Category

class ProductTestCase(TestCase):
    def setUp(self):
        self.category = Category.objects.create(
            name="Test Category",
            slug="test-category"
        )
        self.product = Product.objects.create(
            name="Test Product",
            slug="test-product",
            price=10.99,
            category=self.category,
            stock=100
        )
    
    def test_product_creation(self):
        self.assertEqual(self.product.name, "Test Product")
        self.assertEqual(self.product.stock, 100)
    
    def test_product_in_stock(self):
        self.assertTrue(self.product.stock > 0)
```

### API Testing

Use Django REST Framework's APITestCase:

```python
from rest_framework.test import APITestCase
from rest_framework import status

class ProductAPITestCase(APITestCase):
    def test_get_products(self):
        response = self.client.get('/api/products/')
        self.assertEqual(response.status_code, status.HTTP_200_OK)
    
    def test_create_review_requires_auth(self):
        response = self.client.post('/api/products/test-product/reviews/', {
            'rating': 5,
            'title': 'Great!',
            'comment': 'Excellent product'
        })
        self.assertEqual(response.status_code, status.HTTP_401_UNAUTHORIZED)
```

---

## Deployment

### Production Checklist

#### 1. Environment Variables

Update `.env` for production:

```env
DEBUG=False
SECRET_KEY=<generate-strong-secret-key>
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
CORS_ALLOWED_ORIGINS=https://yourdomain.com

# Database
DB_NAME=hamropasal_prod
DB_USER=hamropasal_user
DB_PASSWORD=<strong-password>
DB_HOST=your-db-host
DB_PORT=5432

# Email
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=<app-password>
```

#### 2. Security Settings

Add to `settings.py`:

```python
# Security
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = 'DENY'

# HSTS
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
```

#### 3. Static Files

```bash
# Collect static files
python manage.py collectstatic --noinput

# Configure web server to serve from staticfiles/
```

#### 4. Database

```bash
# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser
```

#### 5. Web Server Configuration

**Gunicorn** (Recommended):

```bash
pip install gunicorn

# Run with Gunicorn
gunicorn ecommerce.wsgi:application --bind 0.0.0.0:8000 --workers 4
```

**Nginx Configuration**:

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    
    location /static/ {
        alias /path/to/backend/staticfiles/;
    }
    
    location /media/ {
        alias /path/to/backend/media/;
    }
    
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Deployment Platforms

#### Heroku

```bash
# Install Heroku CLI
heroku login
heroku create your-app-name

# Add PostgreSQL
heroku addons:create heroku-postgresql:hobby-dev

# Set environment variables
heroku config:set SECRET_KEY=your-secret-key
heroku config:set DEBUG=False

# Deploy
git push heroku main

# Run migrations
heroku run python manage.py migrate
heroku run python manage.py createsuperuser
```

#### AWS (EC2 + RDS)

1. Launch EC2 instance (Ubuntu)
2. Create RDS PostgreSQL database
3. Install dependencies:
```bash
sudo apt update
sudo apt install python3-pip python3-venv nginx
```
4. Clone repository and setup
5. Configure Gunicorn and Nginx
6. Setup SSL with Let's Encrypt

#### DigitalOcean

1. Create Droplet (Ubuntu)
2. Create Managed PostgreSQL database
3. Follow similar steps as AWS

#### Docker

```dockerfile
# Dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN python manage.py collectstatic --noinput

CMD ["gunicorn", "ecommerce.wsgi:application", "--bind", "0.0.0.0:8000"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  db:
    image: postgres:14
    environment:
      POSTGRES_DB: hamropasal
      POSTGRES_USER: hamropasal_user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  web:
    build: .
    command: gunicorn ecommerce.wsgi:application --bind 0.0.0.0:8000
    volumes:
      - .:/app
      - static_volume:/app/staticfiles
      - media_volume:/app/media
    ports:
      - "8000:8000"
    depends_on:
      - db
    env_file:
      - .env

volumes:
  postgres_data:
  static_volume:
  media_volume:
```

---

## Troubleshooting

### Common Issues

#### 1. Database Connection Error

**Error**: `django.db.utils.OperationalError: could not connect to server`

**Solution**:
- Check PostgreSQL is running: `sudo service postgresql status`
- Verify database credentials in `.env`
- Check database exists: `psql -U postgres -l`
- Create database if missing: `createdb hamropasal`

#### 2. Static Files Not Loading

**Error**: 404 on static files

**Solution**:
```bash
python manage.py collectstatic --noinput
```

Check `STATIC_ROOT` and `STATIC_URL` in settings.

#### 3. CORS Errors

**Error**: `Access-Control-Allow-Origin` error in browser

**Solution**:
- Add frontend URL to `CORS_ALLOWED_ORIGINS` in `.env`
- Restart Django server
- Clear browser cache

#### 4. JWT Token Expired

**Error**: `Token is invalid or expired`

**Solution**:
- Use refresh token to get new access token
- Implement automatic token refresh in frontend

#### 5. Media Files Not Displaying

**Error**: 404 on uploaded images

**Solution**:
- Check `MEDIA_ROOT` and `MEDIA_URL` in settings
- Ensure media files are served in development:
```python
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

#### 6. Migration Conflicts

**Error**: `Conflicting migrations detected`

**Solution**:
```bash
# Reset migrations (development only!)
python manage.py migrate --fake <app_name> zero
python manage.py migrate <app_name>

# Or delete migration files and recreate
rm apps/*/migrations/0*.py
python manage.py makemigrations
python manage.py migrate
```

#### 7. Admin CSS Not Loading

**Error**: Admin panel has no styling

**Solution**:
```bash
python manage.py collectstatic --noinput
```

Ensure `STATIC_ROOT` is configured correctly.

#### 8. Import Errors

**Error**: `ModuleNotFoundError: No module named 'apps'`

**Solution**:
Check `sys.path` configuration in `settings.py`:
```python
import sys
sys.path.insert(0, str(BASE_DIR / 'apps'))
```

### Debug Mode

Enable detailed error messages:

```python
# settings.py
DEBUG = True
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
        },
    },
    'root': {
        'handlers': ['console'],
        'level': 'DEBUG',
    },
}
```

### Performance Issues

#### Slow Queries

Use Django Debug Toolbar:

```bash
pip install django-debug-toolbar
```

```python
# settings.py
INSTALLED_APPS += ['debug_toolbar']
MIDDLEWARE += ['debug_toolbar.middleware.DebugToolbarMiddleware']
INTERNAL_IPS = ['127.0.0.1']
```

#### Database Optimization

```python
# Use select_related for ForeignKey
products = Product.objects.select_related('category').all()

# Use prefetch_related for ManyToMany
products = Product.objects.prefetch_related('tags', 'images').all()

# Add database indexes
class Product(models.Model):
    slug = models.SlugField(unique=True, db_index=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['created_at']),
            models.Index(fields=['price']),
        ]
```

---

## Dependencies

### Core Dependencies

```
Django==4.2.7                          # Web framework
djangorestframework==3.14.0            # REST API framework
django-cors-headers==4.3.1             # CORS handling
python-decouple==3.8                   # Environment variables
psycopg2-binary==2.9.9                 # PostgreSQL adapter
```

### Authentication

```
djangorestframework-simplejwt==5.3.0   # JWT authentication
djangorestframework-simplejwt[crypto]  # JWT with crypto
```

### Admin & UI

```
django-jazzmin==2.6.0                  # Modern admin theme
django-ckeditor==6.7.0                 # Rich text editor
```

### API Documentation

```
drf-yasg==1.21.7                       # Swagger/OpenAPI docs
```

### Media & Files

```
Pillow==10.1.0                         # Image processing
```

### Filtering & Search

```
django-filter==23.3                    # Advanced filtering
```

### Production Server

```
gunicorn==21.2.0                       # WSGI HTTP server
whitenoise==6.6.0                      # Static file serving
```

### Development Tools

```
django-debug-toolbar==4.2.0            # Debug toolbar
ipython==8.17.2                        # Enhanced Python shell
```

---

## Support & Resources

### Documentation

- **Django**: https://docs.djangoproject.com/
- **Django REST Framework**: https://www.django-rest-framework.org/
- **Jazzmin**: https://django-jazzmin.readthedocs.io/
- **Page Builder Guide**: [PAGE_BUILDER_GUIDE.md](../PAGE_BUILDER_GUIDE.md)

### API Documentation

- **Swagger UI**: `http://localhost:8000/swagger/`
- **ReDoc**: `http://localhost:8000/redoc/`
- **OpenAPI Schema**: `http://localhost:8000/swagger.json`

### Admin Access

- **Admin Panel**: `http://localhost:8000/admin/`
- **Analytics Dashboard**: `http://localhost:8000/admin/analyticsDashboard/`

### Common Commands

```bash
# Development
python manage.py runserver              # Start dev server
python manage.py shell                  # Django shell
python manage.py dbshell                # Database shell

# Database
python manage.py makemigrations         # Create migrations
python manage.py migrate                # Apply migrations
python manage.py showmigrations         # Show migration status

# Users
python manage.py createsuperuser        # Create admin user
python manage.py changepassword <user>  # Change password

# Static Files
python manage.py collectstatic          # Collect static files
python manage.py findstatic <file>      # Find static file location

# Data
python manage.py dumpdata > backup.json # Backup data
python manage.py loaddata backup.json   # Restore data

# Testing
python manage.py test                   # Run tests
python manage.py test --keepdb          # Run tests (keep DB)

# Custom Commands
python manage.py seed_homepage_content  # Seed sample data
```

---

## Recent Updates

### Version 1.0.0 (March 2026)

- ✅ Complete eCommerce API with 50+ endpoints
- ✅ Professional analytics dashboard with real-time data
- ✅ Page Builder system with 21 widget types
- ✅ JWT authentication with token blacklisting
- ✅ Product reviews with verified purchase badges
- ✅ Cart system (session + user-based)
- ✅ Order management with status tracking
- ✅ Blog system with categories and tags
- ✅ Mega menu with category support
- ✅ Font Awesome icons throughout admin
- ✅ Comprehensive API documentation (Swagger/ReDoc)
- ✅ Two-step widget creation workflow
- ✅ Mobile-responsive admin interface

---

## License

This project is proprietary software. All rights reserved.

---

## Contact

For support or questions:
- Email: admin@hamropasal.com
- Admin Panel: http://localhost:8000/admin/

---

**Version**: 1.0.0  
**Last Updated**: March 28, 2026  
**Django**: 4.2.7 | **Python**: 3.10+ | **DRF**: 3.14.0
# NepsFood-Backend
# NepsFood-Backend
