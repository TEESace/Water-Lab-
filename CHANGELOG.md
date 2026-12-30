# Changelog

## 1.1.0

- Added JSON project export and import.
- Added browser-local autosave and restore on reload.
- Added validation for imported project data, object counts, dimensions, connections, gates and dams.
- Fixed the physics test script to import the actual `sim.js` source instead of a missing `dist/sim.js` path.
- Added a minimal `package.json` with `npm test` and local server scripts.
- Rewrote setup documentation to match the actual repository structure and documented model limitations.


## [1.2.0] - Mobile Friendly

- ปรับแถบเครื่องมือให้เลื่อนแนวนอนและกดเลือกบนหน้าจอสัมผัสได้สะดวก
- แสดงตัวปรับน้ำเข้าและปุ่มโหลดฉาก/เริ่มพื้นที่ว่างบนมือถือ
- ปรับขนาดพื้นที่แสดงผล 3D และจัดวางปุ่มควบคุมกล้อง/จำลองใหม่สำหรับจอเล็ก
- ปรับแผง Inspector ช่องกรอกข้อมูล ปุ่มประตู และหน้าต่างช่วยเหลือให้เหมาะกับมือถือ
- เพิ่มพื้นที่กด (touch targets), รองรับ safe-area และจอมือถือขนาดเล็ก
- คงรูปแบบ Desktop เดิมไว้ และไม่เปลี่ยนตรรกะการจำลองทางฟิสิกส์
