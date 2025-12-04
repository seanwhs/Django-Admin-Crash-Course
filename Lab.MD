# **Django Admin Crash Course — Lab**

**Duration:** 2–3 hours
**Objective:** Practice core Django Admin tasks, reinforce learning, and apply concepts from quizzes.

---

## **Lab Setup**

1. Ensure Python and Django are installed:

   ```bash
   python -m pip install django
   ```
2. Create a new Django project:

   ```bash
   django-admin startproject library_project
   cd library_project
   python manage.py startapp library_app
   ```
3. Add `library_app` to `INSTALLED_APPS` in `settings.py`.
4. Apply initial migrations:

   ```bash
   python manage.py migrate
   ```

---

## **Lab Tasks**

### **Task 1 — Create Models**

1. In `library_app/models.py`, create models `Book` and `Chapter`:

   ```python
   from django.db import models

   class Book(models.Model):
       title = models.CharField(max_length=100)
       author = models.CharField(max_length=100)
       published_date = models.DateField()

       def __str__(self):
           return self.title

   class Chapter(models.Model):
       book = models.ForeignKey(Book, on_delete=models.CASCADE)
       title = models.CharField(max_length=100)
       number = models.IntegerField()

       def __str__(self):
           return f"{self.number}. {self.title}"
   ```
2. Apply migrations:

   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

---

### **Task 2 — Register Models in Admin**

1. Open `library_app/admin.py`.
2. Register `Book` and `Chapter` models:

   ```python
   from django.contrib import admin
   from .models import Book, Chapter

   class ChapterInline(admin.TabularInline):
       model = Chapter
       extra = 1

   @admin.register(Book)
   class BookAdmin(admin.ModelAdmin):
       list_display = ('title', 'author', 'published_date')
       inlines = [ChapterInline]
       readonly_fields = ('published_date',)
   ```
3. Create a superuser:

   ```bash
   python manage.py createsuperuser
   ```

---

### **Task 3 — Admin Customization**

1. Change admin site header in `library_app/admin.py`:

   ```python
   admin.site.site_header = "Library Management Admin"
   admin.site.site_title = "Library Admin Portal"
   admin.site.index_title = "Welcome to Library Admin"
   ```

---

### **Task 4 — Permissions & Users**

1. Create a staff user who can only manage the `Book` model:

   ```bash
   python manage.py shell
   ```

   ```python
   from django.contrib.auth.models import User, Group, Permission
   from library_app.models import Book

   # Create user
   user = User.objects.create_user('staff1', password='pass123')
   user.is_staff = True
   user.save()

   # Assign permissions for Book model
   permissions = Permission.objects.filter(content_type__app_label='library_app', content_type__model='book')
   user.user_permissions.set(permissions)
   user.save()
   ```
2. Test by logging in as the staff user. Only `Book` should be visible.

---

### **Task 5 — Test & Verify**

1. Access Django Admin at `http://127.0.0.1:8000/admin/`.
2. Verify:

   * `Book` list displays correct fields.
   * Inline chapters appear under each book.
   * `published_date` is read-only.
   * Staff user has restricted access.
   * Admin header displays “Library Management Admin”.

---

### **Optional Bonus Tasks**

* Add search functionality in `BookAdmin`:

  ```python
  search_fields = ('title', 'author')
  ```
* Add filters by `published_date`:

  ```python
  list_filter = ('published_date',)
  ```
* Add fieldsets for better form layout.

