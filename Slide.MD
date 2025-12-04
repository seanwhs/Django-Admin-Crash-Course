# **Django Admin Crash Course — Learner Guide**

**Audience:** Beginner–Intermediate Django users
**Duration:** 1 Day (6 Hours)
**Objective:** Learn to manage, customize, and effectively use Django’s admin interface.

---

## **1. Introduction to Django Admin**

**What is Django Admin?**

* A built-in web interface for managing Django models.
* Automatically included in every Django project.
* Provides CRUD (Create, Read, Update, Delete) operations.
* Highly customizable and secure.

**Key Features:**

* Automatic model registration.
* User authentication and permissions.
* Inline editing for related models.
* Customizable views, filters, search, and ordering.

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
3. Visit: `http://127.0.0.1:8000/admin/`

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

**Key Options:**

* `list_display` → columns shown in the list view
* `search_fields` → searchable fields
* `list_filter` → filter options in sidebar

---

## **4. Customizing Admin Views**

**Useful Admin Options:**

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

**Purpose:** Manage related objects directly in the parent model form.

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

* `TabularInline` → table-like display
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
* Only give access to necessary models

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

* Limit access to only necessary staff members.
* Customize `ModelAdmin` for usability.
* Use inline forms for related models to reduce navigation.
* Back up your database regularly.

---

## **10. Hands-On Exercises**

1. Register a `Book` model in the admin.
2. Add list display, search, and filter options.
3. Create `Chapter` inline for `Book`.
4. Create a staff user and assign permissions.

---

## **11. Resources & References**

* Django Admin documentation: [https://docs.djangoproject.com/en/stable/ref/contrib/admin/](https://docs.djangoproject.com/en/stable/ref/contrib/admin/)
* Django Official Tutorial: [https://docs.djangoproject.com/en/stable/intro/tutorial01/](https://docs.djangoproject.com/en/stable/intro/tutorial01/)
* Sample project repository: *(Add your project link here)*

---

