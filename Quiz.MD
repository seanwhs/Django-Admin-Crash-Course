# **Django Admin Crash Course — Quizzes**

---

## **Pre-Course Quiz**

**Purpose:** Assess baseline knowledge of Python, Django, and web forms.

**Instructions:** Choose the correct answer or fill in the blank.

### **Questions**

1. What is the purpose of `__init__` in a Python class?
2. Which command creates a new Django project?
   a) `django-create project mysite`
   b) `django-admin startproject mysite`
   c) `python startproject mysite`
   d) `django newproject mysite`
3. True or False: Django is a front-end framework.
4. Which HTTP method is typically used to submit sensitive form data?
5. Fill in the blank: The `<input>` tag in HTML defines a _______ in a form.

### **Answer Key**

1. Initializes a new instance of a class (constructor).
2. b) `django-admin startproject mysite`
3. False — Django is a back-end framework.
4. POST
5. Field (or input element)

---

## **Post-Course Quiz**

**Purpose:** Evaluate understanding of Django Admin concepts.

### **Questions**

1. What command creates a Django superuser?
2. True or False: You must manually define all fields when creating a `ModelAdmin`.
3. Which attribute in `ModelAdmin` controls the columns shown in the list view?
4. What are the two main types of inlines in Django Admin?
5. Fill in the blank: `{% ______ %}` is required in POST forms for CSRF protection.

### **Answer Key**

1. `python manage.py createsuperuser`
2. False — `ModelAdmin` automatically uses model fields unless customized.
3. `list_display`
4. `TabularInline` and `StackedInline`
5. `{% csrf_token %}`

---

## **Hands-On Assessment (Practical Quiz)**

**Instructions:** Complete the following tasks in a Django project.

**Tasks**

1. Register a `Book` model in Django Admin with `list_display` showing `title` and `author`.
2. Create a `Chapter` model and add it as an inline to the `Book` admin.
3. Make the `published_date` field read-only in the admin.
4. Create a staff user who can only access the `Book` model.
5. Customize the Django Admin site header to “Library Management Admin”.

**Assessment Criteria**

| Task                | Max Points | Notes                            |
| ------------------- | ---------- | -------------------------------- |
| Model registration  | 2          | Correct registration in admin.py |
| Inline creation     | 2          | `ChapterInline` added and works  |
| Field customization | 1          | Read-only field implemented      |
| User permissions    | 2          | Staff user can only access Book  |
| Admin customization | 1          | Header changed successfully      |

**Total:** 8 Points

---
