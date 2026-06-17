# official Ubuntu as a parent image
FROM ubuntu:20.04

FROM python:3.9-slim-bullseye

# non-interactive mode for apt-get
ENV DEBIAN_FRONTEND=noninteractive

# Update the package repository and install prerequisites
RUN apt-get update && \
    apt-get install -y software-properties-common curl gnupg && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Install Node.js 20
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install -y nodejs && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Verify installations
RUN python --version && node --version && npm --version

# Set the working directory
WORKDIR /app

COPY server/* ./

# Install dependencies
RUN npm install

# Copy the rest of project files into this image
COPY . .

RUN chmod +x /app/server/entrypoint.sh

# Expose application port
EXPOSE 26543

# CMD npm start
CMD ["/app/server/entrypoint.sh"]