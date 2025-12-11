# Use the Default Linux Universal dev container image
FROM mcr.microsoft.com/devcontainers/universal:2

# Install Vue CLI globally (Vue.js tooling for frontend)
RUN npm install -g @vue/cli@5

# Install Flask (Python backend framework)
RUN pip3 install --no-cache-dir flask

# Default work directory inside the container
WORKDIR /workspaces
