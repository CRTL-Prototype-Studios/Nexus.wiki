## Deployment

You can clone this GitHub repository and build the Docker Image yourself. After building the image, you can deploy your instance of Nexus with the following Environment Variables:

```dotenv
DB_HOST=nexus.example.com
DB_USER=exampleuser
DB_PASSWORD=examplepassword
DB_NAME=example
DB_PORT=114514
MINIO_ENDPOINT=0.0.0.1:114514
MINIO_ACCESS_KEY=your-minio-access-key
MINIO_SECRET_KEY=your-minio-secret-key

# This option will forcefully migrate the schema to your database everytime you start this Go server.
ENFORCE_SCHEMA_MIGRATION=true
```