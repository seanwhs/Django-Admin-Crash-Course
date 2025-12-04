# **📋 Django Forms Post-Course Assessment**

**Instructions:** Choose the correct answer or fill in the blank.

---

## **Section 1 — Python & Django Basics**

1. Explain the role of `__init__` in a Python class.
2. Which Python data type is typically used for storing text?
   a) int
   b) str
   c) bool
   d) float
3. What command installs Django in your Python environment?
4. True or False: Django is a front-end framework.
5. Which command correctly starts a new Django project?
   a) `django-create project mysite`
   b) `django-admin startproject mysite`
   c) `python startproject mysite`
   d) `django newproject mysite`

---

## **Section 2 — Web Forms & HTTP**

6. Which HTTP method should you use to submit form data securely?
7. True or False: GET requests are suitable for sending passwords.
8. Describe the main purpose of an HTML form.
9. Fill in the blank: The `<input>` tag in HTML defines a _______ in a form.
10. Which HTTP status code usually indicates a successful form submission and redirect?

---

## **Section 3 — Django Forms Knowledge**

11. Name two types of forms provided by Django.
12. True or False: `forms.ModelForm` requires you to manually define every field.
13. Explain the difference between a field and a widget in Django forms.
14. Fill in the blank: Server-side form validation in Django is usually handled by the `______` method.
15. Which Django template tag must be included in POST forms to protect against CSRF attacks?

---

## **Answer Key — Post-Course Assessment**

**Section 1 — Python & Django Basics**

1. It initializes a new instance of the class; it acts as a constructor.
2. b) str
3. `pip install django`
4. False — Django is a back-end framework.
5. b) `django-admin startproject mysite`

**Section 2 — Web Forms & HTTP**
6. POST
7. False — sensitive data should always use POST.
8. To collect user input and send it to a server for processing.
9. Field (or input element).
10. 302 (redirect) or 200 (success)

**Section 3 — Django Forms Knowledge**
11. `forms.Form` and `forms.ModelForm`
12. False — `ModelForm` automatically generates fields based on the model.
13. Field defines the type of data (e.g., CharField); widget defines how the field is displayed in HTML (e.g., TextInput).
14. `clean()` (or `clean_<field>()` for field-level validation)
15. `{% csrf_token %}`

---
