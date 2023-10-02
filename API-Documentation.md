# 1. User Controller API Documentation

The User Controller API provides endpoints for managing user-related operations.

## 1.1 Get All Users

Retrieve a list of all users based on the provided criteria.

- **Route:** `GET /users`
- **Summary:** Get all users
- **Description:** Retrieve a list of all users based on the provided criteria.

### Request Parameters

- `criteria` (optional): User search criteria.
- `pageable` (optional): Pagination information.

### Response

A paginated list of user objects.

## 1.2 Get User by ID

Retrieve a user by their unique ID.

- **Route:** `GET /users/{id}`
- **Summary:** Get user by ID
- **Description:** Retrieve a user by their unique ID.

### Path Parameters

- `id`: The unique ID of the user to retrieve.

### Response

The user object.

## 1.3 Get User Profile by ID

Retrieve a user's profile by their unique ID.

- **Route:** `GET /profile`
- **Summary:** Get user profile by ID
- **Description:** Retrieve a user's profile by their unique ID.

### Path Parameters

- `id`: The unique ID of the user to retrieve.

### Response

The user's profile object.

## 1.4 Get User by Email

Retrieve user information based on their email address. This method decodes the user's JWT based on the provided email and returns a JWTResponse containing the user's JWT token.

- **Route:** `GET /users/login`
- **Summary:** Get user by email
- **Description:** Retrieve user information based on their email address. This method decodes the user's JWT based on the provided email and returns a JWTResponse containing the user's JWT token.

### Request Parameters

- `email`: The email address of the user.

### Response

A JWTResponse containing the JWT token.

## JWTResponse Object

- `token`: The JWT token.

# 2. Project Controller API Documentation

The Project Controller API provides endpoints for managing project-related operations.

## 2.1 Get Project by ID

Retrieve project details by its unique ID. The user must have the appropriate permissions to access this project.

- **Route:** `GET /projects/{id}`
- **Summary:** Get project by ID
- **Description:** Retrieve project details by its unique ID. The user must have the appropriate permissions to access this project.

### Path Parameters

- `id`: The unique ID of the project to retrieve.

### Response

The project object.

## 2.2 Get All Projects

Retrieve a list of all projects based on the provided criteria. The user must have the necessary permissions to access these projects.

- **Route:** `GET /projects`
- **Summary:** Get all projects
- **Description:** Retrieve a list of all projects based on the provided criteria. The user must have the necessary permissions to access these projects.

### Request Parameters

- `criteria` (optional): Project search criteria.
- `pageable` (optional): Pagination information.

### Response

A paginated list of project objects.

## 2.3 Create a New Project

Create a new project for the organization. The user must have the necessary permissions to create projects for the organization. This endpoint accepts a JSON payload describing the project details.

- **Route:** `POST /projects`
- **Summary:** Create a new project
- **Description:** Create a new project for the organization. The user must have the necessary permissions to create projects for the organization. This endpoint accepts a JSON payload describing the project details.

### Request Body

A JSON object describing the project details.

### Response

The created project object.

## 2.4 Update a Project by ID

Update a project by ID. The user has to be a member of the project and have permission to update the project. The organization ID can't be changed once the project has been created. Project agents will be updated in this endpoint. Project members will be updated to the `/projects/{id}/members` endpoint (Get all by project id, add user, remove user).

- **Route:** `PUT /projects/{id}`
- **Summary:** Update a project by ID
- **Description:** Update a project by ID. The user has to be a member of the project and have permission to update the project. The organization ID can't be changed once the project has been created. Project agents will be updated in this endpoint. Project members will be updated to the `/projects/{id}/members` endpoint (Get all by project id, add user, remove user).

### Path Parameters

- `id`: The unique ID of the project to update.

### Request Body

A JSON object describing the updated project details.

### Response

The updated project object.

## 2.5 Delete Project by ID

