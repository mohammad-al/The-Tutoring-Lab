
# Get existing image
FROM python:3.14

WORKDIR /app

# COPY <src on local> <dst on docker>. So, below copies /app into /app on docker
COPY /app .

# fastapi dev main.py

# Expose port 8000 on docker container so that can bind it to port on local machine
EXPOSE 8000

# Run fastapi application
CMD ["fastapi", "dev", "app/main.py", "--port", "8000"]
