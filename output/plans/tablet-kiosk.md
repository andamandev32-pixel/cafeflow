# แผน: เพิ่มชนิดเครื่อง "แท็บเล็ตตั้งโต๊ะ" คู่กับคีออสก์ตั้งพื้น (เลือกรายเครื่อง)

## Context
ตอนนี้คีออสก์ออกแบบไว้สำหรับจอสัมผัสตั้งพื้น 21–32" Full HD เท่านั้น
- หน่วยขนาด `--u0` อิงความกว้างเวที (`cqi`) และถูกจำกัดขั้นต่ำไว้ที่ 7px ([cf-kiosk.css:44](../../app/css/cf-kiosk.css#L44))
- แนวตั้งถูกล็อกที่สัดส่วน 9:16 ([cf-kiosk.css:51](../../app/css/cf-kiosk.css#L51))
- ค่าแนวจอ ขนาด และกรอบเป็นค่ารวมทั้งร้าน (`CF_KIOSK_DEFAULTS` ใน [shared/cf-consts.js:102](../../shared/cf-consts.js#L102))

ผลคือบนแท็บเล็ตปุ่มจะเล็กกว่าขนาดที่กดสะดวก และบน iPad มีแถบดำสองข้าง

ผู้ใช้อยากให้ร้านใช้แท็บเล็ต Android หรือ iPad ตั้งโต๊ะแทนคีออสก์ได้ โดย:
- **ระบบรองรับทั้งสองแบบ และเลือกได้รายเครื่อง** ร้านเดียวกันใช้ปนกันได้
- **แท็บเล็ตใช้แนวนอนเป็นค่าเริ่มต้น** และเปลี่ยนเป็นแนวตั้งได้

สิ่งที่มีอยู่แล้วและใช้ต่อได้:
- เลย์เอาต์แนวนอน (หมวดซ้าย กริดกลาง ตะกร้าขวา) ([cf-kiosk-core.js:278-288](../../app/js/cf-kiosk-core.js#L278-L288), [cf-kiosk.css:233](../../app/css/cf-kiosk.css#L233))
- ระบบจับคู่อุปกรณ์ ([api/src/routes/devices.js](../../api/src/routes/devices.js))
- endpoint heartbeat ([server.js:137](../../api/src/server.js#L137))
- งานพิมพ์ QR และ OCR อยู่บนเซิร์ฟเวอร์ทั้งหมด จึงไม่ต้องแตะ

## ลำดับการตัดสินค่าหน้าจอ (ใช้ทั้งโหมด api และ local)
`?form=` / `?o=` ใน URL (ชั่วคราว) → ค่าของเครื่องนั้น (device) → ค่าเริ่มต้นตามชนิดเครื่อง

- **STANDEE:** ใช้ค่ารวมของร้านเหมือนเดิม (`kioskOrientation`, `kioskScale`, `kioskFrame`) เครื่องเดิมทั้งหมดจึงไม่เปลี่ยน
- **TABLET:** ใช้แนวนอน, scale ตามพรีเซ็ตแท็บเล็ต และไม่มีกรอบเสมอ

---

## 1. ฐานข้อมูลและ API
- **migration ใหม่ `db/migrations/003_device_form_factor.sql`** (ใช้รูปแบบ `ADD COLUMN IF NOT EXISTS` แบบเดียวกับ [002_device_pairing.sql](../../db/migrations/002_device_pairing.sql))
  ```sql
  ALTER TABLE device
    ADD COLUMN IF NOT EXISTS form_factor text NOT NULL DEFAULT 'STANDEE'
        CHECK (form_factor IN ('STANDEE','TABLET')),
    ADD COLUMN IF NOT EXISTS kiosk_orientation text CHECK (kiosk_orientation IN ('PORTRAIT','LANDSCAPE')),
    ADD COLUMN IF NOT EXISTS kiosk_scale numeric(4,2) CHECK (kiosk_scale BETWEEN 0.6 AND 2);
  ```
  ค่า NULL หมายถึงใช้ค่าเริ่มต้นตามชนิดเครื่อง
- **[api/src/serialize/snapshot.js](../../api/src/serialize/snapshot.js) `toDevice()`** เพิ่มฟิลด์ `formFactor`, `orientation`, `scale` คีออสก์ได้ snapshot อยู่แล้ว เพราะ KIOSK อยู่ใน `NEEDS_SNAPSHOT` ([server.js](../../api/src/server.js))
- **[api/src/routes/devices.js](../../api/src/routes/devices.js)**
  - `GET /api/devices/me` และ `POST /api/devices/pair` ส่ง `formFactor`, `orientation`, `scale` กลับมาด้วย
  - เพิ่ม `PATCH /api/devices/:id`
    - สิทธิ์ `MENU_EDIT` (ระดับผู้จัดการ เหมือน pair-code) แก้ได้เฉพาะ `kind = 'KIOSK'`
    - ตรวจค่าให้อยู่ในชุดที่อนุญาต
    - บันทึก audit `DEVICE_UPDATE` และ `publish({ entity:'devices', op:'update' })` ให้เครื่องที่เปิดอยู่ปรับตามทันทีโดยไม่ต้องรีเฟรช
- **[api/src/db/seed.js](../../api/src/db/seed.js)** เพิ่มเครื่องตัวอย่าง `KIOSK-T1` ชื่อ "แท็บเล็ตเคาน์เตอร์" ชนิด TABLET
- **test ใน `api/test/`** สำหรับ PATCH: สิทธิ์ ค่าผิดถูกปฏิเสธ แก้เครื่องที่ไม่ใช่ KIOSK ไม่ได้

## 2. ค่าคงที่ร่วม — [shared/cf-consts.js](../../shared/cf-consts.js)
- `CF_KIOSK_FORMS` = รายการ STANDEE "คีออสก์ตั้งพื้น 21–32 นิ้ว" และ TABLET "แท็บเล็ตตั้งโต๊ะ 8–13 นิ้ว" (label เป็นไทย สำหรับหน้าหลังบ้าน)
- `CF_TABLET_SIZES` = พรีเซ็ต `8–9"`, `10–11"`, `12–13"` พร้อมค่า scale เริ่มต้น 1.1 / 1.0 / 0.95 ค่าจริงต้องปรับกับเครื่องจริงในขั้นทดสอบ
- `CF_KIOSK_PROFILE(settings, device, urlParams)` ฟังก์ชันเดียวที่คืน `{ form, orientation, scale, frame }` ตามลำดับข้างบน
  - เป็นตรรกะบริสุทธิ์ จึงใช้ได้ทั้งหลังบ้าน คีออสก์ และไฟล์ dist
  - export ผ่าน UMD เหมือนค่าคงที่ตัวอื่น และเพิ่มชื่อในคอมเมนต์รายการ export ของ [cf-data.js:16](../../app/js/cf-data.js#L16)
- ข้อมูลเดโมใน [app/js/cf-data.js:43-45](../../app/js/cf-data.js#L43-L45) เพิ่มเครื่อง `KIOSK-T1` ที่มี `formFactor: 'TABLET'`

## 3. คีออสก์ — [app/js/cf-kiosk-core.js](../../app/js/cf-kiosk-core.js)
- **`applyOrientation()`** ([:59-72](../../app/js/cf-kiosk-core.js#L59-L72))
  - เปลี่ยนไปเรียก `CF_KIOSK_PROFILE(this.cfg(), CFStore.byId('devices', this.state.deviceId), URLSearchParams)`
  - ตั้งคลาสบน body: `cfk-standee` / `cfk-tablet`, `cfk-portrait` / `cfk-landscape`, `cfk-frame`
  - ตั้ง `--scale` บน stage
  - `onRemote()` เรียกฟังก์ชันนี้อยู่แล้ว เมื่อผู้จัดการเปลี่ยนชนิดเครื่อง หน้าจอจึงสลับเองภายในไม่กี่วินาที
- **ส่วนที่ทำงานเฉพาะเมื่อเป็น `cfk-tablet`**
  - Wake Lock: `navigator.wakeLock?.request('screen')` ตอนบูต และขอใหม่ทุกครั้งที่ `visibilitychange` กลับมา `visible` ถ้าไม่รองรับหรือไม่ใช่ HTTPS ให้ข้ามไปเงียบ ๆ
  - หน้า QR เพิ่มข้อความ "กล้องอยู่ด้านบนจอ" พร้อมไอคอนลูกศรขึ้น เพราะกล้องแท็บเล็ตเล็กและหาไม่เจอง่ายกว่าเว็บแคมของคีออสก์ตั้งพื้น
- **ส่วนที่ใช้กับทุกชนิดเครื่อง** (ไม่มีผลเสียกับคีออสก์เดิม)
  - `camStart()` ([:964](../../app/js/cf-kiosk-core.js#L964)) เพิ่ม `facingMode: 'user'` ภาพพรีวิวกลับซ้าย-ขวาไว้แล้ว ซึ่งตรงกับกล้องที่หันหาลูกค้า
  - heartbeat ทุก 20 วินาทีด้วย `CFApi.heartbeat()` แบบเดียวกับ [page-display.js:67](../../app/js/page-display.js#L67)
    - ทำเฉพาะโหมด api
    - เรียกจาก [page-kiosk.js](../../app/js/page-kiosk.js) ไม่ใช่จาก core เพราะ core ถูกฝังในไฟล์ dist ที่ห้ามใช้ fetch
    - ตอนนี้คีออสก์ไม่ส่งสถานะเลย ถ้าแท็บเล็ตแบตหมดหรือหลุด Wi-Fi แดชบอร์ดจะไม่รู้
- **[page-kiosk.js](../../app/js/page-kiosk.js):** ไม่ต้องแก้ตรรกะจับคู่ เพราะ profile อ่านจาก CFStore แต่ให้ส่งค่าที่ได้จาก `/me` เข้า `boot()` เป็นค่าเริ่มต้นก่อน snapshot มาถึง จะได้ไม่เห็นหน้าจอกระพริบสลับเลย์เอาต์

## 4. CSS — [app/css/cf-kiosk.css](../../app/css/cf-kiosk.css)
- **เวทีเต็มจอ:** `body.cfk-tablet #cfkStage { width:100vw; height:100dvh }` ทั้งสองแนว ไม่ล็อกสัดส่วน 9:16 และไม่มีกรอบ
- **หน่วยขนาดของแท็บเล็ต:** แท็บเล็ตอยู่ใกล้ตาและมี CSS px ที่ขนาดจริงคงที่กว่า
  - แนวนอน: `--u0: clamp(7px, .72cqi, 12px)` → 1180px ได้ประมาณ 8.5px (ประมาณ 147×96 หน่วย) กริดสินค้าได้ 4 คอลัมน์ข้างหมวดและตะกร้า
  - แนวตั้ง: `--u0: clamp(7px, 1.04cqi, 12px)`
  - ค่าสุดท้ายต้องผ่านเกณฑ์ปุ่มเล็กสุดไม่ต่ำกว่า 44 CSS px (มาตรฐานแท็บเล็ต) และปุ่มหลักไม่ต่ำกว่า 56
- **แนวตั้งบนแท็บเล็ต (สัดส่วน 3:4):** ตรวจหน้าเมนู ตัวเลือกสินค้า ตะกร้า และ QR ว่าไม่ล้น เลย์เอาต์ปัจจุบันออกแบบให้หน้าจอสูงกว่านี้ ถ้าล้นให้เพิ่ม override เฉพาะ `body.cfk-tablet.cfk-portrait`
- **กันลูกค้ากดหลุด (ใช้กับทุกชนิดเครื่องที่ body.cf-kiosk):**
  - `touch-action: manipulation`
  - `-webkit-touch-callout: none`
  - `overscroll-behavior: none`
  - `#cfkStage img { -webkit-user-drag: none; pointer-events: none }`
  - เพิ่ม `contextmenu` → `preventDefault` ที่เวทีใน core
- ยังคงกติกาของไฟล์: ห้ามใช้ `@media (max-width)` และขนาดทุกอย่างเป็น `calc(var(--u) * N)`

## 5. หลังบ้าน — [app/js/page-dashboard.js](../../app/js/page-dashboard.js)
- **ตารางอุปกรณ์** (`openDevices`, [:102-141](../../app/js/page-dashboard.js#L102-L141))
  - แถวของ KIOSK แสดงชิปชนิดเครื่อง "ตั้งพื้น" หรือ "แท็บเล็ต" พร้อมไอคอน Lucide `monitor` / `tablet`
  - เพิ่มปุ่ม "ตั้งค่า" ข้างปุ่ม "จับคู่"
- **Drawer ใหม่ "ตั้งค่าเครื่อง <ชื่อ>":**
  - ชนิดเครื่อง: segbar ตั้งพื้น / แท็บเล็ตตั้งโต๊ะ
  - แนวจอ: ตามค่าร้าน / แนวตั้ง / แนวนอน (แท็บเล็ตตั้งต้นที่แนวนอน)
  - ขนาด: แสดงพรีเซ็ตตามชนิดเครื่อง ใช้ `CF_KIOSK_SIZES` หรือ `CF_TABLET_SIZES`
  - ปุ่ม "บันทึก" ในโหมด api เรียก `PATCH /api/devices/:id` ในโหมด local ใช้ `CFStore.mutate` แก้ device
  - ปุ่ม "เปิดดูตัวอย่าง" ลิงก์ไป `kiosk.html?device=<id>` เฉพาะโหมดเดโม
- **Drawer ตั้งค่าคีออสก์เดิม** ([:199-228](../../app/js/page-dashboard.js#L199-L228))
  - เปลี่ยนหัวข้อเป็น "ค่าเริ่มต้นของคีออสก์ตั้งพื้น"
  - เพิ่มหมายเหตุว่าแท็บเล็ตตั้งค่าแยกรายเครื่องที่ "อุปกรณ์ในเครือข่าย"

## 6. เต็มจอบนแท็บเล็ต (ให้ Add to Home Screen ใช้งานได้)
- **เพิ่ม `app/kiosk.webmanifest`**
  - `display: "fullscreen"`, `start_url: "/app/kiosk.html"`, `orientation: "any"`
  - `background_color: "#14171A"`, ไอคอนใช้ภาพที่มีใน `app/img/`
- **[app/kiosk.html](../../app/kiosk.html)** เพิ่ม `<link rel="manifest">`, `apple-mobile-web-app-capable`, `apple-mobile-web-app-status-bar-style=black-translucent` และ `theme-color`
- **ข้อควรรู้:** web app บนหน้าจอหลักของ iOS เก็บคุกกี้แยกจาก Safari จึงต้องจับคู่เครื่องจากในแอปที่เปิดจากหน้าจอหลัก ให้เขียนเรื่องนี้ไว้ใน SOP

## 7. HTTPS (จำเป็นต่อกล้องตรวจสลิปบนแท็บเล็ต)
- **ทำไมต้องมี:** iPad และ Android ไม่ยอมเปิดกล้องบน `http://<IP>:8080` ถ้าไม่มี HTTPS แท็บเล็ตยังใช้ได้ แต่จะตกไปใช้ปุ่ม "โอนแล้ว" ให้แคชเชียร์ตรวจแทน
- **[api/src/server.js](../../api/src/server.js):** ถ้ามี `CF_TLS_CERT` และ `CF_TLS_KEY` ใน env ให้สร้าง fastify ด้วย `https: { key, cert }` (อ่านไฟล์ด้วย fs)
- **คุกกี้:** เมื่อเปิด TLS ให้ตั้ง `CF_COOKIE_SECURE=1` โดยอัตโนมัติ ([devices.js:116](../../api/src/routes/devices.js#L116), [auth.js:85](../../api/src/routes/auth.js#L85))
- **เอกสาร:**
  - [ops/README.md](../../ops/README.md) เพิ่มหัวข้อ "เปิด HTTPS ในร้าน" ออกใบรับรองด้วย mkcert สำหรับ IP หรือชื่อเครื่องของ mini PC แล้วลงใบ root ในแท็บเล็ต (iPad: Profile → Certificate Trust Settings · Android: Install certificate)
  - [app/README.md:195-197](../../app/README.md#L195-L197) แก้ให้ชี้ไปหัวข้อนี้

## 8. เอกสารและ build
- **SOP ตั้งเครื่องแท็บเล็ต** ใน [ops/README.md](../../ops/README.md)
  - iPad: Guided Access + ปิด Auto-Lock · Android: Screen pinning หรือ Fully Kiosk Browser
  - อนุญาตกล้องให้โดเมนร้าน
  - ห้าม Private Browsing และห้ามล้างข้อมูลเบราว์เซอร์
  - เสียบสายชาร์จตลอด
  - เวอร์ชันขั้นต่ำ iPadOS 16 หรือ Chrome 105
- **[app/README.md](../../app/README.md) และคอมเมนต์หัวไฟล์** [cf-kiosk.css:1-6](../../app/css/cf-kiosk.css#L1-L6) / [cf-kiosk-core.js:4](../../app/js/cf-kiosk-core.js#L4) เพิ่มว่ารองรับแท็บเล็ต 8–13 นิ้วด้วย
- **สร้างไฟล์ dist ใหม่:** `python tools/build_kiosk_artifact.py` แล้วตรวจด้วย `--check` ไฟล์ dist จะรองรับ `?form=tablet` ไปด้วยโดยไม่ต้องแก้สคริปต์ ถ้า shared/ ถูกต่อเข้าไปแล้ว

---

## Verification
1. `cd api && npm run migrate && npm test` ทั้ง test เดิมและ test PATCH ใหม่ต้องผ่าน
2. **โหมดเดโม** (`python -m http.server 8777`) ใช้ Playwright เปิด `kiosk.html?device=KIOSK-T1` ที่ขนาด:
   - 1180×820 (iPad Air แนวนอน)
   - 1280×800 (Android 10" แนวนอน)
   - 1024×768 (iPad 9th gen)
   - 820×1180 (iPad แนวตั้ง)

   ทุกขนาดต้องเต็มจอ ไม่มีแถบดำหรือกรอบ และไม่มีส่วนไหนล้น วัดด้วย `getBoundingClientRect` ว่าปุ่มเล็กสุดไม่ต่ำกว่า 44px และปุ่มหลักไม่ต่ำกว่า 56px

   ถ่ายภาพหน้าจอทุกขั้น: หน้าแรก → เลือกทานที่ร้าน/กลับบ้าน → เมนู → ตัวเลือกสินค้า → ตะกร้า → ชำระเงิน → QR → หน้าจบ
3. **เครื่องตั้งพื้นเดิม:** เปิด `kiosk.html?device=KIOSK-01` ที่ 1080×1920 และ 1920×1080 แล้วเทียบภาพกับก่อนแก้ ต้องเหมือนเดิม
4. **สลับชนิดเครื่องสด:** เปิดคีออสก์ค้างไว้ แล้วเปลี่ยนชนิดเครื่องจากหลังบ้าน คีออสก์ต้องสลับเลย์เอาต์เองภายในไม่กี่วินาที
5. **โหมด api:** จับคู่ `KIOSK-T1` แล้ว `/api/devices/me` ต้องคืน `formFactor: 'TABLET'` และแดชบอร์ดต้องเห็นเครื่องเป็น "ออนไลน์" จาก heartbeat
6. **เครื่องจริง** (หลังเปิด HTTPS): สั่งออเดอร์ → จ่าย QR → กล้องหน้าเปิด → ยกสลิป → อ่านผ่าน ทำซ้ำ 3 ออเดอร์ติดกันเพื่อดูว่าไม่ถามสิทธิ์ซ้ำ

   ทดสอบด้วยว่าแตะสองครั้ง กดค้างที่รูป และดึงหน้าลงแล้วไม่มีอะไรหลุด และทิ้งไว้ 30 นาทีจอต้องไม่ดับ

   ปรับค่า `CF_TABLET_SIZES` และค่าสัมประสิทธิ์ `cqi` ตามที่วัดได้จริง
