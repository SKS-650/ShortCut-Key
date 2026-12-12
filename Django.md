# 🦄🌐 Django — Command & Shortcut Reference 🦄🌐

> 🏷️ **Covers:** 🚀 Project Setup · 🗄️ Models & Migrations · 🌐 Views & URLs · 🛡️ Admin · 🧪 Testing · ⚙️ Settings &nbsp;|&nbsp; 📅 **Updated:** 2026 &nbsp;|&nbsp; 🐍 Django 4.x / 5.x

---

## 📋🗂️ Table of Contents
- [🏗️ Project & App Setup](#️-project--app-setup)
- [▶️ Run & Manage Server](#️-run--manage-server)
- [🗄️ Models & Migrations](#️-models--migrations)
- [👤 Users & Auth](#-users--auth)
- [🛡️ Django Admin](#️-django-admin)
- [🐚 Django Shell](#-django-shell)
- [🧪 Testing](#-testing)
- [📦 Static & Media Files](#-static--media-files)
- [🌐 URL & View Patterns](#-url--view-patterns)
- [⚙️ Settings Cheatsheet](#️-settings-cheatsheet)
- [🗄️ ORM Cheatsheet](#️-orm-cheatsheet)
- [🎯 Full Project Workflow](#-full-project-workflow)

---

## 🏗️🆕 Project & App Setup

| 💬 Command | ⚡ Action |
|---|---|
| `pip install django` | 📥 Install **Django** |
| `pip install django==4.2` | 📥🔖 Install **specific version** |
| `django-admin startproject projectname` | 🏗️ Create a **new project** |
| `django-admin startproject projectname .` | 🏗️ Create project **in current folder** *(no extra subfolder)* |
| `python manage.py startapp appname` | 📦 Create a **new app** inside project |
| `pip show django` | 🔍 Check installed **Django version** |
| `python -m django --version` | 🔍 Check Django version *(alternate)* |

### 📁 Project Structure After `startproject`

```
╔══════════════════════════════════════════════════════╗
║          🏗️ DJANGO PROJECT STRUCTURE 🏗️              ║
╠══════════════════════════════════════════════════════╣
║  📁 projectname/                                     ║
║  ├── 📄 manage.py          🎛️ CLI entry point        ║
║  ├── 📁 projectname/                                 ║
║  │   ├── 📄 __init__.py    🐍 Python package marker  ║
║  │   ├── ⚙️ settings.py    ⚙️ All project settings   ║
║  │   ├── 🌐 urls.py        🔗 Root URL config        ║
║  │   ├── 🚀 asgi.py        ⚡ ASGI server entry      ║
║  │   └── 🌍 wsgi.py        🌍 WSGI server entry      ║
║  └── 📁 appname/           📦 Your app folder        ║
║      ├── 📄 models.py      🗄️ Database models        ║
║      ├── 📄 views.py       👁️ View logic             ║
║      ├── 📄 urls.py        🔗 App URL config         ║
║      ├── 📄 admin.py       🛡️ Admin registration     ║
║      ├── 📄 apps.py        ⚙️ App config             ║
║      ├── 📄 tests.py       🧪 Test cases             ║
║      └── 📁 migrations/    🗄️ DB migration files     ║
╚══════════════════════════════════════════════════════╝
```

---

## ▶️🚀 Run & Manage Server

| 💬 Command | ⚡ Action |
|---|---|
| `python manage.py runserver` | 🚀 Start dev server at `http://127.0.0.1:8000/` |
| `python manage.py runserver 8080` | 🚀🔢 Run on **custom port** |
| `python manage.py runserver 0.0.0.0:8000` | 🌐 Accessible on **local network** |
| `Ctrl + C` | 🛑 **Stop** the development server |
| `python manage.py check` | ✅ Check project for **errors** |
| `python manage.py help` | ❓ List all **available commands** |
| `python manage.py help <command>` | 📖 Help for a **specific command** |

---

## 🗄️🔄 Models & Migrations

| 💬 Command | ⚡ Action |
|---|---|
| `python manage.py makemigrations` | 📸 Create **migration files** from model changes |
| `python manage.py makemigrations appname` | 📸 Migrations for a **specific app** |
| `python manage.py migrate` | ⚡ Apply all **pending migrations** to DB |
| `python manage.py migrate appname` | ⚡ Migrate a **specific app** |
| `python manage.py migrate appname 0001` | ⏮️ **Roll back** to a specific migration |
| `python manage.py showmigrations` | 📋 Show all migrations & their **status** |
| `python manage.py showmigrations appname` | 📋 Migrations for **specific app** |
| `python manage.py sqlmigrate appname 0001` | 👁️ Show **SQL** for a migration |
| `python manage.py squashmigrations appname 0001 0005` | 🗜️ **Squash** migrations range |

> 💡 **Golden Rule →** Always run `makemigrations` → then `migrate` after changing `models.py` ✅

---

## 👤🔐 Users & Auth

| 💬 Command | ⚡ Action |
|---|---|
| `python manage.py createsuperuser` | 👑 Create **superuser** / admin account |
| `python manage.py changepassword username` | 🔑 Change a **user's password** |

---

## 🛡️⚙️ Django Admin

| 💬 Code / URL | ⚡ Action |
|---|---|
| `http://127.0.0.1:8000/admin/` | 🛡️ Open **admin panel** in browser |
| `admin.site.register(ModelName)` | ➕ Register model in `admin.py` |
| `@admin.register(ModelName)` | ➕✨ Register model using **decorator** |

### 📄 admin.py Quick Template

```python
# 📄 appname/admin.py

from django.contrib import admin  # 🛡️ import admin
from .models import Post           # 📦 import your model

# ✅ Simple registration
admin.site.register(Post)

# ✨ Custom admin class
@admin.register(Post)              # 🏷️ decorator style
class PostAdmin(admin.ModelAdmin):
    list_display  = ['title', 'author', 'created_at']  # 📋 columns
    list_filter   = ['author', 'created_at']            # 🔽 sidebar filters
    search_fields = ['title', 'content']                # 🔍 search bar
    ordering      = ['-created_at']                     # ↕️ default sort
```

---

## 🐚🔮 Django Shell

| 💬 Command | ⚡ Action |
|---|---|
| `python manage.py shell` | 🐚 Open **interactive Django shell** |
| `python manage.py shell -i ipython` | 🐚✨ Open shell with **IPython** |
| `python manage.py dbshell` | 🗄️ Open **database shell** directly |

### 💡 Useful Shell Snippets

```python
# 🐚 Inside python manage.py shell

from appname.models import Post   # 📦 import model

# 📋 Query all records
Post.objects.all()

# 🔍 Filter records
Post.objects.filter(author='Alice')

# 🆕 Create a record
Post.objects.create(title='Hello', content='World')

# ✏️ Update a record
p = Post.objects.get(id=1)
p.title = 'Updated Title'
p.save()

# 🗑️ Delete a record
Post.objects.get(id=1).delete()

# 🔢 Count records
Post.objects.count()

# 👤 User model
from django.contrib.auth.models import User
User.objects.all()
User.objects.create_superuser('admin', 'a@a.com', 'password')
```

---

## 🧪✅ Testing

| 💬 Command | ⚡ Action |
|---|---|
| `python manage.py test` | 🧪 Run **all tests** in the project |
| `python manage.py test appname` | 🧪 Run tests for a **specific app** |
| `python manage.py test appname.tests.TestClass` | 🧪 Run a **specific test class** |
| `python manage.py test appname.tests.TestClass.test_method` | 🧪 Run a **specific test** |
| `python manage.py test --verbosity=2` | 🔍 Run tests with **verbose** output |
| `python manage.py test --keepdb` | 💾 Keep test DB between runs *(faster)* |

---

## 📦🖼️ Static & Media Files

| 💬 Command | ⚡ Action |
|---|---|
| `python manage.py collectstatic` | 📦 Collect all **static files** to `STATIC_ROOT` |
| `python manage.py collectstatic --noinput` | 📦⚡ Collect static **without confirmation** |
| `python manage.py findstatic filename.css` | 🔍 Find where a **static file** comes from |

### ⚙️ Settings for Static & Media

```python
# ⚙️ settings.py

import os  # 📦 built-in

# 📦 STATIC FILES
STATIC_URL   = '/static/'                                # 🌐 URL prefix
STATICFILES_DIRS = [BASE_DIR / 'static']                 # 📁 Dev static folders
STATIC_ROOT  = BASE_DIR / 'staticfiles'                  # 📦 collectstatic output

# 🖼️ MEDIA FILES (user uploads)
MEDIA_URL    = '/media/'                                 # 🌐 URL prefix
MEDIA_ROOT   = BASE_DIR / 'media'                        # 📁 Upload destination
```

---

## 🌐🔗 URL & View Patterns

### 📄 urls.py — Project Root

```python
# 📄 projectname/urls.py

from django.contrib import admin          # 🛡️ admin
from django.urls import path, include     # 🔗 routing

urlpatterns = [
    path('admin/', admin.site.urls),      # 🛡️ admin panel
    path('', include('appname.urls')),    # 📦 include app urls
]
```

### 📄 urls.py — App Level

```python
# 📄 appname/urls.py

from django.urls import path       # 🔗 path routing
from . import views                # 👁️ import views

app_name = 'appname'               # 🏷️ namespace

urlpatterns = [
    path('', views.index, name='index'),           # 🏠 home
    path('about/', views.about, name='about'),     # ℹ️ about
    path('post/<int:pk>/', views.detail, name='detail'),  # 🔢 dynamic
]
```

### 📄 views.py — View Types

```python
# 📄 appname/views.py

from django.shortcuts import render, get_object_or_404  # 🔧 helpers
from django.http import HttpResponse                     # 🌐 response
from .models import Post                                 # 📦 model

# ─────────────────────────────────────────────────────
# 🔵 Function-Based View (FBV)
# ─────────────────────────────────────────────────────
def index(request):                        # 👁️ index view
    posts = Post.objects.all()             # 📋 all posts
    return render(request, 'index.html', {'posts': posts})  # 🌐 render

# ─────────────────────────────────────────────────────
# 🟢 Class-Based View (CBV)
# ─────────────────────────────────────────────────────
from django.views.generic import ListView, DetailView  # 🧩 CBVs

class PostListView(ListView):              # 📋 list view
    model         = Post                  # 🗄️ model
    template_name = 'post_list.html'      # 🖼️ template
    context_object_name = 'posts'         # 🏷️ context var

class PostDetailView(DetailView):         # 🔍 detail view
    model         = Post
    template_name = 'post_detail.html'
```

---

## ⚙️🔧 Settings Cheatsheet

```python
# ⚙️ settings.py — Key Sections

# ─────────────────────────────────────────
# 🔑 SECRET KEY (keep it secret! 🤫)
SECRET_KEY = 'your-secret-key-here'

# 🐛 DEBUG
DEBUG = True   # ✅ development | ❌ production → False

# 🌐 ALLOWED HOSTS
ALLOWED_HOSTS = ['*']                    # 🌍 dev
ALLOWED_HOSTS = ['yourdomain.com']       # 🏭 production

# 📦 INSTALLED APPS (add your apps here ⬇️)
INSTALLED_APPS = [
    'django.contrib.admin',              # 🛡️
    'django.contrib.auth',               # 👤
    'django.contrib.contenttypes',       # 📋
    'django.contrib.sessions',           # 🗂️
    'django.contrib.messages',           # 💬
    'django.contrib.staticfiles',        # 📦
    'appname',                           # 📦 ← your app
]

# 🗄️ DATABASE (default: SQLite)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',  # 🗄️ SQLite
        'NAME': BASE_DIR / 'db.sqlite3',          # 📄 DB file
    }
}

# 🗄️ PostgreSQL (production recommended)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',  # 🐘
        'NAME': 'dbname',
        'USER': 'dbuser',
        'PASSWORD': 'password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

# 🌍 LANGUAGE & TIME
LANGUAGE_CODE = 'en-us'               # 🌐 language
TIME_ZONE     = 'Asia/Kolkata'        # 🕐 IST | 'UTC' | 'America/New_York'
USE_TZ        = True                  # ✅ timezone-aware datetimes
```

---

## 🗄️🔍 ORM Cheatsheet

| 💬 ORM Query | ⚡ Action |
|---|---|
| `Model.objects.all()` | 📋 Get **all** records |
| `Model.objects.filter(field=value)` | 🔍 **Filter** records |
| `Model.objects.exclude(field=value)` | ❌🔍 **Exclude** matching records |
| `Model.objects.get(id=1)` | 🎯 Get **exactly one** record *(raises error if not found)* |
| `Model.objects.first()` | 1️⃣ Get **first** record |
| `Model.objects.last()` | 🔚 Get **last** record |
| `Model.objects.count()` | 🔢 **Count** records |
| `Model.objects.order_by('field')` | ⬆️ Order **ascending** |
| `Model.objects.order_by('-field')` | ⬇️ Order **descending** |
| `Model.objects.create(field=value)` | ➕ **Create** new record |
| `Model.objects.get_or_create(field=val)` | 🔍➕ Get or **create** record |
| `Model.objects.update(field=value)` | ✏️ **Update** matching records |
| `Model.objects.filter(...).delete()` | 🗑️ **Delete** matching records |
| `Model.objects.values('field')` | 📋 Return as **dictionaries** |
| `Model.objects.values_list('field', flat=True)` | 📋 Return as **flat list** |
| `Model.objects.select_related('fk')` | 🔗 Optimize **ForeignKey** queries |
| `Model.objects.prefetch_related('m2m')` | 🔗 Optimize **ManyToMany** queries |

### 🔍 Field Lookups

| 💬 Lookup | ⚡ Meaning |
|---|---|
| `field__exact=val` | 🎯 Exact match *(default)* |
| `field__iexact=val` | 🔤 Case-**insensitive** exact |
| `field__contains=val` | 🔍 Contains substring |
| `field__icontains=val` | 🔍🔤 Case-insensitive contains |
| `field__startswith=val` | 🔤⬅️ Starts with |
| `field__endswith=val` | 🔤➡️ Ends with |
| `field__gt=val` | ➕ Greater than |
| `field__gte=val` | ➕✅ Greater than or equal |
| `field__lt=val` | ➖ Less than |
| `field__lte=val` | ➖✅ Less than or equal |
| `field__in=[1,2,3]` | 📋 Value is in list |
| `field__isnull=True` | 🔲 Field **is NULL** |

---

## 🎯⚡ Full Project Workflow

```
╔══════════════════════════════════════════════════════╗
║          🦄 DJANGO PROJECT WORKFLOW 🦄               ║
╠══════════════════════════════════════════════════════╣
║  🏗️ 1. SETUP                                         ║
║  ─────────────────────────────────────────────────  ║
║  python -m venv env             🌴 create venv       ║
║  env\Scripts\activate           🟢 activate          ║
║  pip install django             📥 install django    ║
║  django-admin startproject proj . 🏗️ create project  ║
║  python manage.py startapp app  📦 create app        ║
║                                                      ║
║  ⚙️ 2. CONFIGURE                                      ║
║  ─────────────────────────────────────────────────  ║
║  Add 'app' to INSTALLED_APPS    ⚙️ in settings.py    ║
║  Set TIME_ZONE, DATABASES       🗄️ configure         ║
║                                                      ║
║  🗄️ 3. MODELS → DB                                   ║
║  ─────────────────────────────────────────────────  ║
║  Edit models.py                 ✏️ define models      ║
║  python manage.py makemigrations 📸 create migration ║
║  python manage.py migrate        ⚡ apply to DB      ║
║                                                      ║
║  🛡️ 4. ADMIN                                         ║
║  ─────────────────────────────────────────────────  ║
║  python manage.py createsuperuser 👑 create admin    ║
║  Register models in admin.py    ➕ show in panel     ║
║                                                      ║
║  🌐 5. VIEWS + URLS + TEMPLATES                      ║
║  ─────────────────────────────────────────────────  ║
║  Write views in views.py        👁️ define logic      ║
║  Map URLs in urls.py            🔗 wire up routes    ║
║  Create HTML templates          🖼️ build pages       ║
║                                                      ║
║  🚀 6. RUN                                           ║
║  ─────────────────────────────────────────────────  ║
║  python manage.py runserver     🚀 start dev server  ║
║  → http://127.0.0.1:8000/       🌐 open browser     ║
║  → http://127.0.0.1:8000/admin/ 🛡️ admin panel      ║
╚══════════════════════════════════════════════════════╝
```

---

## 📦🔧 Useful Packages to Install

| 📦 Package | ⚡ Purpose |
|---|---|
| `djangorestframework` | 🔌 Build **REST APIs** |
| `django-environ` | 🔐 Manage **env variables** *(`.env` file)* |
| `django-debug-toolbar` | 🛠️ **Debug** toolbar in browser |
| `Pillow` | 🖼️ Handle **image** fields (`ImageField`) |
| `psycopg2-binary` | 🐘 **PostgreSQL** database adapter |
| `gunicorn` | 🚀 **WSGI** server for production |
| `whitenoise` | 📦 Serve **static files** in production |
| `celery` | ⏰ **Background tasks** & scheduling |
| `django-allauth` | 🔐 Social & full **auth system** |
| `django-crispy-forms` | 🎨 Beautiful **form rendering** |
| `django-extensions` | 🛠️ Extra **management commands** |

---

> 📌 **Pin this file** &nbsp;|&nbsp; 🦄 Django 4.x / 5.x &nbsp;·&nbsp; 🐍 Python 3.x &nbsp;·&nbsp; 🗄️ SQLite / 🐘 PostgreSQL &nbsp;|&nbsp; 📅 Updated 2026
