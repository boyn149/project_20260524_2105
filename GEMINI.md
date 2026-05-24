## Philoasophy
เราจะเขียนหนังสือโดยใช้ notebooklm โดยสั่งการผ่าน python api ของ notebooklm-py โดยคูู่มือการใช้อยู่ใน folder notebooklm-py-light โดยใช้ trigger commnad

## File system ของ project
### notebooklm side 
#### File
instrction.md : คำสั่ง trigger commnad และ working process ของ notebooklm (add เข้าไปใน congiuration chat ของ notebooklm) 
context.md : บริบทต่างๆ ในการเขียน content ของ notebooklm (add ใน sources ของ notebooklm)
project.md : รายละเอียดของหนังสือที่ต้องเขียนใน project (add ใน sources ของ notebooklm)
#### Folder
src: เป็น refernce sources สำหรับ notebooklm  (add ทุกไฟล์ลง ใน sources ของ notebooklm)

### gemini cli side
#### File
GEMINI.md: กำหนดรายละเอียดและ process ของ project
#### Folder
notebooklm-py-light: คู่มือ python api ไว้สั่ง notebooklm
gemini-api: คู่มือการใช้ gemini-api-key, mdel สร้างรูปภาพ nanobanana




## Trigger Command ในการทำ project
### การสร้าง details
details: สร้างรายละเอียดของ project
### การส้ราง layer1-4
layer1 {book_code} {argument-layer} : สร้าง layer1 ของ {book_code} โดย {argument-layer}
layer2 {book_code} {argument-layer} : สร้าง layer1 ของ {book_code} โดย {argument-layer}
layer3 {book_code} {argument-layer} : สร้าง layer1 ของ {book_code} โดย {argument-layer}
layer4 {book_code} {argument-layer} : สร้าง layer1 ของ {book_code} โดย {argument-layer}
### การส้ราง content
preface : เขียนคำนำ
con-a-b-c {argument-con} : เขียนเนื้อหา ส่วนที่ a บทที่ b หัวข้อ c โดย {argument-con}
reference: เขียนหนังสืออ้างอิง
bio: เขียนประวัติผู้เขียน
contact: เขียนช่องทางการติดต่อ

## การเรียกชื่อหนังสือ
book_code : ชื่อรหัสหนังสือที่เรียนในไฟล์ project.md เช่น book1,book2,workbook1 เป็นต้น
book_name : ชื่อหนังสือที่ notebooklm ตั้งขึ้น ให้ดูใน datails.md

## ขั้นตอนการเขียนหนังสือ โดยใช้ notebooklm
### Phase0: การเตรียม notebooklm evironment 
1. สร้าง notebook ใหม่ โดยตั้งชื่อ project_{current_date_time}
2. add sources: 
   1. context.md,project.md
   2. ทุก file ใน src  เข้า sources
3. inject instruction.md เข้าใน Configure Chat (แบบ custom) ใน notebooklm ใช้ goal=ChatGoal.CUSTOM
4. send prompt: "details โดยอ้างอิงจาก project.md" แล้วนำ answer มาเก็บไว้ใน details.md และ add sources เข้า notebooklm ด้วย


### Phase1: การเตรียม layer1-4 ขอทุกเล่ม
#### ลำดับการสร้าง
สร้าง layer1.md ของ book_code1 ... book_code n แล้วต่อด้วย layer2.md ของ  book_code1 ... book_code n ทำแบบนี้จนถึง layer4.md ของ book_code n
#### send prompt
ให้ใส่ book_code และ argument-layer=ไม่ใช้สำนวน esther และใช้ชื่อหนังสือตามใน details.md เช่น "layer1 book1 ไม่ใช้สำนวน esther และใช้ชื่อหนังสือตามใน details.md" เป็นต้น
#### location บันทึก
บันทึกในไฟล์ layer1-4.md ขอแต่ละเล่ม แบบแยกไฟล์ละ layer
#### constrain phase1
1. ใช้ conversation_id เดียวกันทั้งหมด ขั้นตอนประมาณนี้ ถามครั้งแรก > เก็บ `conversation_id` > ส่ง `conversation_id` เดิมใน prompt ถัดไป ทำแบบนี้ไปเรื่อยๆจนจบ phase1
2. ก่อนเข้า phase1 ให้รอจนไฟล์ project.md,context.md และไฟล์ใน src add ขึ้นเสร็จหมดแล้ว และ inject configuration เสร็จแล้ว

