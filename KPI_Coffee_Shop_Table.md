# ตาราง KPI ร้านกาแฟครบทุกมิติ

| ลำดับ | มิติ | ชื่อ KPI | คำอธิบาย KPI (สำหรับ CEO) | การแปรผลของ KPI (สำหรับ CEO) | วิธีการคำนวณ | ข้อมูลที่ใช้ |
|-------|------|----------|---------------------------|------------------------------|---------------|---------------|
| **1** | **ยอดขาย (Sales)** | Total Revenue (รายได้รวม) | รวมรายได้ทั้งหมดจากการขายสินค้า | ค่ายิ่งสูง越好 แสดงถึงธุรกิจเติบโต | รวม net_sales_thb ทุกรายการ | net_sales_thb |
| **2** | ยอดขาย | Average Order Value (AOV) | มูลค่าเฉลี่ยต่อ 1 คำสั่งซื้อ | ค่ายิ่งสูง = ลูกค้าซื้อมากขึ้นต่อครั้ง | รวม net_sales_thb / จำนวน orders | net_sales_thb, order_id |
| **3** | ยอดขาย | Daily Sales (ยอดขายรายวัน) | รายได้เฉลี่ยต่อวัน | ใช้วางแผนกำลังการผลิตและบุคลากร | รวม net_sales_thb ตาม order_date | order_date, net_sales_thb |
| **4** | ยอดขาย | Sales by Category (ยอดขายตามหมวด) | รายได้แยกตามหมวดสินค้า (Coffee, Tea, Bakery, Soda, Non-Coffee) | ดูว่าหมวดไหนขายดี/ไม่ดี เพื่อวางแผนสินค้า | รวม net_sales_thb ตาม category | category, net_sales_thb |
| **5** | ยอดขาย | Sales by Channel (ยอดขายตามช่องทาง) | รายได้แยกตามช่องทางขาย (Walk-in, Grab, Line Man) | ช่องทางไหนทำรายได้มากที่สุด | รวม net_sales_thb ตาม channel | channel, net_sales_thb |
| **6** | ยอดขาย | Peak Hour Revenue (ยอดขายช่วงพีค) | รายได้รวมในช่วงเวลา Morning Peak / Afternoon Peak | วางแผนจัดสรรทรัพยากรในช่วงพีค | รวม net_sales_thb ตาม time_slot | time_slot, net_sales_thb |
| **7** | ยอดขาย | Top Selling Products (สินค้าขายดี) | รายการสินค้าที่มียอดขายสูงสุด 10 อันดับ | วางแผนโปรโมชันสินค้าขายดี | รวม net_sales_thb ตาม menu_item | menu_item, net_sales_thb |
| **8** | **กำไร (Profitability)** | Discount Rate (อัตราส่วนลด) | เปอร์เซ็นต์ของยอดขายที่ได้ส่วนลด | ค่าต่ำ = กำไรดี / ค่าสูง = ต้องทบทวนโปรโมชัน | รวม discount_thb / (รวม unit_price_thb * qty) * 100 | discount_thb, unit_price_thb, qty |
| **9** | กำไร | Add-on Revenue (รายได้จากของเพิ่ม) | รายได้จากการเพิ่มของ (Oat Milk, Whipped Cream, Extra Shot) | เพิ่มรายได้โดยไม่เพิ่มต้นทุนมาก | คำนวณจากรายการที่มี add_on != 'None' | add_on, net_sales_thb |
| **10** | กำไร | Promo Effectiveness (ประสิทธิภาพโปรโมชัน) | สัดส่วนยอดขายที่ใช้โปรโมชัน | ดูว่าโปรโมชันช่วยกระตุ้นยอดขายจริงหรือไม่ | จำนวน order ที่ promo_flag=1 / ทั้งหมด *100 | promo_flag |
| **11** | **ลูกค้า (Customer)** | Customer Acquisition Rate (อัตราการได้ลูกค้าใหม่) | เปอร์เซ็นต์ลูกค้าใหม่ | ค่าสูง = การตลาดมีประสิทธิภาพ | จำนวน customer_type='New' / ทั้งหมด * 100 | customer_type |
| **12** | ลูกค้า | Customer Retention Rate (อัตราการรักษาลูกค้า) | เปอร์เซ็นต์ลูกค้ากลับมาซื้อซ้ำ | ค่ายิ่งสูง = ความภักดีสูง | จำนวน customer_type='Returning' / ทั้งหมด * 100 | customer_type |
| **13** | ลูกค้า | New vs Returning Mix (สัดส่วนลูกค้าใหม่/ลูกค้ากลับ) | เปรียบเทียบลูกค้าใหม่และลูกค้าเก่า | ดูสมดุลลูกค้า | นับจำนวนแยกตาม customer_type | customer_type |
| **14** | ลูกค้า | Customer by Channel (ลูกค้าแยกตามช่องทาง) | ประเภทลูกค้าในแต่ละช่องทาง | ช่องทางไหนดึงลูกค้าใหม่ได้ดี | crosstab customer_type กับ channel | customer_type, channel |
| **15** | **Productivity** | Orders per Hour (ออร์เดอร์ต่อชั่วโมง) | จำนวนคำสั่งซื้อเฉลี่ยต่อชั่วโมง | วางแผนจัดสรรพนักงานตามชั่วโมง | จำนวน order_id ตาม hour | hour, order_id |
| **16** | Productivity | Average Items per Order (จำนวนสินค้าเฉลี่ยต่อออร์เดอร์) | จำนวนสินค้าเฉลี่ยต่อ 1 คำสั่ง | ค่าสูง = ลูกค้าซื้อหลายชิ้น | รวม qty / จำนวน orders | qty, order_id |
| **17** | Productivity | Sales per Transaction Channel (ยอดขายต่อช่องทาง) | มูลค่าเฉลี่ยต่อออร์เดอร์แยกช่องทาง | เปรียบเทียบประสิทธิภาพช่องทาง | รวม net_sales_thb / จำนวน order ตาม channel | channel, net_sales_thb |
| **18** | Productivity | Payment Method Mix (สัดส่วนวิธีการชำระเงิน) | สัดส่วนการใช้ QR/Cash/Card | ลดรอยคอย - QR ทำรวดเร็วกว่า Cash | นับจำนวนตาม payment_method | payment_method |
| **19** | **สินค้า (Product)** | Hot vs Iced Ratio (สัดส่วนร้อน/เย็น) | สัดส่วนการขายร้อน vs เย็น | วางแผนสต็อกวัตถุดิบตามฤดู | นับจำนวนตาม hot_iced | hot_iced |
| **20** | สินค้า | Size Preference (ความนิยมขนาด) | สัดส่วนการขาย S/M/L | สั่งซื้อวัตถุดิบและแก้วขนาดต่างๆ | นับจำนวนตาม size | size |
| **21** | สินค้า | Category Mix (สัดส่วนหมวดหมู่) | สัดส่วนยอดขายแต่ละหมวด | ดู Product Portfolio | ร้อยละของ net_sales_thb แต่ละ category | category, net_sales_thb |
| **22** | สินค้า | Add-on Attachment Rate (อัตราการซื้อของเพิ่ม) | เปอร์เซ็นต์ออร์เดอร์ที่มีของเพิ่ม | เพิ่มรายได้ต่อออร์เดอร์ | จำนวน add_on != 'None' / ทั้งหมด * 100 | add_on |
| **23** | **เวลา (Time)** | Day of Week Performance (ยอดขายรายวัน) | เปรียบเทียบยอดขายแต่ละวัน | วางแผนวันที่มียอดขายสูง/ต่ำ | รวม net_sales_thb ตาม day_of_week | day_of_week, net_sales_thb |
| **24** | เวลา | Time Slot Distribution (การกระจายตัวช่วงเวลา) | สัดส่วนยอดขายแต่ละช่วง | จัดสรรทรัพยากรตามช่วงพีค | นับจำนวน/ยอดตาม time_slot | time_slot |
| **25** | เวลา | Weekend vs Weekday (วันธรรมดา vs วันหยุด) | เปรียบเทียบยอดขายวันธรรมดา/วันหยุด | วางแผนวันหยุด/วันทำการ | จำแนก Sat/Sun vs Mon-Fri | day_of_week, net_sales_thb |
| **26** | เวลา | Hourly Traffic Pattern (รูปแบบการจราจรรายชั่วโมง) | จำนวนออร์เดอร์ตามชั่วโมง | จัดสรรพนักงาน/กะทำงาน | นับจำนวน order_id ตาม hour | hour |
| **27** | **Marketing** | Delivery Channel Growth (การเติบโตช่องทาง Delivery) | สัดส่วนยอดขาย Delivery | เติบโตเทียบกับ Walk-in | ร้อยละของ Grab/Delivery + Line Man | channel |
| **28** | Marketing | Cross-sell Potential (ศักยภาพขายข้ามหมวด) | การซื้อหลายหมวดในออร์เดอร์เดียว | Bundle โปรโมชัน | วิเคราะห์ category รวมใน order_id เดียว | order_id, category |
| **29** | **Financial** | Gross Profit Margin Indicator (ตัวบ่งชี้อัตรากำไรขั้นต้น) | ประมาณกำไรจากส่วนลดและ Add-on | ค่าต่ำ = ต้นทุนสูง | (รวม net_sales_thb - รวม discount_thb) / รวม unit_price_thb*qty | net_sales_thb, discount_thb, unit_price_thb, qty |
| **30** | Financial | Average Price per Unit (ราคาเฉลี่ยต่อหน่วย) | ราคาเฉลี่ยของสินค้า | ดู Pricing Strategy | รวม (unit_price_thb * qty) / รวม qty | unit_price_thb, qty |

