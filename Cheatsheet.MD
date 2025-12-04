Here’s a **Django Admin Crash Course Cheat Sheet**—a compact, high-yield reference for learners:

---

# **Django Admin Cheat Sheet**

## **1. Setup & Project Basics**

```bash
# Install Django
pip install django

# Create project
django-admin startproject project_name
cd project_name

# Create app
python manage.py startapp app_name

# Add app to INSTALLED_APPS in settings.py

# Apply migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser
```

---

## **2. Models**

```python
from django.db import models

class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.CharField(max_length=100)
    published_date = models.DateField()

    def __str__(self):
        return self.title
```

* `CharField` → text
* `IntegerField` → numbers
* `DateField` → dates
* `ForeignKey` → relationship to another model

---

## **3. Register Models in Admin**

```python
from django.contrib import admin
from .models import Book

@admin.register(Book)
class BookAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'published_date')
    search_fields = ('title', 'author')
    list_filter = ('published_date',)
```

* `list_display` → columns in admin list view
* `search_fields` → enable search
* `list_filter` → add sidebar filters

**Inline models:**

```python
class ChapterInline(admin.TabularInline):
    model = Chapter
    extra = 1

class BookAdmin(admin.ModelAdmin):
    inlines = [ChapterInline]
```

---

## **4. Admin Customization**

```python
admin.site.site_header = "Library Management Admin"
admin.site.site_title = "Library Admin Portal"
admin.site.index_title = "Welcome to Library Admin"
```

* `readonly_fields` → make fields uneditable in admin
* `fieldsets` → organize form layout

---

## **5. Users & Permissions**

```python
from django.contrib.auth.models import User, Permission

# Create staff user
user = User.objects.create_user('staff1', password='pass123')
user.is_staff = True
user.save()

# Assign model permissions
permissions = Permission.objects.filter(content_type__app_label='app_name', content_type__model='book')
user.user_permissions.set(permissions)
user.save()
```

* `is_staff` → allows access to admin
* `is_superuser` → full access
* `user_permissions` → restrict model access

---

## **6. Commands**

```bash
python manage.py runserver       # Start development server
python manage.py makemigrations  # Prepare migrations
python manage.py migrate         # Apply migrations
python manage.py createsuperuser # Create admin user
```

---

## **7. Quick Tips**

* POST forms in admin are CSRF-protected by default
* Inline models allow editing related objects on the same page
* Admin filters/search speed up data lookup
* `__str__()` method controls display in admin lists

---

This cheat sheet is perfect for **quick reference during labs or real projects**.

I can also create a **1-page visual PDF cheat sheet** with examples and color-coded sections if you want it for printing.

Do you want me to do that?
