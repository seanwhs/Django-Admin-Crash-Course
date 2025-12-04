# **📚 Django Admin 1-Day Crash Course — Lesson Plan**

**Course Duration:** 6 hours
**Audience:** Beginner–Intermediate Django users
**Format:** Instructor-led (in-person or virtual)

---

## **Module 1 — Introduction to Django Admin (30 min)**

**Learning Objectives:**

* Understand what Django Admin is and why it’s useful
* Access the admin site and create a superuser

**Trainer Notes:**

* Explain that Admin is automatically included in Django projects
* Demonstrate creating a superuser: `python manage.py createsuperuser`

**Activities:**

* Learners log in to `/admin/`
* Explore default models (User, Group)

**Checkpoint Questions:**

* What is the difference between a superuser and a staff user?
* How do you access the admin panel?

---

## **Module 2 — Registering Models & Basic Customization (60 min)**

**Learning Objectives:**

* Register models in admin
* Customize list display, filters, and search

**Trainer Notes:**

* Show `admin.site.register(Model)`
* Explain `list_display`, `list_filter`, `search_fields`

**Hands-On:**

* Register `Book` and `Author` models
* Add search fields and filters

**Checkpoint Questions:**

* How do you display additional fields in the admin list view?
* How can you filter data by a specific field?

---

## **Module 3 — Inline Models & Field Customization (45 min)**

**Learning Objectives:**

* Use inline models (`TabularInline`, `StackedInline`)
* Customize fields (`readonly_fields`, `fieldsets`)

**Trainer Notes:**

* Explain inline relationships between models (e.g., Book → Chapters)
* Highlight fieldsets for organizing fields

**Hands-On:**

* Create an inline for `Chapter` under `Book`
* Make `created_at` a read-only field

**Checkpoint Questions:**

* What’s the difference between `TabularInline` and `StackedInline`?
* How do you make a field read-only?

---

## **Module 4 — User Management & Permissions (45 min)**

**Learning Objectives:**

* Manage users and groups in admin
* Assign permissions to staff

**Trainer Notes:**

* Show adding staff users and setting permissions
* Explain difference between model-level and object-level permissions

**Hands-On:**

* Create a staff user and assign view/edit permissions for `Book`
* Add the user to a group with custom permissions

**Checkpoint Questions:**

* How can you restrict a staff user from editing certain models?
* What’s the difference between a group and individual permissions?

---

## **Module 5 — Admin Site Customization (45 min)**

**Learning Objectives:**

* Customize site title, header, and index template
* Add CSS/JS for better admin UX

**Trainer Notes:**

* Show `admin.site.site_header`, `admin.site.site_title`, `admin.site.index_title`
* Optional: include small CSS/JS snippets

**Hands-On:**

* Change site title to “Library Admin”
* Customize index page for better usability

**Checkpoint Questions:**

* How do you change the admin site header?
* How can you add custom CSS or JS to admin?

---

## **Module 6 — Advanced Tips & Best Practices (30 min)**

**Learning Objectives:**

* Improve admin efficiency using ordering, date hierarchy, and pagination
* Ensure sensitive fields are protected

**Trainer Notes:**

* Demonstrate `list_per_page`, `ordering`, `date_hierarchy`
* Emphasize security best practices

**Hands-On:**

* Add ordering and date hierarchy to `Book`
* Verify sensitive fields are read-only or hidden

**Checkpoint Questions:**

* How can you improve admin usability for large datasets?
* How do you protect sensitive data in admin?

---

## **Wrap-Up & Q&A (15 min)**

* Review key concepts: registering models, inline forms, permissions, customization
* Discuss real-world admin use cases
* Provide cheat sheet and post-course resources

