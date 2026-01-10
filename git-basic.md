การกำหนดค่าเครือข่ายสำหรับ vMotion (vMotion Network Configuration) ในระบบ vMware vSphere 
1. การเลือกประเภทการเชื่อมต่อ (Select Connection Type)
• เลือกสร้าง VMkernel Network Adapter ซึ่งทำหน้าที่จัดการ Traffic ของบริการต่าง ๆ ใน ESXi เช่น vMotion, iSCSI, NFS และการจัดการ Host  
2. การเลือกอุปกรณ์ปลายทาง (Select Target Device)
• เลือก Standard Switch ที่ต้องการ (เช่น vSwitch0 หรือ vSwitch1) เพื่อสร้าง VMkernel adapter สำหรับใช้งาน  
3. การกำหนดคุณสมบัติพอร์ต (Port Properties)
• ตั้งชื่อ Network label (เช่น VMkernel vMotion)  
• กำหนด VLAN ID (ในตัวอย่างระบุเป็น 10)  
• เลือกเปิดใช้งานบริการ vMotion ในส่วนของ Available services  
4. การตั้งค่า IPv4 (IPv4 Settings)
• กำหนดหมายเลข IP แบบคงที่ (Static IPv4 settings) เช่น 10.0.0.1 และ Subnet mask (255.255.255.0) เพื่อใช้สำหรับการสื่อสารในเครือข่าย vMotion  
5. การตรวจสอบและเสร็จสิ้น (Ready to Complete)
• ตรวจสอบรายละเอียดการตั้งค่าทั้งหมดก่อนกด Finish เพื่อยืนยันการสร้างพอร์ต vMotion บน vSwitch ที่เลือก 












