**Table of contents:**

- [Authentication workflow](#authentication-workflow)

# Authentication workflow

We will mention the old design and the new design of some workflow in authentication:
- [Create user account](#create-user-account)
- [Login](#login)
- [First time create password/security question/answer](#first-time-create-passwordsecurity-questionanswer)

## Create user account
In the rebase project, we set up new user account in the django admin page. After reviewing, we see that django admin is not sufficient for this application (some feature in this application cannot be done in django admin, the other can be done but hard to maintain), so we decide to use React application instead of django admin to handle user management, and **this will apply to all user workflow in the user application**

Create user account workflow will be like below:
<img width="1121" height="371" alt="User application-create-user-account" src="https://github.com/user-attachments/assets/fb6fd528-424d-4f6c-9c6b-13f23957c101" />

So the input of the application workflow will include user information like {full name, dob, phone number, identity number}, the low-level workflow will be like below:
- Create username with index from full name (we will set it following the rule, get the first name, and the first character of the last name, if the name exist, indexing the number, for example (Nguyen Tuan Anh - AnhNT, Nguyen Tung Anh - AnhNT2, ...)
- Set other user information (dob, phone number,identity number)
- Set initial password
- Save user
- Send (username, password) to frontend

## Login
Logic workflow in the rebase project work like below:
- Validate username/password
- If pass => check is_default_password
- If is_default_password == True => login account for the first time => send redirect request (status 30x) (frontend need to handle redirect request)
- If is_default_password == False => create access token and refresh token

Logic workflow in the new version have some big changes:
- We not only check is_default_password flag, but also check is_security_question_set
- In both case (when account is setup for the first time?), access token always generate (no refresh token)
- If is_default_password == True or is_security_question_set == False => Not complete setup account for the first time => generate token that said it is pass password verification step. This token will be added in set password and set security question/answer APIs to check if user are verified by password or not (This approach reduce the complexity in frontend)

## First time create password/security question/answer
In the old rebase project, we handle first time create password/security question/answer in 1 API:
- Input: {username,  password, new_password, question, answer}
- Validate username, password
- Set up new password
- Set up question, answer

We notice that this implementation has some drawbacks:
- Logic is too complex (need to set new password and question/answer at the same time in frontend, if the process not complete, reset the whole process)
- Duplicate logic (this logic also contain logic in change_password and forgot_password)

To tackle those drawbacks mention above, we decide to separate the logic into 2 separated API view (set_password and set_security_question_answers) and reuse the API view set_password for both set password for first time and update password

The new logic process look like below (same process for both password and security QA):
- Receive password verify token mention in the Login workflow
- Validate token => check scope => if valid token => get username
- Retrieve user info and update password/security QA

We mention about token scope, there will be 2 scope in this case: password_verify_scope and security_question_scope, depend on how user get token (for the login workflow case, user get token from password => token will have password_verify scope. If user forgot password and answer security question => receive token have security_question_scope)

For setting password, it can use both password_verify_scope and security_question_scope token to change password, but for set security QA, it can only use password_verify_scope to change security question.