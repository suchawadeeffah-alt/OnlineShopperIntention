# Online Shoppers Purchasing Intention & Conversion Analysis

## Project Overview
โครงงานนี้เป็นการวิเคราะห์ข้อมูลพฤติกรรมผู้ใช้งานเว็บไซต์อีคอมเมิร์ซ (Online Shoppers Purchasing Intention Dataset) จำนวน 12,205 รายการ เพื่อทำความเข้าใจพฤติกรรมการท่องเว็บและปัจจัยสำคัญที่มีผลต่อการตัดสินใจซื้อ (Revenue = True) เพื่อนำข้อมูลไปใช้ปรับปรุงกลยุทธ์ทางการตลาดและการออกแบบประสบการณ์ผู้ใช้งาน (UX/UI)

## Objectives & Key Questions
โครงการนี้ตอบคำถามสำคัญ 5 ข้อในการวิเคราะห์ข้อมูลธุรกิจ:
1. **Visitor Type vs Conversion Rate:** ประเภทของลูกค้า (New vs Returning Visitor) มีผลต่ออัตราการตัดสินใจซื้ออย่างไร?
2. **Quarterly Seasonality:** ยอดขายมีการกระจุกตัวในไตรมาส (Quarter) ใดมากที่สุด?
3. **Product Exploration:** จำนวนหน้าสินค้าที่เข้าชม (`ProductRelated`) ส่งผลต่อการซื้อจริงหรือไม่?
4. **Page Value Impact:** ค่ามูลค่าของหน้าเว็บ (`PageValues`) สะท้อนถึงโอกาสการซื้ออย่างไร?
5. **Special Day Effect:** โปรโมชั่นหรือช่วงวันพิเศษ (`SpecialDay`) มีอิทธิพลต่อยอดขายจริงหรือไม่?

## Key Findings & Insights
- **New Visitors Convert Higher:** ลูกค้าใหม่มีอัตรา Conversion Rate สูงกว่าลูกค้าเก่า (ประมาณ 25% vs 14%) แม้จะมีสัดส่วนจำนวนคนเข้าเว็บน้อยกว่า
- **Q4 Peak Season:** ยอดสั่งซื้อสูงสุดอยู่ในไตรมาสที่ 4 (Q4) อย่างชัดเจน สะท้อนถึงปัจจัยด้านฤดูกาลและเทศกาลปลายปี
- **Browsing Depth Matters:** กลุ่มคนที่ตัดสินใจซื้อมีการเข้าชมหน้าสินค้า (`ProductRelated`) เฉลี่ยมากกว่ากลุ่มที่ไม่ซื้อเกือบ 2 เท่า (Median: 29 หน้า vs 16 หน้า)
- **PageValues is a Strong Indicator:** ค่า `PageValues` ที่สูง มีความสัมพันธ์โดยตรงกับโอกาสในการเกิดยอดขาย
- **Special Day Off-Peak:** ยอดขายส่วนใหญ่เกิดขึ้นในวันปกติ (`SpecialDay = 0.0`) มากกว่าช่วงวันพิเศษ

## Tech Stack & Libraries
- **Language:** Python 3.x
- **Data Manipulation:** Pandas
- **Data Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook / Google Colab
