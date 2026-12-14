# Rooftop Stadium – 3D Digital Twin Viewport (Week 03)

เว็บ 3D Digital Twin ของสนามฟุตบอลบนดาดฟ้าอาคาร (ต่อยอดจากโมเดล Week 02) เขียนด้วย **Three.js r170** เป็นไฟล์ `index.html` ไฟล์เดียว โหลดโมเดลจาก `models/stadium.glb`

A single-file Three.js viewer that loads the Week 02 rooftop stadium as a `.glb` and turns it into an interactive digital twin.

**Live demo:** https://arsu-maehae.github.io/3D-Model/week03-digital-twin/

**Repo:** https://github.com/arsu-maehae/3D-Model/tree/main/week03-digital-twin

---

## โครงสร้างไฟล์ / Files

```
index.html            ← Digital Twin viewer (Three.js, ES modules ผ่าน import map)
models/stadium.glb    ← โมเดลสนาม (1.9 MB, 14 ชิ้นส่วน, หน่วยเป็นเมตร)
tools/export-glb.html ← สคริปต์ที่ใช้สร้าง stadium.glb ด้วย GLTFExporter (จากฉาก Week 02)
README.md
```

ชิ้นส่วนใน `.glb` (ตั้งชื่อ node ไว้ให้ raycast และโฟกัสได้ทีละชิ้น):
`Podium`, `Ramp`, `RoofDeck`, `Track`, `Pitch`, `Grandstand`, `Goal_West`, `Goal_East`, `Canopy`, `Floodlight_NW/NE/SW/SE`, `AccessGate`
ข้อมูลเสริม (type, label, tagAnchor ฯลฯ) เก็บไว้ใน glTF `extras` แล้ว GLTFLoader อ่านเข้า `userData`

---

## สรุปการทำงานครบ 4 ข้อ

### 1. Lighting & Renderer
- `renderer.outputColorSpace = THREE.SRGBColorSpace` ให้สีถูกต้อง + `ACESFilmicToneMapping`
- แสงแวดล้อมจาก **RoomEnvironment** ผ่าน `PMREMGenerator` → `scene.environment` (image-based lighting ให้วัสดุ PBR สะท้อนแสงสมจริง)
- `DirectionalLight` เปิด `castShadow` + `PCFSoftShadowMap`, ทุก mesh ตั้ง `castShadow/receiveShadow`, พื้นรับเงา

### 2. Calibration & Pivot
- **Box3:** หลังโหลด `.glb` คำนวณ `Box3().setFromObject()` → หา `size` และ `center` → สเกลให้ด้านยาวสุด = 20 หน่วย แล้วย้ายให้อยู่กึ่งกลางแกน X/Z และวางบนพื้น (y = 0) ค่าที่ได้แสดงในแผงซ้าย (ขนาดจริง 200 × 54 × 120 m, scale ×0.0998)
- **THREE.Group เป็นจุดหมุน:** ฟังก์ชัน `makePivot()` สร้าง Group ที่ตำแหน่งบานพับ/จุดศูนย์กลางของชิ้นส่วน แล้ว `pivot.attach(obj)` (คงตำแหน่งโลกเดิมไว้) ทำให้หมุนรอบแกนของตัวเองแทนจุด origin ของโมเดล
  - **ประตู AccessGate** — pivot อยู่ที่ขอบบานพับ หมุนรอบแกน Y (ปุ่ม Open gate)
  - **หัวโคมไฟสนาม 4 ต้น** — pivot อยู่ที่กลางหัวโคม หมุนรอบแกนแนวนอนที่ตั้งฉากกับทิศที่หันเข้าสนาม (สไลเดอร์ Lamp tilt)
  - **ชิ้นส่วนที่เลือกอยู่** — สร้าง pivot ที่จุดศูนย์กลาง Box3 ของชิ้นนั้น แล้วหมุน (Rotate Y) / ยก (Lift) ได้ กด Reset part เพื่อคืนค่า
  - เรขาคณิตของหัวโคมและประตูถูก bake ไว้ในพิกัดโมเดล (origin อยู่ไกลจากบานพับ) จึงเห็นชัดว่าถ้าไม่มี pivot จะหมุนผิดแกน

