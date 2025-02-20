### ** GetRichQwik Backend API Documentation ** 

#### **USER AUTHENTICATION/AUTHORIZATION

## Endpoints that Require Authentication

All Endpoints below that require a logged-in user will return an error if no valid session exists. 

# Error Response: Authentication Required
# * Status Code: 401
# * Headers:
    * Content-Type: application/json
# * Body:

```json
{
  "message": "Authentication required"
}

```

