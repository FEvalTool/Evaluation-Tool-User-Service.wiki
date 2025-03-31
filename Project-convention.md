**Table of contents:**

- [Variable, class, and constant naming convention](#variable-class-constant-naming-convention)
- [File, application naming convention](#file-application-naming-convention)
- [Project directory structure](#project-directory-structure)

## Variable, class, and constant naming convention

This project is written in Python, so the naming convention is based on PEP8, which is:
- Variable name: snake_case
- Class name: PascalCase
- Constant name: UPPERCASE_SNAKE_CASE

## File, application naming convention
File name is follow the snake_case naming convention

Application name is lowercase, plural (For example: users, evaluations, criteria)

## Project directory structure
This project is written in Django, which contains multiple applications. The structure of an application will mostly look like this:

```md
/application
│── migrations/ (Contain migration files
│── serializers/ (Contain request, response serializer, and validation)
│── tests/ (Contain test file)
│── urls/ (Contain URLs route definition for this application)
│── views/ (Contain logic views for each URLs)
│── apps.py (Application definition file)
│── constants.py (List of constants used in this application)
│── models.py (Models definition)
```