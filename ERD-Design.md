**Table of contents:**

- [User ERD](#user-ERD)

## User ERD

Here is the old ERD design from rebase-project:

<img width="1441" height="501" alt="User application-Old ERD" src="https://github.com/user-attachments/assets/ebaf3489-4f84-4d39-934b-9c0db11340ac" />

Detail about this design:
- All of the primary keys in this design are UUID
- User model has init_password and is_default_password fields, which relate to the create user account actions (when user account is created, init_password will be generated and is_default_password set to True)
- User only has one security question and answer (For forgot password), security question is set by user
- User model also has is_staff field, which check if the user can modify in the django admin page
- Employee will have related to user, employee information contain the access level, role, and team that employee will be joined
- CustomUserPermission is a table contains all access level and the permission for each access level
- Team table can have parent-child relationship (one team can be a parent of another team), One team can have one/many employee

Update change for this design:
- Simplify the primary keys (using integer instead of UUID)
- Remove init_password field (since we have password field from django User model)
- User will have multiple security question and answer (in this application, we will set it to 3), user won't design security questions, those will be designed by admin instead (Design new tables to store security questions and user questions/answers) 
- Remove is_staff field (we don't use django admin page in this new application, instead, we design new frontend to manage user)
- Add more information to User table (phone number, identity number, dob)
- Add is_security_question_set flag to User table to check if the user security questions/answers are set
- Remove parent-child relationship in Team table

New ERD design:
<img width="1381" height="568" alt="User application-ERD" src="https://github.com/user-attachments/assets/48b19784-b08c-46e7-aac7-365f11d5879a" />