Delete a project by its unique ID. To perform this operation, the user must have the necessary permissions to delete the specified project.

- **Route:** `DELETE /projects/{id}`
- **Summary:** Delete project by ID
- **Description:** Delete a project by its unique ID. To perform this operation, the user must have the necessary permissions to delete the specified project.

### Path Parameters

- `id`: The unique ID of the project to delete.

## 2.6 Get All Project Members

Retrieve a list of all members associated with a project by its unique ID. The user must have the necessary permissions to access these project members. Additionally, the system should validate that the requesting user has the required permissions and that the role level is appropriate for accessing the project members.

- **Route:** `GET /projects/{id}/users`
- **Summary:** Get all project members
- **Description:** Retrieve a list of all members associated with a project by its unique ID. The user must have the necessary permissions to access these project members. Additionally, the system should validate that the requesting user has the required permissions and that the role level is appropriate for accessing the project members.

### Path Parameters

- `id`: The unique ID of the project to retrieve members for.

### Response

A list of project member objects.

## 2.7 Add a Member to a Project

Add a new member to a project by specifying the project ID. The user must have the necessary permissions to add members to this project.

- **Route:** `POST /projects/{id}/users`
- **Summary:** Add a member to a project
- **Description:** Add a new member to a project by specifying the project ID. The user must have the necessary permissions to add members to this project.

### Path Parameters

- `id`: The unique ID of the project to add the member to.

### Request Body

A JSON object describing the project member details.

### Response

The created project member object.

## 2.8 Remove a Member from a Project

Remove a member from a project by specifying both the project ID and the user ID. The user must have the necessary permissions to remove members from this project.

- **Route:** `DELETE /projects/{projectId}/users/{userId}`
- **Summary:** Remove a member from a project
- **Description:** Remove a member from a project by specifying both the project ID and the user ID. The user must have the necessary permissions to remove members from this project.

### Path Parameters

- `projectId`: The unique ID of the project.
- `userId`: The unique ID of the user to remove from the project.

---

**Note:** Replace `<id>` with the actual project ID when making API requests.

**Note:** Ensure proper authentication and authorization for these endpoints according to your application's security requirements.

# 3. Organization Controller API Documentation

The Organization Controller API provides endpoints for managing organization-related operations.

## 3.1 Get All Organizations

Retrieve a list of all organizations based on the provided criteria.

- **Route:** `GET /organizations`
- **Summary:** Get all organizations
- **Description:** Retrieve a list of all organizations based on the provided criteria.

### Request Parameters

- `criteria` (optional): Organization search criteria.
- `pageable` (optional): Pagination information.

### Response

A paginated list of organization objects.

## 3.2 Get Organization by ID

Retrieve an organization by its unique ID.

- **Route:** `GET /organizations/{id}`
- **Summary:** Get organization by ID
- **Description:** Retrieve an organization by its unique ID.

### Path Parameters

- `id`: The unique ID of the organization to retrieve.

### Response

The organization object.

## 3.3 Create Organization

Create a new organization based on the provided organization details.

- **Route:** `POST /organizations`
- **Summary:** Create organization
- **Description:** Create a new organization based on the provided organization details.

### Request Body

A JSON object describing the organization details.

### Response

The created organization object.

## 3.4 Update Organization by ID

Update an existing organization by specifying its unique ID and providing updated organization details.

- **Route:** `PUT /organizations/{id}`
- **Summary:** Update organization by ID
- **Description:** Update an existing organization by specifying its unique ID and providing updated organization details.

### Path Parameters

- `id`: The unique ID of the organization to update.

### Request Body

A JSON object describing the updated organization details.

### Response

The updated organization object.

## 3.5 Delete Organization by ID

Delete an existing organization by specifying its unique ID.

- **Route:** `DELETE /organizations/{id}`
- **Summary:** Delete organization by ID
- **Description:** Delete an existing organization by specifying its unique ID.

### Path Parameters

