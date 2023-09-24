# Development Guidelines

## Authorization Checks Checks

...

## Request Validation Checks

### Introduction
In this project, we use the `jakarta.validation` library for general validation checks. We've also created a custom validation annotation called `@AtLeastOneFieldIsNotEmpty`. This custom validation is mainly used to validate request parameters, making it easier to perform Authorization checks.

### Why We Use Custom Validation
When a user makes a request to the `GET /users` API, we have two options:

1. **Fetch All Users**: Retrieve all users that the requestor has the right to access.
2. **Enforce Parameters**: Require the requestor to specify at least one parameter: `organizationId` or `projectId`.

`Option 1.` will require a lot of effort to be implemented and also it could be error-prone while we progress with this project where new requirements/scenarios/corner-cases will be added

We choose to follow **Option 2** for the following reasons:
- Simpler to implement and maintain.
- Reduces the risk of errors during Authorization checks.
- Improves performance by limiting the database query scope.

### Example Implementation

Here's how to implement this in Java:

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder(toBuilder = true)
@AtLeastOneFieldIsNotEmpty(fieldNames = {QueryParamNames.ORGANIZATION_ID, QueryParamNames.PROJECT_ID})
public class UserCriteria {
    private String email;
    private String organizationId;
    private String projectId;
    private String orgRoleName;
}

```

And the corresponding API endpoint:
```java
@PreAuthorize("@securityUtils.hasAuthorityToRequestedOrgId('OP_READ_DOCUMENT') " +
            "|| @securityUtils.hasAuthorityToRequestedProjectId()")
@GetMapping("/users")
public Page<User> getAllUsers(@Valid UserCriteria criteria, Pageable pageable) throws Exception {
    // run code to get the user from the database
    return userService.getAllUsers(criteria, pageable);
}
```


> 📝NOTE: 
> 
> When designing new API id is **crucial** to have in mind the security of APIs. A combination of Authorization checks and Criteria Validation checks should be applied, as described above, to make sure that the API user has requested information that has right to access. PRs that not respect this will be rejected.


## Database Criteria Builder
...
 