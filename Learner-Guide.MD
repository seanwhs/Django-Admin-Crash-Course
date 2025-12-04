# **Django Admin Crash Course — Learner Guide**

**Audience:** Beginner–Intermediate Django users
**Duration:** 1 Day (6 Hours)
**Objective:** Learn to manage, customize, and use Django’s admin interface effectively.

---

## **1. Introduction to Django Admin**

**What is Django Admin?**

* A built-in web interface for managing your Django models.
* Automatically included in every Django project.
* Provides CRUD (Create, Read, Update, Delete) operations.
* Secure, customizable, and user-friendly.

**Key Features:**

* Automatic model registration
* User authentication and permissions
* Inline editing for related models
* Filters, search, ordering, and custom views

**Why Use Django Admin?**

* Speeds up development and data management
* Reduces the need for custom interfaces for internal tools
* Provides ready-to-use authentication and access control

---

## **2. Accessing Django Admin**

**Steps:**

1. Run the development server:

   ```bash
   python manage.py runserver
   ```
2. Create a superuser:

   ```bash
   python manage.py createsuperuser
   ```
3. Open in your browser: `http://127.0.0.1:8000/admin/`

**Roles:**

* **Superuser:** Full access to all models and admin settings.
* **Staff user:** Limited access based on assigned permissions.

---

## **3. Registering Models**

**Basic Registration:**

```python
from django.contrib import admin
from .models import Book

admin.site.register(Book)
```

**Customizing ModelAdmin:**

```python
class BookAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'published_date')
    search_fields = ('title', 'author')
    list_filter = ('published_date',)

admin.site.register(Book, BookAdmin)
```

**Important Options:**

* `list_display` → columns shown in the list view
* `search_fields` → searchable fields
* `list_filter` → filters in the sidebar

---

## **4. Customizing Admin Views**

**Useful Options:**

* **Ordering:**

  ```python
  ordering = ('-published_date',)
  ```
* **Pagination:**

  ```python
  list_per_page = 20
  ```
* **Date Hierarchy:**

  ```python
  date_hierarchy = 'published_date'
  ```

---

## **5. Inline Models**

**Purpose:** Edit related objects within a parent model form.

**Example:** `Book` has `Chapter`

```python
from django.contrib import admin
from .models import Book, Chapter

class ChapterInline(admin.TabularInline):
    model = Chapter
    extra = 1

class BookAdmin(admin.ModelAdmin):
    inlines = [ChapterInline]

admin.site.register(Book, BookAdmin)
```

**Types:**

* `TabularInline` → table-like layout
* `StackedInline` → stacked layout

---

## **6. Field Customization**

* **Read-only fields:**

  ```python
  readonly_fields = ('created_at',)
  ```
* **Organize fields:**

  ```python
  fieldsets = (
      (None, {'fields': ('title', 'author')}),
      ('Advanced options', {'fields': ('published_date',)}),
  )
  ```
* **Validation:** Handled in models or custom forms

---

## **7. User Management & Permissions**

**Staff users:**

```bash
python manage.py createsuperuser --staff
```

**Permissions:**

* Model-level: view, add, change, delete
* Groups: assign bulk permissions
* Only grant access to necessary models

---

## **8. Admin Site Customization**

**Change titles and headers:**

```python
admin.site.site_header = "Library Admin"
admin.site.site_title = "Library Portal"
admin.site.index_title = "Admin Dashboard"
```

**Add CSS/JS for custom UX** if needed

---

## **9. Best Practices**

* Limit access to staff users only
* Customize `ModelAdmin` for usability
* Use inline forms for related models to reduce navigation
* Regularly back up your database
* Keep the admin interface clean and organized

---

## **10. Hands-On Exercises**

1. Register a `Book` model in the admin
2. Add list display, search, and filter options
3. Create a `Chapter` inline for `Book`
4. Create a staff user and assign permissions
5. Customize the admin site headers and titles

---

## **11. Resources & References**

* Django Admin documentation: [https://docs.djangoproject.com/en/stable/ref/contrib/admin/](https://docs.djangoproject.com/en/stable/ref/contrib/admin/)
* Django Official Tutorial: [https://docs.djangoproject.com/en/stable/intro/tutorial01/](https://docs.djangoproject.com/en/stable/intro/tutorial01/)
* Sample project repository: *(Add your project link here)*

---

