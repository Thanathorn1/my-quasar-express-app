<template>
  <q-page padding>
    <div class="text-h4 q-mb-md">
      Version Control + Docker Demo (Quasar)
    </div>

    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Git Workflow (ตัวอย่างขั้นตอนทำงาน)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(step, index) in gitSteps" :key="index">
            <q-item-section avatar>
              <q-badge>{{ index + 1 }}</q-badge>
            </q-item-section>
            <q-item-section>
              <q-item-label>{{ step.title }}</q-item-label>
              <q-item-label caption>{{ step.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Docker Concepts (สรุปสั้น ๆ)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(item, index) in dockerItems" :key="index">
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">ข้อมูลจาก Express API</div>

        <q-spinner v-if="loading" color="primary" size="2em" aria-label="กำลังโหลด" />
        <q-banner v-else-if="apiError" class="bg-red-1 text-red-9" role="alert">
          {{ apiError }}
        </q-banner>
        <q-list v-else-if="apiData" bordered separator class="q-mt-sm">
          <q-item v-for="(item, key) in apiData" :key="key">
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>

        <q-btn
          class="q-mt-md"
          color="primary"
          label="โหลดข้อมูลใหม่"
          :disable="loading"
          @click="fetchData"
        />
      </q-card-section>
    </q-card>

    <q-card>
      <q-card-section>
        <div class="text-h6">Docker Quick Reference</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="item in dockerCommands" :key="item.command">
            <q-item-section>
              <q-item-label><code>{{ item.command }}</code></q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import axios from 'axios'

const gitSteps = [
  {
    title: 'แก้โค้ด Quasar ใน src/',
    detail: 'เพิ่มหน้า / component ใหม่ เช่น IndexPage.vue, Layout ต่าง ๆ',
  },
  {
    title: 'ตรวจสอบสถานะไฟล์',
    detail: 'ใช้คำสั่ง `git status` ดูว่าไฟล์ไหนเปลี่ยนแปลงบ้าง',
  },
  {
    title: 'เพิ่มไฟล์เข้า staging',
    detail: 'จากรากโปรเจกต์ ใช้ `git add frontend/src/pages/IndexPage.vue`',
  },
  {
    title: 'สร้าง commit พร้อมข้อความแบบ Conventional Commits',
    detail: 'เช่น `feat: add Git workflow demo page`',
  },
  {
    title: 'push ขึ้น GitHub',
    detail: 'ใช้ `git push -u origin feature/quasar-demo` แล้วเปิด Pull Request',
  },
]

const dockerItems = [
  {
    title: 'Image',
    detail: 'แม่พิมพ์ของ container สร้างจาก Dockerfile เช่น image ที่รวม Quasar SPA กับ Nginx',
  },
  {
    title: 'Container',
    detail: 'อินสแตนซ์ของ image ที่กำลังรัน เช่น container ที่รัน Nginx เสิร์ฟไฟล์ของ Quasar',
  },
  {
    title: 'Volume',
    detail: 'ใช้เก็บข้อมูลถาวรแยกจากวงจรชีวิตของ container เช่น log หรือไฟล์อัปโหลดของ backend',
  },
  {
    title: 'Network',
    detail: 'เชื่อม container และบริการใน Docker ให้ติดต่อกันได้ เช่น Nginx ส่งต่อคำขอไปยัง Express',
  },
]

const dockerCommands = [
  {
    command: 'docker build -t my-quasar-frontend:latest -f frontend/Dockerfile ./frontend',
    detail: 'ใช้สร้าง image ใหม่หลังแก้โค้ดหรือ Dockerfile โดยรันจากรากโปรเจกต์',
  },
  {
    command: 'docker run -d --name my-quasar-frontend-container -p 8080:80 my-quasar-frontend:latest',
    detail: 'ใช้เริ่ม container จาก image และเปิดหน้าเว็บผ่านพอร์ต 8080 บนเครื่อง',
  },
  {
    command: 'docker ps --filter name=my-quasar-frontend-container',
    detail: 'ใช้ตรวจว่า container กำลังทำงานอยู่หรือไม่',
  },
  {
    command: 'docker compose config',
    detail: 'ใช้ตรวจ syntax และการตั้งค่า Compose ก่อนเริ่มบริการ',
  },
  {
    command: 'docker compose up -d --build',
    detail: 'ใช้ build image และเริ่มทุกบริการที่ประกาศไว้ใน Compose',
  },
  {
    command: 'docker compose logs -f api',
    detail: 'ใช้ติดตาม log ของบริการ api ขณะตรวจสอบปัญหา',
  },
  {
    command: 'docker compose stop api',
    detail: 'ใช้หยุดเฉพาะบริการ api โดยไม่เอา container ออก',
  },
]

const apiData = ref(null)
const loading = ref(false)
const apiError = ref('')

async function fetchData() {
  loading.value = true
  apiError.value = ''

  try {
    const { data } = await axios.get('/api/demo', { timeout: 5000 })
    apiData.value = data
  } catch {
    apiError.value = 'โหลดข้อมูลจาก Express API ไม่สำเร็จ ลองกดโหลดข้อมูลใหม่'
  } finally {
    loading.value = false
  }
}

onMounted(fetchData)
</script>