- `id`: The unique ID of the organization to delete.

## 3.6 Get Users in Organization by Organization ID

Retrieve a list of users who are members of a specific organization, identified by the provided organization ID. The organization's members are returned with details such as their roles and permissions within the organization. The results can be paginated for large organizations to ensure efficient data retrieval.

- **Route:** `GET /organizations/{id}/users`
- **Summary:** Get users in organization by organization ID
- **Description:** Retrieve a list of users who are members of a specific organization, identified by the provided organization ID. The organization's members are returned with details such as their roles and permissions within the organization. The results can be paginated for large organizations to ensure efficient data retrieval.

### Path Parameters

- `id`: The unique ID of the organization to retrieve members for.

### Response

A list of user-organization relationship objects.

## 3.7 Create a User - Organization Association

Create a User - Organization association if the user has the right to add a user to the organization. Users can give the maximum role they have in the organization. The only required field is the `{user.id, organization.id, role.name}`. All the other fields will be ignored.

- **Route:** `POST /organizations/{id}/users`
- **Summary:** Create a User - Organization association
- **Description:** Create a User - Organization association, if the user has the right to add a user to the organization. Users can give the maximum role they have in the organization. The only required field is the `{user.id, organization.id, role.name}`. All the other fields will be ignored.

### Path Parameters

- `id`: The unique ID of the organization to associate the user with.

### Request Body

A JSON object describing the user-organization relationship details.

### Response

The created user-organization relationship object.

---

**Note:** Replace `<id>` with the actual organization ID when making API requests.

**Note:** Ensure proper authentication and authorization for these endpoints according to your application's security requirements.

# 4. Document Controller API Documentation

The Document Controller API provides endpoints for managing document-related operations.

## 4.1 Get Document by ID

Retrieve a document by its unique ID.

- **Route:** `GET /documents/{id}`
- **Summary:** Get document by ID
- **Description:** Retrieve a document by its unique ID.

### Path Parameters

- `id`: The unique ID of the document to retrieve.

### Response

The document instance.

## 4.2 Get All Documents

Retrieve a list of all documents based on the provided criteria.

- **Route:** `GET /documents`
- **Summary:** Get all documents
- **Description:** Retrieve a list of all documents based on the provided criteria.

### Request Parameters

- `criteria` (optional): Document search criteria.
- `pageable` (optional): Pagination information.

### Response

A paginated list of document objects.

## 4.3 Get Document Sections by Project ID

Fetch a list of document sections associated with a particular project based on the provided project ID. Document sections provide structured content within a project, such as chapters, sections, or segments.

- **Route:** `GET /documents/sections/projects/{id}`
- **Summary:** Get document sections by project ID
- **Description:** Fetch a list of document sections associated with a particular project based on the provided project ID.

### Path Parameters

- `id`: The unique ID of the project to retrieve document sections for.

### Response

A list of document sections.

## 4.4 Create a New Document

Create a new document based on the provided document details.

- **Route:** `POST /documents`
- **Summary:** Create a new document
- **Description:** Create a new document based on the provided document details.

### Request Body

A JSON object describing the document details.

### Response

The created document instance.

## 4.5 Update Document by ID

Update an existing document by specifying its unique ID and providing updated document details.

- **Route:** `PUT /documents/{id}`
- **Summary:** Update document by ID
- **Description:** Update an existing document by specifying its unique ID and providing updated document details.

### Path Parameters

- `id`: The unique ID of the document to update.

### Request Body

A JSON object describing the updated document details.

### Response

The updated document instance.

## 4.6 Delete Document by ID

Delete an existing document by specifying its unique ID.

- **Route:** `DELETE /documents/{id}`
- **Summary:** Delete document by ID
- **Description:** Delete an existing document by specifying its unique ID.

### Path Parameters

- `id`: The unique ID of the document to delete.

## 4.7 Upload Documents

