## Blog Posts

Nexus provides an endpoint for your site's blog posts.

### Create a Blog Post
- **POST** `/blog`
- **Body**:
  ```json
  {
    "title": "Your Blog Post Title",
    "content": "Your blog post content goes here",
    "coverID": 123  // Optional: ID of the cover photo
  }
  ```
- **Response**: Returns the created blog post object

### Get All Blog Posts
- **GET** `/blog`
- **Query Parameters**:
    - `page` (optional): Page number for pagination (default: 1)
    - `pageSize` (optional): Number of items per page (default: 10)
- **Response**: Returns an array of blog post objects

### Get a Specific Blog Post
- **GET** `/blog/:id`
- **Response**: Returns the specified blog post object

### Update a Blog Post
- **PUT** `/blog/:id`
- **Body**:
  ```json
  {
    "title": "Updated Title",
    "content": "Updated content",
    "coverID": 456  // Optional: New cover photo ID
  }
  ```
- **Response**: Returns the updated blog post object

### Delete a Blog Post
- **DELETE** `/blog/:id`
- **Response**: Returns a success message

## Comments

Nexus provides an endpoint for comments, as well as full implementation of a comment system for the backend.

### Add a Comment
- **POST** `/comments`
- **Body**:
  ```json
  {
    "content": "Your comment here",
    "blogPostID": 123,  // ID of the blog post (use either blogPostID or postID)
    "postID": 456       // ID of the regular post
  }
  ```
- **Response**: Returns the created comment object

### Get Comments
- **GET** `/comments`
- **Query Parameters**:
    - `blogPostID` or `postID`: ID of the blog post or regular post
- **Response**: Returns an array of comment objects

### Update a Comment
- **PUT** `/comments/:id`
- **Body**:
  ```json
  {
    "content": "Updated comment content"
  }
  ```
- **Response**: Returns the updated comment object

### Delete a Comment
- **DELETE** `/comments/:id`
- **Response**: Returns a success message

## File Management

Nexus provides a File Management System-like backend that is heavily inspired by StrapiCMS v4's Media Library. That being said, the RESTful API endpoints aren't alike.

### Upload a File
- **POST** `/files`
- **Form Data**:
    - `file`: The file to upload
    - `path` (optional): The directory path to store the file (default: root directory)
    - `isDirectory` (optional): Set to "true" if creating a directory (default: "false")
- **Response**: Returns the file object

### List Files
- **GET** `/files`
- **Query Parameters**:
    - `path` (optional): The directory path to list files from (default: root directory)
- **Response**: Returns an array of file objects in the specified directory

### Get File or Directory Contents
- **GET** `/files/*path`
- **Response**:
    - If path is a file: Returns the file object
    - If path is a directory: Returns an array of file objects in the directory

### Update File Metadata
- **PUT** `/files/:id`
- **Body**:
  ```json
  {
    "name": "Updated file name"
  }
  ```
- **Response**: Returns the updated file object

### Delete a File
- **DELETE** `/files/:id`
- **Response**: Returns a success message

### Create a Directory
- **POST** `/directories`
- **Body**:
  ```json
  {
    "name": "New Directory Name",
    "path": "/parent/directory/path"
  }
  ```
- **Response**: Returns the created directory object

## Albums

### Create an Album
- **POST** `/albums`
- **Body**:
  ```json
  {
    "name": "My New Album"
  }
  ```
- **Response**: Returns the created album object

### Get All Albums
- **GET** `/albums`
- **Query Parameters**:
  - `page` (optional): Page number for pagination (default: 1)
  - `pageSize` (optional): Number of items per page (default: 10)
- **Response**: Returns an array of album objects

### Get a Specific Album
- **GET** `/albums/:id`
- **Response**: Returns the specified album object with associated photos

### Update an Album
- **PUT** `/albums/:id`
- **Body**:
  ```json
  {
    "name": "Updated Album Name"
  }
  ```
- **Response**: Returns the updated album object

### Delete an Album
- **DELETE** `/albums/:id`
- **Response**: Returns a success message

### Add a Photo to an Album
- **POST** `/albums/:id/photos`
- **Body**:
  ```json
  {
    "photoID": 123
  }
  ```
- **Response**: Returns a success message

### Remove a Photo from an Album
- **DELETE** `/albums/:id/photos/:photoID`
- **Response**: Returns a success message

## Photo Management

Nexus provides a unique endpoint and type for managing photos that can be used for albums.

### Create a Photo
- **POST** `/photos`
- **Body**:
  ```json
  {
    "title": "Photo Title",
    "description": "Photo description",
    "fileID": 123,  // ID of the associated file
    "width": 1920,
    "height": 1080
  }
  ```
- **Response**: Returns the created photo object

### Get All Photos
- **GET** `/photos`
- **Query Parameters**:
    - `page` (optional): Page number for pagination (default: 1)
    - `pageSize` (optional): Number of items per page (default: 10)
- **Response**: Returns an array of photo objects

### Get a Specific Photo
- **GET** `/photos/:id`
- **Response**: Returns the specified photo object

### Update a Photo
- **PUT** `/photos/:id`
- **Body**:
  ```json
  {
    "title": "Updated Title",
    "description": "Updated description",
    "fileID": 456,  // Optional: New associated file ID
    "width": 3840,
    "height": 2160
  }
  ```
- **Response**: Returns the updated photo object

### Delete a Photo
- **DELETE** `/photos/:id`
- **Response**: Returns a success message

## Error Handling

All endpoints will return appropriate HTTP status codes:

- 200: Successful operation
- 201: Successful creation
- 400: Bad request (e.g., invalid input)
- 404: Resource not found
- 500: Internal server error

Error responses will include a JSON object with an "error" field describing the issue.

## Rate Limiting

[Note: Add rate limiting details here when implemented]