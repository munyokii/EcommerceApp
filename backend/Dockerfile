# Use an official lightweight Python image
FROM python:3.12-slim

# Set environment variables
# 1. Prevents Python from writing .pyc files to disk
ENV PYTHONDONTWRITEBYTECODE=1
# 2. Ensures Python output is logged directly to the terminal without buffering
ENV PYTHONUNBUFFERED=1

# Set the working directory inside the container
WORKDIR /app

# Install system dependencies (useful if you add packages like Pillow for images later)
RUN apt-get update \
    && apt-get install -y --no-install-recommends gcc libpq-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt /app/
RUN pip install --upgrade pip \
    && pip install -r requirements.txt

# Copy the rest of the Django project code into the container
COPY . /app/