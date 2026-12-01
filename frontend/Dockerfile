# Stage 1: Build Quasar SPA
FROM node:24-alpine AS builder

WORKDIR /app

# Copy source code และ package files ทั้งหมด
COPY . .

# Install dependencies ทั้งหมดพร้อม vite ในครั้งเดียว
RUN npm install --legacy-peer-deps --ignore-scripts && \
    npm install vite --save-dev --legacy-peer-deps --ignore-scripts && \
    npx quasar prepare

# Build Quasar (สำหรับ SPA)
RUN npm run build

# Stage 2: Production (Nginx serve static files)
FROM nginx:1.27-alpine

# Copy build artifacts จาก stage 1
COPY --from=builder /app/dist/spa /usr/share/nginx/html

# Expose port
EXPOSE 80

# Run Nginx
CMD ["nginx", "-g", "daemon off;"]