### Phase 2: การเขียนเนื้อหา

#### ขั้นตอนการเตรียม Sources ใน NotebookLM
🎯 เป้าหมาย: ให้มีเฉพาะไฟล์ layer1-4.md ของหนังสือที่กำลังเขียนเท่านั้น
1. ลบไฟล์เก่าออก
- เปิด NotebookLM → ไปที่ **Sources**
- ตรวจสอบว่ามีไฟล์ `layer1-4.md` ของหนังสือเล่มอื่นหรือไม่
- ✅ ถ้ามี: **ลบออกทั้งหมด** (เหลือแค่ไฟล์ที่ไม่ใช่ layer1-4.md)
- ⏭️ ถ้าไม่มี: ข้ามไปขั้นตอนที่ 2
2. เพิ่มไฟล์ใหม่
- Add Sources
- อัปโหลด `layer1-4.md` **ของหนังสือที่จะเขียน** เท่านั้น
> ⚠️ หมายเหตุ: การลบไฟล์เก่าก่อนจะป้องกันไม่ให้เนื้อหาหนังสือเล่มอื่นปนเข้ามา
3. ดู outline ในไฟล์ layer3.md เพื่อกำหนด a,b,c ของ con-a-b-c
4. send pormpt โดยลำดับ preface > con-a-b-c(เขียนให้ครบทุกหัวข้อตาม outline ใน layer3.md) > reference > bio > contact
5. ทยอยบันทึก answer ใน book_{book_code}_{book_name}.md โดย book_name ให้ระวังเครื่องหมายที่ windows ไม่ใช้ใช้ตั้งชื่อ เช่น <>:"/\\\\|?\* ถ้าพบให้ใช้เครื่องหมายอื่นแทน
#### constrain phase2
1. ใช้ argument-con = ใช้หัวข้อตาม outline ใน layer3.md เช่น "con-1-1-1 ใช้หัวข้อตาม outline ใน layer3.md"
2. pahse2 นี้เป็นแบบ conversation prompting แบบแยกบท พอจบบทแล้วให้ใช้ conversation_id ใหม่
3. เขียนหนังสือทุกเล่มให้เสร็จก่อนเข้า phase3
4. หนังสือทุกเล่มต้องเป็นไฟล์ markdown เท่านั้น

การจะรู้เล่มไหนมีรูปหรือไม่มี ให้ดูใน constrain ในไฟล์ project.md

### Phasae3: เตรียม git repo
สร้าง git repo ชื่อ project_{current_date}_{current_time} แบบ public โดยใช้ folder root ./ และสร้าง branch ชื่อ main และ Push ข้อมูลทั้งหมดขึ้น GitHub.com

### Phase4: การสร้างและ upload รูปภาพขึ้น git


#### ขั้นตอน phase4
1. เช็คดูว่าเล่มไหนมีรูปภาพประกอบ โดยให้ดูจาก details.md
2. ดู prompt สร้างรูปภาพในไฟล์หนังสือแต่ละเล่มที่มีรูปภาพประกอบจากข้อ 1
3. รายงาน รายละเอียดหล่านี้ แล้ว save เป็นไฟล์ pic_ture_details.md
   1. หนังสือที่มีรูป โดยบอกเป็น book_code
   2. จำนวณรูปทั้งหมดที่ต้องสร้าง โดยแยกตามเล่ม และแยกตามบท และบอก prompt 
4. สร้าง folder: pic_{book_code} เฉพาะเล่มที่มีรูปภาพ
5.  หยุดให้ฉันเลือก model nanobananna ที่จะใช้ในการสร้างรูปภาพ 
    1. Nano Banana:`gemini-2.5-flash-image` 
    2. Nano Banana 2:`gemini-3.1-flash-image-preview` 
    3. Nano Banana Pro:`gemini-3-pro-image-preview`
