# **Django Admin Crash Course — Trainer Guide**

**Audience:** Beginner–Intermediate Django users
**Duration:** 1 Day (6 Hours)
**Format:** Lecture + Demonstration + Hands-on Exercises
**Objective:** Enable learners to manage, customize, and effectively use Django’s admin interface

---

## **1. Course Overview**

**Trainer Notes:**

* Introduce the course objectives and agenda.
* Emphasize practical, hands-on learning.
* Ensure learners have Python and Django installed beforehand.

**Learning Outcomes:**
By the end of this course, learners should be able to:

1. Understand Django admin features and use cases.
2. Register and customize models in the admin.
3. Work with inline models and field customization.
4. Manage users and permissions.
5. Customize the admin interface for a better user experience.

---

## **2. Pre-Course Setup (Before Class)**

**Trainer Checklist:**

* Ensure Python (3.10+) and Django (4.x+) are installed.
* Prepare a sample Django project with at least 2 models (`Book` and `Chapter`).
* Confirm learners have internet access and IDE/editor ready.
* Create superuser account for demonstrations.

**Commands to verify installation:**

```bash
python --version
django-admin --version
```

---

## **3. Training Agenda & Timing**

| Time        | Topic                         | Trainer Notes                                                                                       |
| ----------- | ----------------------------- | --------------------------------------------------------------------------------------------------- |
| 0:00 – 0:30 | Introduction to Django Admin  | Explain the purpose, features, and benefits. Use slides or board.                                   |
| 0:30 – 1:00 | Accessing Django Admin        | Demonstrate `runserver` and `createsuperuser`. Let learners follow along.                           |
| 1:00 – 1:45 | Registering Models            | Show basic registration and `ModelAdmin`. Explain list display, search, and filters.                |
| 1:45 – 2:15 | Break                         |                                                                                                     |
| 2:15 – 3:00 | Inline Models                 | Demonstrate `TabularInline` vs `StackedInline`. Hands-on: learners create `ChapterInline`.          |
| 3:00 – 3:45 | Field Customization           | Explain `readonly_fields`, `fieldsets`, `ordering`, and validation.                                 |
| 3:45 – 4:15 | User Management & Permissions | Demonstrate creating staff users, assigning permissions, and using groups.                          |
| 4:15 – 4:45 | Admin Site Customization      | Customize headers, titles, and optional CSS/JS enhancements.                                        |
| 4:45 – 5:30 | Hands-On Exercises            | Learners perform exercises: register models, customize admin, add inline forms, assign permissions. |
| 5:30 – 6:00 | Q&A & Wrap-Up                 | Recap key points, provide resources, answer questions.                                              |

---

## **4. Teaching Tips**

* **Engagement:** Encourage learners to ask questions as they follow along.
* **Demonstration:** Always code live in a sample project; avoid just slides.
* **Hands-on Focus:** Allow 70% of the time for learners to practice.
* **Errors as Learning:** Demonstrate common mistakes, e.g., forgetting to register a model or misconfiguring permissions.
* **Check Understanding:** Quick verbal quizzes after each section.

---

## **5. Hands-On Exercises — Trainer Notes**

1. **Register a Book model**

   * Guide learners step by step.
   * Explain why each line of `ModelAdmin` matters.

2. **Add search, list, and filters**

   * Encourage learners to experiment with different fields.

3. **Create an inline model**

   * Show both `TabularInline` and `StackedInline`.
   * Ask learners to test adding multiple chapters directly from the Book form.

4. **Staff user permissions**

   * Demonstrate creating a user and restricting access to only `Book`.
   * Verify by logging in as the staff user.

5. **Customize admin site headers**

   * Highlight visual improvements for better UX.

---

## **6. Troubleshooting Tips**

* **Superuser cannot login:** Ensure `is_staff=True` and password is correct.
* **Model not appearing in admin:** Check if registered properly.
* **Inline form not showing:** Confirm `model` in Inline class is correct and relationships exist.
* **Search not working:** Ensure `search_fields` points to CharField or TextField.

---

## **7. Resources for Trainers & Learners**

* Django Admin docs: [https://docs.djangoproject.com/en/stable/ref/contrib/admin/](https://docs.djangoproject.com/en/stable/ref/contrib/admin/)
* Django official tutorial: [https://docs.djangoproject.com/en/stable/intro/tutorial01/](https://docs.djangoproject.com/en/stable/intro/tutorial01/)
* Sample projects repository: *(add link)*

---

## **8. Assessment Suggestions**

* **Formative:** Observe learners during exercises. Ask questions to check understanding.
* **Summative:**

  * Mini-quiz (5–10 questions on model registration, field customization, inline models).
  * Practical exercise: Register a new model with inline, search, and filter.

---
