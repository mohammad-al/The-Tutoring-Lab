
# Get existing image
FROM python:3.14

WORKDIR /app

COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt

# COPY <src on local> <dst on docker>. So, below copies /app into /app on docker
COPY ./app ./


# Expose port 8000 on docker container so that can bind it to port on local machine
EXPOSE 8000

# Run fastapi application
CMD ["fastapi", "dev", "./main.py", "--host", "0.0.0.0", "--port", "8000"]