---

## สรุปมิติ KPI

| มิติ | จำนวน KPI | รายละเอียด |
|------|-----------|-------------|
| ยอดขาย (Sales) | 7 | Total Revenue, AOV, Daily Sales, Sales by Category/Channel/Time/Product |
| กำไร (Profitability) | 3 | Discount Rate, Add-on Revenue, Promo Effectiveness |
| ลูกค้า (Customer) | 4 | Acquisition Rate, Retention Rate, Customer Mix, Customer by Channel |
| Productivity | 4 | Orders per Hour, Items per Order, Sales per Channel, Payment Method Mix |
| สินค้า (Product) | 4 | Hot/Iced Ratio, Size Preference, Category Mix, Add-on Attachment Rate |
| เวลา (Time) | 4 | Day of Week, Time Slot, Weekend vs Weekday, Hourly Traffic |
| Marketing | 2 | Delivery Growth, Cross-sell Potential |
| Financial | 2 | Gross Margin Indicator, Average Price per Unit |
| **รวม** | **30** | **KPI ครบทุกมิติ** |

---

## คำแนะนำการใช้ KPI

1. **Dashboard สำหรับ CEO**: ใช้ KPI #1-3 (ยอดขายรวม, AOV, ยอดขายรายวัน)
2. **Dashboard สำหรับฝ่ายขาย**: ใช้ KPI #4-7 (ยอดขายตามหมวด/ช่องทาง/ช่วงเวลา/สินค้า)
3. **Dashboard สำหรับฝ่ายการตลาด**: ใช้ KPI #10-14 (โปรโมชัน, ลูกค้าใหม่/กลับ)
4. **Dashboard สำหรับฝ่ายปฏิบัติการ**: ใช้ KPI #15-18 (ออร์เดอร์/ชั่วโมง, ช่องทางชำระเงิน)
5. **Dashboard สำหรับฝ่ายสินค้า**: ใช้ KPI #19-22 (ร้อน/เย็น, ขนาด, หมวด, ของเพิ่ม)