6.  สร้าง infographic ของ prompt ที่ 1 ของหนังสือ โดยใช้ nanobanana model ที่เลือกจากข้อ 10 
7.  รอจนกระทั่งได้ไฟล์รูป ให้ตั้งชื่อ infographic_{book_code}_{sequnce}
8.  นำไฟล์รูป upload ขึ้น git
9.  นำ GitHub Raw Content (`raw.githubusercontent.com`) วางแทนที่ตำแหน่ง Prompt เดิมในหนังสือที่มีรูปภาพประกอบ
    รูปแบบโค้ด Markdown:
    `![{ข้อความ Prompt}](https://raw.githubusercontent.com/{owner}/{repo}/{branch}/{folder_path}/{ชื่อไฟล์ภาพ})`
    ตัวอย่าง:Markdown
    ```container
    ![PROMPT: A minimalist illustration of a calm person confidently engaging in a practical hands-on activity, representing a connection to the real physical world, soft color palette, white background, 16:9 ratio](https://raw.githubusercontent.com/boyn149/project_20260522_0800/master/book_book2/pic_book2/infographic_1.png)
    ```
10. ทำข้อ 6 อีกครั้ง โดยสร้าง infographic ของ prompt ต่อไป ทำไปเรื่อยๆ จนครบทุก prompt ในหนังสือทุกเล่มที่มีรูปภาพประกอบ


### ข้อมูลในการสร้าง reopo github และ ภาพโดย nanobanana
email-github: boyn149@gmail.com
user-github:boyn149
ฉันมี ssh-key ของ github แล้วในเครื่อง
ฉันมี gemini-api-key แล้วในเครื่อ

### ความหมายของ con-a-b-c 
con-a-b-c = เขียน ส่วนที่ a, บทที่ b, หัวข้อ c
เช่น
con-2-4-3 คือ เขียนเนื้อหาส่วนที่ 2 บทที่ 4 หัวข้อที่ 4.3
con-4-9-2 คือ เขียนเนื้อหาส่วนที่ 4 บทที่ 9 หัวข้อที่ 9.2

## global constrain
1. แสดง status และ process ที่กำลังทำ
2. ตอบ chat เป็นภาษาไทย
3. ให้สร้าง python api ที่ใช้ในขณะดำเนินการเก็บไว้ใน folder : scripts โดย
   1. ตั้งชื่อ {sequence}_{taskname}.py
   2. มีเขียน comment อธิบาย
      1. จุดประสงค์ code
      2. อธิบายการทำงานของ code
4. ก่อนเริ่มแต่ละ phase ให้อธิบายขั้นตอนการทำงานก่อนแล้วรอ confirm
5. เมื่อจบแต่ละ phase 
   1. ให้เขียน state summury ในไฟล์ state-summury.md แบบ append ไม่ต้องลบของเก่า
   2. ให้หยุด รอ confirm ก่อนดำเนินการ phase ต่อไป
### กฏการบันทึกไฟล์ใน folder book (details.md,layer1-4.md,book_{bookcode}_{book_name}.md)
1. มีแต่ answer เท่านั้น
2. ตัด citation ออกจาก answer  ให้หมด เช่น [1], [1 - 2], [1 , 3] 
3. เนื้อหาไฟล์ output ทั้งหมด encoding ให้อ่านภาษาไทยได้
4. ทยอยบันทึกในไฟล์ output เริ่มจาก preface con-1-1-1 con-1-1-2 ไปเรื้่อยๆ จนถึง contact ไม่ต้องบันทึกทีเดียว 
### กรณีเจอ error ข้อจำกัดจาก notebooklm ให้แจ้งไม่ต้องฝืนทำต่อ เช่น
1. limit จำนวณรูปภาพ
2. limit ข้อความ

example doc path

./
|-GEMINI.md
|-src/
|-notebooklm/
    |-instruction.md
    |-context.md
    |-preoject.md
|-notebooklm-py-light/
|-gemini-api
    |-ไฟล์ doc ของ notebooklm-py 
|-book/
    |-details.md
    |-book_{book_code1}/
        |-pic_{book_code1}
        |-layer1.md
        |-layer2.md
        |-layer3.md
        |-layer4.md
        |-book_{book_code1}_{book_name1}.md
    |-book_{book_code2}/
        |-pic_{book_code2}
        |-layer1.md
        |-layer2.md
        |-layer3.md
        |-layer4.md
        |-book_{book_code2}_{book_name2}.md