### 3. Camera & Spatial UI
- สลับ **Perspective / Isometric** (OrthographicCamera มุม isometric แท้ 35.26° / 45°) — โหมด Isometric ล็อกการหมุนให้คงมุม และมีปุ่ม Turn 90°
- **ป้ายสถานะ HTML ลอยตามพิกัด 3D** ด้วย `CSS2DRenderer` + `CSS2DObject` ติดกับแต่ละชิ้นส่วน (ขยับตามเมื่อชิ้นส่วนถูกย้าย) แสดงค่าจำลองแบบ real-time เช่น ความสว่างไฟ (lux), ลม (km/h), จำนวนผู้ใช้ — เปลี่ยนสีเขียว/เหลือง/เทาตามสถานะ
- **ซูมโฟกัสด้วย lerp:** กดปุ่มชื่อชิ้นส่วน / Focus camera / ดับเบิลคลิก → กล้องเลื่อน `position.lerp()` และ `controls.target.lerp()` (และ lerp `zoom` ในโหมด ortho) แบบนุ่มนวลจนพอดีกรอบ Box3 ของชิ้นนั้น

### 4. Raycasting และสรุปข้อมูลชิ้นส่วน
- คลิกบนโมเดล → `Raycaster.setFromCamera()` ใช้ได้ทั้งกล้อง perspective และ ortho → ไล่ parent ขึ้นไปหา node ชิ้นส่วน → ไฮไลต์ (emissive + BoxHelper) และป้ายเปลี่ยนเป็นสีแดง
- ตาข่ายหลังคา (โปร่งใส ขนาดใหญ่) ถูกตั้งเป็น pass-through จึงคลิกทะลุไปเลือกสนาม/ลู่วิ่งด้านล่างได้
- แผงขวา **สรุป** ข้อมูลชิ้นส่วนที่เลือก: ชื่อ, ประเภท, สถานะ, ขนาดจริง (เมตร), จุดศูนย์กลาง, จำนวน mesh / triangle / material และข้อมูลจาก extras — ถ้าไม่ได้เลือกจะแสดงสรุปทั้งโมเดล

---

## วิธีรัน / How to run

`.glb` ต้องโหลดผ่าน HTTP (เปิดไฟล์ตรง ๆ แบบ `file://` เบราว์เซอร์จะบล็อก) เลือกวิธีใดวิธีหนึ่ง:

```bash
# Python
python -m http.server 8000
# หรือ Node
npx serve .
```
แล้วเปิด http://localhost:8000 — หรือใช้ส่วนขยาย **Live Server** ใน VS Code
(ถ้าเปิดแบบ file:// ก็ยังใช้ปุ่ม **Open another .glb** เลือกไฟล์ `models/stadium.glb` ได้)

ไม่ต้อง `npm install` — Three.js โหลดจาก jsDelivr CDN ผ่าน import map

## Deploy บน GitHub Pages
1. อัปโหลดทั้งโฟลเดอร์ (index.html, models/, tools/, README.md) ขึ้น repo
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save
3. รอ 1–2 นาที แล้วเปิด `https://<username>.github.io/<repo>/`

## Controls
| Action | |
|---|---|
| Drag / scroll | Orbit / zoom |
| Click | Select part (raycast) |
| Double-click | Select + fly to part |
| `F` | Focus selected part |
| `Esc` | Deselect |

ค่าสถานะ (lux, ลม, จำนวนคน ฯลฯ) เป็นข้อมูลจำลองเพื่อแสดงว่าข้อมูลเซนเซอร์จริงจะแสดงผลอย่างไร
