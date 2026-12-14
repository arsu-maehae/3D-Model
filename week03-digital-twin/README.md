# Rooftop Stadium – 3D Digital Twin (Week 03)

Digital twin ของสนามฟุตบอลบนดาดฟ้าอาคาร พัฒนาต่อจากโมเดล Week 02 (`stadium.glb`) ด้วย Three.js

**Live demo:** https://arsu-maehae.github.io/3D-Model/week03-digital-twin/

![Stadium digital twin](docs/screenshot.jpg)

## ฟีเจอร์ตามโจทย์

| โจทย์ | สิ่งที่ทำ |
|---|---|
| 1. Lighting & Renderer | `SRGBColorSpace`, แสง `RoomEnvironment` + `DirectionalLight` พร้อมเงา |
| 2. Calibration & Pivot | ใช้ `Box3` หาขนาดและจุดกึ่งกลาง แล้วสเกลและวางโมเดลไว้กลางฉาก · ใช้ `THREE.Group` เป็นจุดหมุน: ประตูหมุนรอบบานพับ หัวโคมไฟเอียงรอบแกนของตัวเอง และชิ้นส่วนที่เลือกหมุน/ยกได้ |
| 3. Camera & Spatial UI | สลับ Perspective / Isometric · ป้ายสถานะ HTML ลอยเหนือแต่ละชิ้นส่วน · ปุ่มโฟกัสชิ้นส่วน กล้องเลื่อนแบบ lerp |
| 4. Raycasting | คลิกเลือกชิ้นส่วนได้ · แผงขวาสรุปชื่อ ประเภท สถานะ ขนาดจริง และจำนวน mesh / triangle |

ค่าบนป้ายสถานะ (lux, ลม, จำนวนคน) เป็นข้อมูลจำลอง

## การใช้งาน

| | |
|---|---|
| ลาก / เลื่อนล้อเมาส์ | หมุน / ซูม |
| คลิก | เลือกชิ้นส่วน |
| ดับเบิลคลิก | เลือกและโฟกัสชิ้นส่วน |
| `F` / `Esc` | โฟกัส / ยกเลิกการเลือก |

## รันในเครื่อง

```bash
python -m http.server 8000
```

แล้วเปิด http://localhost:8000 (ต้องรันผ่าน server เพราะเบราว์เซอร์ไม่โหลด `.glb` จากการเปิดไฟล์โดยตรง)

## ไฟล์

```
index.html             viewer (Three.js r170)
models/stadium.glb     โมเดลสนาม 14 ชิ้นส่วน หน่วยเมตร
tools/export-glb.html  ใช้สร้าง stadium.glb จากฉาก Week 02
```
