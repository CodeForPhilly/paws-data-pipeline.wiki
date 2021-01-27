### Intro
Because the 360 view gives access to sensitive personal information, we need to ensure that only authorized users can access PDP pages.

### Roles
There are three authorization levels/user roles:
   * User: Can use **Common API** to view 360 data but not make any changes
   * Editor: User, plus can use **Editor API** to manually link existing contacts
   * Admin: Editor, plus can use **Admin API** to upload data and manage users

### Login
Upon login, the user API shall return a JSON Web Token (JWT) with a limited lifetime[1]. The JWT includes the user's role. 

### Authorization
The React client shall render only resources that are authorized by the current user's role.  The React client shall present the JWT (using the **Authorization: Bearer** header) to the API server when making a request.  
The API server shall verify that user represented by the JWT is authorized to access the requested API endpoint      


[1] 