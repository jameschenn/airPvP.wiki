## Users

Unregistered users can signup for an account by clicking on the Sign Up button.
```
POST /signup
```
Registered users can log in by clicking on the login button
```
POST /login
```
Logged in users can logout by clicking on the logout button
```
POST /logout
```

## Spots
All users can view all spots
```
GET /spots
```
and individual spots
```
GET /spots/:spotId

Logged in users can create, edit, and delete their own spots
```
POST /spots
PUT /spots/:spotId
DELETE /spots/:spotId
```
## Reviews

Registered users can create, read, update, and delete reviews on spots
```
GET /spots/:spotId/reviews
POST /spots/:spotId/reviews
PUT /spots/:spotId/reviews/:reviewId
DELETE /spots/:spotId/reviews/:reviewId
```
