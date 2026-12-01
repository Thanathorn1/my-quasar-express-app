# Stage 1: Build (ถ้ามี TypeScript หรือ build step)
FROM node:20-alpine AS builder
WORKDIR /app

# ติดตั้ง dependency โดยใช้ไฟล์ package*
COPY package*.json ./
RUN npm ci --omit=dev

# copy โค้ดทั้งหมดเข้าไป
COPY . .
# RUN npm run build

# Stage 2: Production
FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production

# สร้าง user เพื่อความปลอดภัย (ไม่รันด้วย root)
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

# Copy เฉพาะที่จำเป็นจาก builder
COPY --from=builder --chown=nextjs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nextjs:nodejs /app/package*.json ./
COPY --from=builder --chown=nextjs:nodejs /app/src ./src

# สลับไปใช้ user ที่ไม่ใช่ root
USER nextjs
EXPOSE 3000

# Health check เพื่อตรวจสอบว่าแอปยังทำงานอยู่ (ต้องมีไฟล์ healthcheck.js ในโปรเจกต์ด้วย)
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD ["node", "healthcheck.js"]

# หรือ "dist/index.js" ถ้า build แล้ว
CMD ["node", "src/index.js"]
