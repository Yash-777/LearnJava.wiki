> Stack Exchange related [gist](https://gist.github.com/Yash-777/3cea60e814abe54c54273bd244c0139f)

> Stack Exchange [user all acounts](https://stackexchange.com/users/6575754/yash?tab=accounts)

> [Stack Exchange API](https://api.stackexchange.com/)


Get user's full reputation history from [Usage of /users/{id}/reputation-history/full](https://api.stackexchange.com/docs/full-reputation-history) Set the ID Number value as 5081877 for an id String value Yash-777. Get the token and send request to get JSON resposne.

When you direct access in Browser client then it responses as
```
URL:https://api.stackexchange.com/2.2/users/5081877/reputation-history/full?site=stackoverflow

Response:{"error_id":401,"error_message":"This method requires an access_token","error_name":"access_token_required"}
```

Get the answers the users in {ids} have posted [Usage of /users/{ids}/answers](https://api.stackexchange.com/docs/answers-on-users)

[Best practices for REST API design](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)

Common error HTTP status codes include:

 * 400 Bad Request – This means that client-side input fails validation.
 * 401 Unauthorized – This means the user isn’t not authorized to access a resource. It usually returns when the user isn’t authenticated.
 * 403 Forbidden – This means the user is authenticated, but it’s not allowed to access a resource.
 * 404 Not Found – This indicates that a resource is not found.
 * 500 Internal server error – This is a generic server error. It probably shouldn’t be thrown explicitly.
 * 502 Bad Gateway – This indicates an invalid response from an upstream server.
 * 503 Service Unavailable – This indicates that something unexpected happened on server side (It can be anything like server overload, some parts of the system failed, etc.).