Upload one or more documents to the system. The allowed file extensions are defined in the application properties. The uploaded files are associated with a specific organization and project.

- **Route:** `POST /documents/upload`
- **Summary:** Upload documents
- **Description:** Upload one or more documents to the system. The allowed file extensions are defined in the application properties. The uploaded files are associated with a specific organization and project.

### Request Parameters

- `file`: List of files to upload.
- `organizationId`: The unique ID of the organization to associate the uploaded files with.
- `projectId`: The unique ID of the project to associate the uploaded files with.

### Response

A success message indicating that the files were uploaded successfully.

---

**Note:** Replace `<id>` with the actual document or project ID when making API requests.

**Note:** Ensure proper authentication and authorization for these endpoints according to your application's security requirements.


# 5. Embeddings Controller API Documentation

The Embeddings Controller API provides endpoints for managing text embeddings and semantic search operations.

## 5.1 Get Embeddings

Retrieve embeddings for a given text input using an AI model. This endpoint accepts a BotRequest containing the text input and returns an Ada2Response containing the embeddings for the input text. Additionally, it stores the embeddings in the database as an Embedding entity with a unique ID.

- **Route:** `POST /embeddings`
- **Summary:** Get embeddings
- **Description:** Retrieve embeddings for a given text input using an AI model.

### Request Body

A JSON object (BotRequest) containing the text input.

### Response

An Ada2Response containing embeddings for the input text.

## 5.2 Get Section Embedding

Retrieve the embedding for a specific section in a project based on the provided section ID and project ID. This endpoint calculates and returns the embedding of the text content within the specified section. It also associates the calculated embedding with the section in the database for further analysis.

- **Route:** `POST /embeddings/sections/{sectionId}`
- **Summary:** Get section embedding
- **Description:** Retrieve the embedding for a specific section in a project based on the provided section ID and project ID.

### Path Parameters

- `sectionId`: The unique ID of the section.
- `projectId`: The unique ID of the project.

### Response

The calculated embedding for the specified section.

## 5.3 Get Project Embeddings

Retrieve embeddings for all sections in a project based on the provided project ID. This endpoint calculates and returns embeddings for all sections within the specified project. It performs the embedding calculation for each section and associates the results with the respective sections.

- **Route:** `POST /embeddings/projects/{projectId}`
- **Summary:** Get project embeddings
- **Description:** Retrieve embeddings for all sections in a project based on the provided project ID.

### Path Parameters

- `projectId`: The unique ID of the project.

### Response

A list of embeddings for all sections within the project.

## 5.4 Semantic Search for Closer Sections

Search for sections within a project that are semantically closer to a given message. This endpoint calculates the embedding for the input message and retrieves sections from the specified project that have similar semantic representations.

- **Route:** `POST /messages/semantic-search`
- **Summary:** Semantic search for closer sections
- **Description:** Search for sections within a project that are semantically closer to a given message.

### Request Body

A JSON object (Message) representing the input message.

### Request Parameters

- `projectId`: The unique ID of the project.
- `pageable` (optional): Pagination information.

### Response

A list of DocumentInstanceSection objects representing sections that are semantically closer to the input message.

## 5.5 Semantic Completion of Message

Find a message within a project that semantically completes the given input message. This endpoint calculates the embedding for the input message and searches for a complementary message in the context of the provided project.

- **Route:** `POST /messages/semantic-completion`
- **Summary:** Semantic completion of message
- **Description:** Find a message within a project that semantically completes the given input message.

### Request Body

A JSON object (Message) representing the input message.

### Request Parameters

- `projectId`: The unique ID of the project.
- `pageable` (optional): Pagination information.

### Response

A CompletionMessageDTO containing a complementary message and section ID.

---

**Note:** Replace `<sectionId>` and `<projectId>` with the actual section and project IDs when making API requests.

**Note:** Ensure proper authentication and authorization for these endpoints according to your application's security requirements.


