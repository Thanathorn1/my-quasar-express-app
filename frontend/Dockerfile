# Stage 1: Build Quasar SPA
FROM node:24-alpine AS builder

WORKDIR /app

# Copy source code, package files และ Quasar config สำหรับ postinstall
COPY . .

# Install dependencies ตาม lockfile และเตรียม Quasar ผ่าน postinstall
RUN npm ci

# Build Quasar (สำหรับ SPA)
RUN npm run build

# Stage 2: Production (Nginx serve static files)
FROM nginx:1.27-alpine

# Copy build artifacts จาก stage 1
COPY --from=builder /app/dist/spa/ /usr/share/nginx/html

# Expose port
EXPOSE 80

# Run Nginx
CMD ["nginx", "-g", "daemon off;"]
