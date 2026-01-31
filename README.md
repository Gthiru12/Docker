## Docker Demo Application

### Steps Performed
1. Installed Docker and verified setup
2. Created a static HTML application
3. Wrote Dockerfile using nginx base image
4. Built Docker image
5. Ran container and exposed port
6. Checked logs and container status
7. Cleaned up containers and images

### Dockerfile Structure
- FROM nginx
- COPY application files
- EXPOSE port 80
- CMD to start nginx

### Outcome
Application successfully ran inside Docker container.

