# Postman Configuration – IBM Cloudant

## Objective
To retrieve all documents stored in IBM Cloudant using Postman.

## Request Configuration

- Method: GET
- Authorization: Bearer Token
- Header: Accept: application/json

## API Endpoint

```text
https://YOUR_CLOUDANT_HOST/YOUR_DATABASE_NAME/_all_docs?include_docs=true
```

## Procedure

1. Open Postman.
2. Create a new GET request.
3. Enter the Cloudant API endpoint.
4. Select Bearer Token in the Authorization tab.
5. Enter a valid IBM IAM access token.
6. Click Send.
7. Check the JSON response.

## Expected Result

Postman returns the stored documents along with their IDs and revision information.

## Conclusion

Successfully retrieved Cloudant database documents through Postman REST API.
