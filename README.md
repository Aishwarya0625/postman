# postman
Postman Experiment – User Login Authentication
Step 1: Open Postman
- Select New → HTTP Request.
- Select method POST.
- Enter the URL:
https://dummyjson.com/auth/login

 Copy
Step 2: Select Body
- Click Body.
- Select raw.
- Select JSON from the dropdown.
Enter:
{
  "username": "emilys",
  "password": "emilyspass"
}


Step 3: Click Send
Expected status: 200 OK
Expected response contains:
{
  "accessToken": "eyJ...",
  "refreshToken": "eyJ...",
  "id": 1,
  "username": "emilys",
  "email": "emily.wilson@x.dummyjson.com"
}


The actual response includes additional user details and token values.
Step 4: Test invalid login
Keep the same POST URL and change the Body:
{
  "username": "wronguser",
  "password": "wrongpass"
}


Expected response:
{
  "message": "Invalid credentials"
}


Expected status: 400 Bad Request.
Step 5: Test missing password
Keep the same POST URL and enter:
{
  "username": "emilys"
}


Expected response:
{
  "message": "Username and password required"
}


Expected status: 400 Bad Request.
