# ขั้นตอนการติดตั้ง nvm สำหรับ Manage Version ของ NodeJS บนเครื่อง

**เปิด Power Shell ด้วย Administrator เท่านั้น**

## ติดตั้ง nvm
```PowerShell
winget install --id CoreyButler.NVMforWindows --exact --accept-source-agreements --accept-package-agreements
```

**เปิดปิด PowerShell เพื่อตรวจสอบ Version ของ nvm**
```PowerShell
nvm --version
```
**ตัวอย่าง**
```PowerShell
1.2.2
```

## ติดตั้ง NodeJS Version 24 LTS
```PowerShell
nvm install 24.17.0
```

## เปิดใช้งาน NodeJS Version 24 LTS
```PowerShell
nvm use 24.17.0
```

## Check NodeJS ว่ามี Version อะไรบ้างที่ติดตั้งอยู่ใน nvm
```PowerShell
nvm list
```

## เปิดใช้งาน pnpm
```PowerShell
corepack enable
```

จากนั้นเปิดใช้งาน pnpm รุ่นล่าสุดของสาย 10 เพื่อให้ตรงกับโปรเจกต์ที่สร้างไว้ก่อนหน้านี้:
```PowerShell
corepack prepare pnpm@latest-10 --activate
```

ตรวจสอบ:
```PowerShell
pnpm -v
```

## วิธี Lock Version ให้ Project

**เข้าไปที่ Project และ Run คำสั่งด้านล่าง**
```bash
corepack use pnpm@10.34.5
```

**กำหนด NodeJS ของ Local และ Vercel**
```bash
pnpm pkg set engines.node="24.x"
```
