# =============================
# Stage 1: Build the React (Vite) app
# =============================
FROM node:18 AS build
WORKDIR /app

# Copy dependency files first (better caching)
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy all project files
COPY . .

# Build the Vite project (output will be in /app/dist)
RUN npm run build

# =============================
# Stage 2: Serve built files with Nginx
# =============================
FROM nginx:stable-alpine
# Remove default nginx website
RUN rm -rf /usr/share/nginx/html/*

# Copy built app from previous stage
COPY --from=build /app/dist /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
