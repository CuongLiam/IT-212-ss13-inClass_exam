# TAI LIEU DAC TA YEU CAU PHAN MEM (SRS)
# He thong Quan ly Benh vien Da khoa - Smart Hospital

**Phien ban:** 1.0
**Ngay lap:** 17/07/2026
**Chuan ap dung:** IEEE 830-1998 (rut gon), Thong tu 54/2017/TT-BYT, ISO 27001
**Trang thai:** Ban thao (Draft)

---

## MUC LUC

1. Gioi thieu
2. Mo ta tong quan he thong
3. Actors and Modules
4. User Stories
5. Yeu cau chuc nang (FR)
6. So do Use Case (Mermaid)
7. So do ERD (Mermaid)
8. Yeu cau phi chuc nang (NFR)

---

## 1. Gioi thieu

### 1.1 Muc dich tai lieu

Tai lieu nay mo ta dac ta yeu cau phan mem (SRS) cho he thong **Smart Hospital - Quan ly Benh vien Da khoa**. Tai lieu duoc lap ra nham:

- Xac dinh ro pham vi, chuc nang va rang buoc cua he thong.
- Lam co so giao tiep giua khach hang, nha phan tich nghiep vu, nhom thiet ke va nhom phat trien.
- La nen tang de lap ke hoach kiem thu va nghiem thu he thong.

Doi tuong doc tai lieu bao gom: Ban Giam doc benh vien, Truong phong CNTT, ky su phan mem, kiem thu vien va kiem toan vien tuan thu phap ly.

### 1.2 Pham vi he thong

**Ten he thong:** Smart Hospital Management System (SHMS)
**Quy mo trien khai:** Phong kham tu nhan < 50 giuong, 1-2 chuyen khoa, co kha nang mo rong len benh vien hang III.
**Pham vi chuc nang:** He thong bao gom 8 phan he: Tiep nhan & Ho so benh nhan (EMR/EHR), Kham benh & Ke don, Duoc & Kho, Xet nghiem & CDHA (LIS/RIS/PACS), Vien phi & Ke toan, Phau thuat & Phong mo, Nhan su & Lich truc, Cong benh nhan/App di dong.
**Ngoai pham vi:** Bao hiem y te nha nuoc (BHXH), ket noi HIS ben ngoai, module nghien cuu lam sang.

### 1.3 Dinh nghia and Tu viet tat

| Thuat ngu | Giai nghia |
|---|---|
| EMR | Electronic Medical Record - Benh an dien tu |
| EHR | Electronic Health Record - Ho so suc khoe dien tu |
| HIS | Hospital Information System - He thong thong tin benh vien |
| LIS | Laboratory Information System - He thong quan ly xet nghiem |
| RIS | Radiology Information System - He thong quan ly chan doan hinh anh |
| PACS | Picture Archiving and Communication System |
| CDSS | Clinical Decision Support System - Ho tro quyet dinh lam sang |
| OPD | Outpatient Department - Khoa kham benh ngoai tru |
| IPD | Inpatient Department - Khoa dieu tri noi tru |
| ICD-10 | International Classification of Diseases, 10th Revision |
| OR | Operating Room - Phong mo |
| FR | Functional Requirement - Yeu cau chuc nang |
| NFR | Non-Functional Requirement - Yeu cau phi chuc nang |
| TT 54 | Thong tu 54/2017/TT-BYT ve benh an dien tu |

### 1.4 Tai lieu tham chieu

- IEEE Std 830-1998: IEEE Recommended Practice for Software Requirements Specifications.
- Thong tu 54/2017/TT-BYT - Bo Y te Viet Nam: Quy dinh ve benh an dien tu.
- Nghi dinh 13/2023/ND-CP ve bao ve du lieu ca nhan tai Viet Nam.
- ISO/IEC 27001:2022 - He thong quan ly an toan thong tin.
- HL7 FHIR R4 - Tieu chuan trao doi du lieu y te.
- DICOM 3.0 - Tieu chuan luu tru anh y te so.

---

## 2. Mo ta tong quan he thong

### 2.1 Boi canh and van de kinh doanh

Cac phong kham tu nhan va benh vien hang nho tai Viet Nam hien dang van hanh bang quy trinh thu cong hoac cac phan mem roi rac, dan den:

- Ho so benh nhan khong tap trung, de that lac, khong tra cuu duoc lich su kham.
- Quy trinh dat lich hen chu yeu qua dien thoai, gay cho doi va qua tai tai le tan.
- Quan ly kho duoc thu cong dan den thuoc het han khong duoc phat hien kip thoi.
- Bao cao tai chinh va doanh thu cham, khong chinh xac.
- Khong dap ung yeu cau benh an dien tu theo Thong tu 54/2017/TT-BYT.

**Smart Hospital** duoc xay dung de giai quyet toan bo cac van de tren thong qua mot nen tang so hoa, tich hop, an toan va tuan thu phap ly.

### 2.2 Tam nhin san pham

Smart Hospital la he thong HIS the he moi, duoc thiet ke theo kien truc **Hybrid (On-premise + Cloud)**, dam bao:

- Hoat dong lien tuc ngay ca khi mat ket noi internet (offline mode cho cac chuc nang loi).
- Dong bo du lieu len cloud an toan theo thoi gian thuc.
- Giao dien nguoi dung hien dai, de su dung, ho tro tieng Viet day du.
- San sang mo rong (scalable) khi benh vien tang quy mo giuong benh va chuyen khoa.

### 2.3 Gia dinh and rang buoc

| Loai | Noi dung |
|---|---|
| Gia dinh | Benh vien co ha tang mang LAN noi bo on dinh va ket noi internet cap quang |
| Gia dinh | Nhan vien duoc dao tao su dung phan mem truoc khi go-live |
| Rang buoc phap ly | Phai tuan thu Thong tu 54/2017/TT-BYT (benh an dien tu co chu ky so) |
| Rang buoc bao mat | Du lieu benh nhan phai duoc ma hoa, phan quyen theo vai tro (RBAC) |
| Rang buoc ky thuat | Ho tro trinh duyet Chrome, Edge (phien ban moi nhat); App iOS/Android |
| Rang buoc ngan sach | Uu tien trien khai cac module M1-M5 trong giai doan 1 (Phase 1) |

---

## 3. Actors and Modules

### 3.1 Danh sach Actor

| # | Actor | Vai tro | Module lien quan |
|---|---|---|---|
| A1 | Benh nhan | Dang ky, dat lich hen, xem ket qua, thanh toan online | M8, M5 |
| A2 | Le tan / Tiep nhan | Tiep nhan benh nhan, tao ho so, phan luong khoa phong, thu tien tai quay | M1, M5 |
| A3 | Bac si | Kham benh, chan doan ICD-10, ke don, chi dinh XN/CDHA, len lich phau thuat | M2, M1, M4, M6 |
| A4 | Dieu duong / Y ta | Do sinh hieu, thuc hien y lenh, ghi chep tien trien benh nhan noi tru | M1, M2 |
| A5 | Duoc si / Thu kho | Kiem duyet don thuoc, xuat kho cap phat, quan ly ton kho, canh bao het han | M3, M2 |
| A6 | Ke toan / Thu ngan | Lap hoa don vien phi, xu ly thanh toan da kenh, bao cao doanh thu | M5 |
| A7 | Ky thuat vien XN/CDHA | Thuc hien xet nghiem, nhap/nhan ket qua tu may, luu anh DICOM | M4 |
| A8 | Quan ly / Ban Giam doc | Xem dashboard tong hop, quan ly nhan su, phe duyet danh muc | M7, M5 |
| A9 | Quan tri he thong (Admin) | Cau hinh he thong, phan quyen tai khoan, sao luu and khoi phuc du lieu | Tat ca module |

### 3.2 Danh sach Module cot loi

| Ma | Module | Mo ta chuc nang chinh | Actor lien quan |
|---|---|---|---|
| M1 | Tiep nhan and Ho so Benh nhan (EMR/EHR) | Quan ly dang ky benh nhan, ho so benh an dien tu, lich su kham, phan luong OPD/IPD | A2, A3, A4 |
| M2 | Kham benh and Ke don (CDSS) | Ghi chep kham lam sang, chan doan ICD-10, ke don thuoc voi canh bao tuong tac | A3, A4, A5 |
| M3 | Duoc and Quan ly Kho | Nhap/xuat/kiem kho thuoc, cap phat theo don, canh bao het han/ton kho thap | A5, A8 |
| M4 | Xet nghiem and CDHA (LIS/RIS/PACS) | Tiep nhan chi dinh, thuc hien XN, tra ket qua, luu tru anh DICOM | A3, A7 |
| M5 | Vien phi and Ke toan (Billing) | Tao hoa don, thanh toan da kenh (tien mat, VNPay, MoMo), bao cao doanh thu | A2, A6, A1 |
| M6 | Phau thuat and Phong mo (OR Scheduling) | Len lich phau thuat, phan cong e-kip, ghi chep ho so gay me/hau phau | A3, A4 |
| M7 | Nhan su and Lich truc (HRM) | Quan ly ho so nhan vien, lich truc, cham cong, phan cong phong kham | A8, A9 |
| M8 | Cong Benh nhan / App di dong | Dat lich hen online, nhan thong bao nhac lich, xem ket qua XN/don thuoc | A1 |
---

## 4. User Stories

### A1 - Benh nhan

| # | User Story |
|---|---|
| US-A1-01 | La **Benh nhan**, toi muon **dat lich kham online qua App** theo chuyen khoa va bac si mong muon, de **chu dong sap xep thoi gian va tranh cho doi tai benh vien**. |
| US-A1-02 | La **Benh nhan**, toi muon **nhan thong bao nhac lich hen qua SMS/Push notification** truoc 24 gio, de **khong bo lo lich kham**. |
| US-A1-03 | La **Benh nhan**, toi muon **xem ket qua xet nghiem va don thuoc truc tuyen** sau khi kham, de **khong can den benh vien chi de lay ket qua**. |
| US-A1-04 | La **Benh nhan**, toi muon **thanh toan vien phi qua VNPay hoac MoMo** ngay tren App, de **tiet kiem thoi gian xep hang thanh toan tai quay**. |

### A2 - Le tan / Tiep nhan

| # | User Story |
|---|---|
| US-A2-01 | La **Le tan**, toi muon **tim kiem ho so benh nhan theo ten, CCCD hoac ma benh nhan** trong vong 3 giay, de **tiep nhan nhanh chong va giam hang cho**. |
| US-A2-02 | La **Le tan**, toi muon **tao moi ho so benh nhan lan dau** voi thong tin co ban va in so thu tu, de **phan luong benh nhan vao dung phong kham**. |
| US-A2-03 | La **Le tan**, toi muon **xem danh sach lich hen trong ngay** duoc sap xep theo gio va phong kham, de **quan ly luong benh nhan hieu qua**. |
| US-A2-04 | La **Le tan**, toi muon **thu tien tam ung va in bien lai tai quay** ngay khi tiep nhan, de **dam bao quy trinh tai chinh duoc kiem soat tu dau**. |

### A3 - Bac si

| # | User Story |
|---|---|
| US-A3-01 | La **Bac si**, toi muon **xem toan bo lich su kham va benh an dien tu cua benh nhan** truoc khi kham, de **dua ra chan doan chinh xac hon va tranh trung lap xet nghiem**. |
| US-A3-02 | La **Bac si**, toi muon **ke don thuoc dien tu voi canh bao tuong tac thuoc va di ung** tu dong, de **dam bao an toan cho benh nhan va giam sai sot y khoa**. |
| US-A3-03 | La **Bac si**, toi muon **chi dinh xet nghiem va CDHA truc tiep tren he thong**, de **ket qua duoc tra ve tu dong vao ho so ma khong can giay to trung gian**. |
| US-A3-04 | La **Bac si**, toi muon **len lich phau thuat va phan cong e-kip** qua module OR Scheduling, de **toi uu hoa su dung phong mo va nguon nhan luc**. |

### A4 - Dieu duong / Y ta

| # | User Story |
|---|---|
| US-A4-01 | La **Dieu duong**, toi muon **ghi chep sinh hieu benh nhan (huyet ap, mach, nhiet do, SpO2)** len he thong theo tung ca, de **bac si theo doi tien trien tu xa**. |
| US-A4-02 | La **Dieu duong**, toi muon **xem va xac nhan y lenh cua bac si** tren thiet bi di dong tai giuong benh, de **thuc hien dung va du y lenh khong bi bo sot**. |
| US-A4-03 | La **Dieu duong**, toi muon **nhan thong bao khi co y lenh moi tu bac si** theo thoi gian thuc, de **phan ung kip thoi voi thay doi dieu tri**. |
| US-A4-04 | La **Dieu duong**, toi muon **xem lich truc cua minh va dang ky doi ca** truc tiep tren he thong, de **chu dong sap xep cong viec ca nhan**. |

### A5 - Duoc si / Thu kho

| # | User Story |
|---|---|
| US-A5-01 | La **Duoc si**, toi muon **nhan don thuoc dien tu tu bac si ngay khi duoc ke**, de **chuan bi thuoc truoc khi benh nhan den quay duoc, giam thoi gian cho**. |
| US-A5-02 | La **Duoc si**, toi muon **tra cuu ton kho thuoc theo ten hoat chat, biet duoc va lo san xuat** trong thoi gian thuc, de **dam bao cap phat dung thuoc va dung lo**. |
| US-A5-03 | La **Thu kho Duoc**, toi muon **nhan canh bao tu dong khi thuoc sap het han (< 90 ngay) hoac ton kho xuong duoi nguong toi thieu**, de **kip thoi dat hang bo sung**. |
| US-A5-04 | La **Thu kho Duoc**, toi muon **lap phieu nhap kho tu nha cung cap voi day du thong tin lo, han dung, so luong**, de **truy xuat nguon goc thuoc khi can kiem tra**. |

### A6 - Ke toan / Thu ngan

| # | User Story |
|---|---|
| US-A6-01 | La **Thu ngan**, toi muon **tu dong tong hop chi phi kham, xet nghiem, thuoc, phau thuat thanh mot hoa don duy nhat**, de **benh nhan chi can thanh toan mot lan khi xuat vien**. |
| US-A6-02 | La **Thu ngan**, toi muon **xu ly thanh toan qua nhieu kenh (tien mat, VNPay, MoMo, the ngan hang)** trong cung mot giao dich, de **dap ung da dang nhu cau cua benh nhan**. |
| US-A6-03 | La **Ke toan**, toi muon **xuat bao cao doanh thu theo ngay, tuan, thang va theo tung dich vu/bac si**, de **phan tich hieu qua kinh doanh va lap bao cao tai chinh**. |
| US-A6-04 | La **Ke toan**, toi muon **in hoa don dien tu (VAT) dat chuan Nghi dinh 123/2020/ND-CP** truc tiep tu he thong, de **dam bao tuan thu quy dinh thue**. |

### A7 - Ky thuat vien XN/CDHA

| # | User Story |
|---|---|
| US-A7-01 | La **KTV Xet nghiem**, toi muon **nhan danh sach chi dinh xet nghiem tu bac si** theo thu tu uu tien, de **xu ly mau benh pham theo dung trinh tu va khong bo sot**. |
| US-A7-02 | La **KTV Xet nghiem**, toi muon **nhap ket qua xet nghiem truc tiep vao he thong hoac nhan tu dong tu may phan tich**, de **loai bo sai sot do nhap tay va rut ngan thoi gian tra ket qua**. |
| US-A7-03 | La **KTV CDHA**, toi muon **luu tru va truy xuat anh DICOM** qua he thong PACS tich hop, de **bac si doc anh tu bat ky may tram nao trong benh vien**. |
| US-A7-04 | La **KTV CDHA**, toi muon **dinh kem ban doc ket qua/mo ta hinh anh co chu ky dien tu** vao phieu chan doan, de **dam bao tinh phap ly va trach nhiem chuyen mon**. |

### A8 - Quan ly / Ban Giam doc

| # | User Story |
|---|---|
| US-A8-01 | La **Giam doc**, toi muon **xem dashboard tong hop thoi gian thuc** (so BN trong ngay, doanh thu, cong suat giuong), de **nam bat tinh hinh hoat dong benh vien ngay lap tuc**. |
| US-A8-02 | La **Quan ly**, toi muon **phe duyet danh muc thuoc va gia dich vu** tren he thong, de **kiem soat chi phi va dam bao tuan thu quy dinh cua Bo Y te**. |
| US-A8-03 | La **Quan ly**, toi muon **xem bao cao hieu suat cong viec cua tung bac si** (so ca kham, doanh thu, diem danh gia BN), de **danh gia nang luc va phan cong hop ly**. |
| US-A8-04 | La **Quan ly**, toi muon **quan ly hop dong, bang cap va chung chi hanh nghe cua nhan vien**, de **dam bao khong co nhan vien het han chung chi van dang hanh nghe**. |

### A9 - Quan tri he thong (Admin)

| # | User Story |
|---|---|
| US-A9-01 | La **Admin**, toi muon **tao va phan quyen tai khoan nguoi dung theo vai tro (RBAC)**, de **dam bao moi nguoi chi truy cap duoc du lieu thuoc pham vi cong viec**. |
| US-A9-02 | La **Admin**, toi muon **xem nhat ky kiem toan (audit log) cua moi thao tac tren he thong**, de **phat hien truy cap trai phep va dap ung yeu cau kiem tra tuan thu**. |
| US-A9-03 | La **Admin**, toi muon **cau hinh lich sao luu du lieu tu dong len cloud moi 24 gio**, de **dam bao du lieu khong bi mat khi hong hoc phan cung tai cho**. |
| US-A9-04 | La **Admin**, toi muon **nhan canh bao qua email/SMS khi he thong gap su co** (server down, disk full, ket noi DB loi), de **phan ung va khac phuc su co kip thoi**. |

---

## 5. Yeu cau chuc nang (Functional Requirements)

### M1 - Tiep nhan and Ho so Benh nhan (EMR/EHR)

| Ma | Ten yeu cau | Mo ta chi tiet | Uu tien |
|---|---|---|---|
| FR-M1-01 | Tao ho so benh nhan moi | He thong cho phep tao ho so BN moi voi thong tin: ho ten, ngay sinh, CCCD, dia chi, SDT, nhom mau, tien su di ung. Sinh ma BN duy nhat (BN-YYYYMMDD-XXXX). | Cao |
| FR-M1-02 | Tim kiem ho so benh nhan | Tim kiem theo ten (full-text), ma BN, CCCD, so dien thoai. Tra ket qua trong <= 3 giay voi >= 10.000 ho so. | Cao |
| FR-M1-03 | Xem lich su kham benh | Hien thi toan bo lich su kham, ke don, xet nghiem, nhap vien theo thu tu thoi gian. | Cao |
| FR-M1-04 | Phan luong OPD/IPD | He thong ho tro phan luong benh nhan vao khoa kham ngoai tru (OPD) hoac dieu tri noi tru (IPD). Gan phong va giuong cho BN noi tru. | Cao |
| FR-M1-05 | Benh an dien tu (TT 54) | Benh an dien tu day du theo cau truc Thong tu 54/2017/TT-BYT, ho tro chu ky so cua bac si ky duyet. | Cao |
| FR-M1-06 | Quan ly so thu tu | Tu dong phat so thu tu cho tung phong kham, hien thi tren man hinh TV tai khu cho. | Trung binh |

### M2 - Kham benh and Ke don (CDSS)

| Ma | Ten yeu cau | Mo ta chi tiet | Uu tien |
|---|---|---|---|
| FR-M2-01 | Ghi chep kham lam sang | Bac si nhap thong tin: ly do kham, trieu chung, kham thuc the, chan doan so bo va xac dinh theo ICD-10. | Cao |
| FR-M2-02 | Ke don thuoc dien tu | Ke don thuoc voi thong tin: ten thuoc, hoat chat, ham luong, duong dung, lieu dung, so ngay. Kiem tra tuong tac thuoc va di ung theo thoi gian thuc. | Cao |
| FR-M2-03 | CDSS co ban | Hien thi canh bao khi ke don: (1) tuong tac thuoc-thuoc nghiem trong, (2) thuoc chong chi dinh voi di ung BN, (3) lieu vuot muc khuyen cao. | Cao |
| FR-M2-04 | Chi dinh can lam sang | Bac si chi dinh xet nghiem va/hoac chan doan hinh anh truc tiep tu giao dien kham. Chi dinh duoc gui tu dong den M4 va M3. | Cao |
| FR-M2-05 | Ghi y lenh dieu duong | Bac si ghi y lenh (tiem thuoc, truyen dich, thay bang...) cho dieu duong thuc hien. Dieu duong xac nhan hoan thanh y lenh. | Trung binh |
| FR-M2-06 | Tom tat xuat vien | Tu dong tong hop thong tin tu ho so de tao tom tat xuat vien. Bac si xem xet, chinh sua va ky so. | Cao |

### M3 - Duoc and Quan ly Kho

| Ma | Ten yeu cau | Mo ta chi tiet | Uu tien |
|---|---|---|---|
| FR-M3-01 | Nhap kho thuoc | Tao phieu nhap kho tu nha cung cap voi: ten thuoc, so lo, ngay san xuat, han su dung, so luong, don gia, so hoa don VAT. | Cao |
| FR-M3-02 | Xuat kho cap phat | Xuat kho theo don thuoc dien tu da duoc duoc si duyet. Uu tien xuat theo nguyen tac FEFO (First Expired, First Out). | Cao |
| FR-M3-03 | Quan ly ton kho | Hien thi ton kho theo thoi gian thuc. Canh bao khi ton kho <= muc toi thieu. Bao cao ton kho cuoi ngay/tuan/thang. | Cao |
| FR-M3-04 | Canh bao het han | Tu dong canh bao thuoc het han trong vong 90 ngay. Khoa xuat kho thuoc da het han. | Cao |
| FR-M3-05 | Danh muc thuoc | Quan ly danh muc thuoc theo biet duoc, hoat chat, nhom duoc ly, nha san xuat, duong dung. | Cao |
| FR-M3-06 | Bao cao xuat-nhap-ton | Bao cao XNT theo ky (ngay, thang, quy). Ho tro xuat Excel va PDF. | Trung binh |

### M4 - Xet nghiem and CDHA (LIS/RIS/PACS)

| Ma | Ten yeu cau | Mo ta chi tiet | Uu tien |
|---|---|---|---|
| FR-M4-01 | Tiep nhan chi dinh | Nhan chi dinh tu M2, tao phieu xet nghiem/chi dinh CDHA voi ma so duy nhat va in nhan ma vach cho ong mau. | Cao |
| FR-M4-02 | Nhap ket qua xet nghiem | Nhap ket qua thu cong hoac nhan tu dong tu may phan tich qua giao thuc HL7. Hien thi chi so bat thuong bang mau sac. | Cao |
| FR-M4-03 | Quan ly anh DICOM (PACS) | Luu tru, truy xuat anh X-quang, CT, MRI, sieu am theo chuan DICOM 3.0. Ho tro trinh duyet anh DICOM tich hop. | Cao |
| FR-M4-04 | Tra ket qua dien tu | Ket qua XN/CDHA duoc gui tu dong vao ho so benh nhan tren M1 va thong bao cho bac si chi dinh. | Cao |
| FR-M4-05 | Bao cao thong ke XN | Thong ke so luong xet nghiem theo loai, theo KTV, theo ngay. Thoi gian tra ket qua trung binh (TAT). | Thap |

### M5 - Vien phi and Ke toan (Billing)

| Ma | Ten yeu cau | Mo ta chi tiet | Uu tien |
|---|---|---|---|
| FR-M5-01 | Tong hop chi phi | Tu dong tong hop toan bo chi phi phat sinh trong lan kham/dieu tri: tien kham, thuoc, xet nghiem, phau thuat, giuong benh. | Cao |
| FR-M5-02 | Thanh toan da kenh | Xu ly thanh toan qua: tien mat, VNPay QR, MoMo, the ngan hang (Visa/Mastercard/JCB), thanh toan tu App benh nhan. | Cao |
| FR-M5-03 | In hoa don dien tu | In hoa don dien tu dat chuan Nghi dinh 123/2020/ND-CP (co ma QR tra cuu). | Cao |
| FR-M5-04 | Quan ly tam ung and hoan tien | Ghi nhan tam ung khi nhap vien. Tu dong tinh so tien hoan lai hoac con phai tra khi xuat vien. | Cao |
| FR-M5-05 | Bao cao doanh thu | Bao cao doanh thu theo ngay, tuan, thang, quy, nam. Phan tich theo dich vu, theo bac si, theo khoa. | Cao |
| FR-M5-06 | Quan ly danh muc dich vu and gia | Quan ly danh muc dich vu voi gia theo tung doi tuong. Luu lich su thay doi gia. | Cao |

### M6 - Phau thuat and Phong mo (OR Scheduling)

| Ma | Ten yeu cau | Mo ta chi tiet | Uu tien |
|---|---|---|---|
| FR-M6-01 | Len lich phau thuat | Dat lich phau thuat voi thong tin: benh nhan, loai phau thuat, phong mo, ngay gio, e-kip phau thuat va gay me. | Cao |
| FR-M6-02 | Kiem tra xung dot lich | Canh bao tu dong khi co xung dot phong mo hoac bac si/gay me co lich trung. | Cao |
| FR-M6-03 | Ho so phau thuat | Ghi chep bien ban phau thuat: ky thuat thuc hien, thoi gian, bien chung (neu co). Luu vao EMR cua benh nhan. | Cao |
| FR-M6-04 | Theo doi hau phau | Ghi chep va theo doi tinh trang benh nhan sau mo trong phong hoi tinh (PACU). | Trung binh |

### M7 - Nhan su and Lich truc (HRM)

| Ma | Ten yeu cau | Mo ta chi tiet | Uu tien |
|---|---|---|---|
| FR-M7-01 | Ho so nhan vien | Quan ly ho so: thong tin ca nhan, bang cap, chung chi hanh nghe (so, ngay het han), hop dong lao dong. | Cao |
| FR-M7-02 | Lich truc and Phan cong | Lap lich truc theo ca (sang/chieu/toi/dem) cho bac si va dieu duong. Ho tro keo-tha tren giao dien lich. | Cao |
| FR-M7-03 | Canh bao het han chung chi | Tu dong canh bao khi chung chi hanh nghe cua nhan vien con <= 60 ngay het han. | Cao |
| FR-M7-04 | Bao cao nhan su | Thong ke so ca truc, so BN kham/bac si, ngay phep, ngay nghi om. | Trung binh |

### M8 - Cong Benh nhan / App di dong

| Ma | Ten yeu cau | Mo ta chi tiet | Uu tien |
|---|---|---|---|
| FR-M8-01 | Dat lich hen online | Benh nhan chon chuyen khoa, bac si, ngay va khung gio kham. Xac nhan qua OTP SMS/email. | Cao |
| FR-M8-02 | Nhac lich hen | Gui thong bao Push va SMS nhac lich hen truoc 24 gio va 2 gio. | Cao |
| FR-M8-03 | Xem ket qua and don thuoc | Benh nhan xem ket qua XN, anh CDHA va don thuoc dien tu cua minh sau khi duoc tra ket qua. | Cao |
| FR-M8-04 | Thanh toan online | Thanh toan vien phi qua App bang VNPay, MoMo. Nhan hoa don dien tu qua email. | Cao |
| FR-M8-05 | Lich su kham | Xem danh sach cac lan kham, chan doan va don thuoc trong qua khu. | Trung binh |


---

## 6. So do Use Case (Mermaid)

> So do Use Case tong the he thong Smart Hospital, phan nhom theo Module.

```mermaid
graph TB
    BN(["Benh nhan A1"])
    LT(["Le tan A2"])
    BS(["Bac si A3"])
    DU(["Dieu duong A4"])
    DS(["Duoc si A5"])
    KT(["Ke toan A6"])
    KTV(["KTV XN-CDHA A7"])
    QL(["Quan ly A8"])
    AD(["Admin A9"])

    subgraph M1["M1 - Tiep nhan & Ho so Benh nhan"]
        UC101["Tao ho so BN moi"]
        UC102["Tim kiem ho so BN"]
        UC103["Xem lich su kham"]
        UC104["Phan luong OPD / IPD"]
        UC105["Benh an dien tu TT54"]
    end

    subgraph M2["M2 - Kham benh & Ke don"]
        UC201["Ghi chep kham lam sang"]
        UC202["Chan doan ICD-10"]
        UC203["Ke don thuoc dien tu"]
        UC204["Canh bao tuong tac thuoc CDSS"]
        UC205["Chi dinh XN / CDHA"]
        UC206["Ghi y lenh dieu duong"]
    end

    subgraph M3["M3 - Duoc & Quan ly Kho"]
        UC301["Nhap kho thuoc"]
        UC302["Xuat kho cap phat don"]
        UC303["Tra cuu ton kho"]
        UC304["Canh bao het han va ton thap"]
    end

    subgraph M4["M4 - Xet nghiem & CDHA"]
        UC401["Tiep nhan chi dinh XN-CDHA"]
        UC402["Nhap ket qua xet nghiem"]
        UC403["Luu va xem anh DICOM"]
        UC404["Tra ket qua dien tu"]
    end

    subgraph M5["M5 - Vien phi & Ke toan"]
        UC501["Tong hop chi phi lan kham"]
        UC502["Thanh toan da kenh"]
        UC503["In hoa don dien tu"]
        UC504["Bao cao doanh thu"]
    end

    subgraph M6["M6 - Phau thuat & Phong mo"]
        UC601["Len lich phau thuat"]
        UC602["Phan cong e-kip mo"]
        UC603["Ghi bien ban phau thuat"]
    end

    subgraph M7["M7 - Nhan su & Lich truc"]
        UC701["Quan ly ho so nhan vien"]
        UC702["Lap va xem lich truc"]
        UC703["Canh bao het han chung chi"]
    end

    subgraph M8["M8 - Cong Benh nhan & App"]
        UC801["Dat lich hen online"]
        UC802["Nhan thong bao nhac lich"]
        UC803["Xem ket qua va don thuoc"]
        UC804["Thanh toan vien phi online"]
    end

    BN --- UC801
    BN --- UC802
    BN --- UC803
    BN --- UC804
    LT --- UC101
    LT --- UC102
    LT --- UC104
    LT --- UC501
    BS --- UC201
    BS --- UC202
    BS --- UC203
    BS --- UC204
    BS --- UC205
    BS --- UC103
    BS --- UC105
    BS --- UC601
    BS --- UC602
    BS --- UC603
    DU --- UC206
    DU --- UC103
    DU --- UC702
    DS --- UC301
    DS --- UC302
    DS --- UC303
    DS --- UC304
    KT --- UC501
    KT --- UC502
    KT --- UC503
    KT --- UC504
    KTV --- UC401
    KTV --- UC402
    KTV --- UC403
    KTV --- UC404
    QL --- UC504
    QL --- UC701
    QL --- UC703
    AD --- UC701
    AD --- UC101
```

---

## 7. So do ERD (Mermaid erDiagram)

> So do thuc the - quan he cho Smart Hospital. Dinh nghia ro khoa chinh (PK), khoa ngoai (FK) va quan he 1-N, N-N.

```mermaid
erDiagram

    PATIENT {
        int patient_id PK
        string patient_code
        string full_name
        date date_of_birth
        string gender
        string id_card_number
        string phone_number
        string email
        string address
        string blood_type
        text allergy_notes
        datetime created_at
    }

    DOCTOR {
        int doctor_id PK
        int user_id FK
        string doctor_code
        string full_name
        string specialty
        string license_number
        date license_expiry
        string degree
        boolean is_active
    }

    DEPARTMENT {
        int department_id PK
        string dept_name
        string dept_code
        int head_doctor_id FK
    }

    APPOINTMENT {
        int appointment_id PK
        int patient_id FK
        int doctor_id FK
        int department_id FK
        datetime scheduled_time
        string status
        string visit_type
        string chief_complaint
        string source
        datetime created_at
    }

    MEDICAL_RECORD {
        int record_id PK
        int patient_id FK
        int doctor_id FK
        int appointment_id FK
        date visit_date
        text chief_complaint
        text clinical_exam
        text vital_signs
        string diagnosis_code
        text diagnosis_name
        text treatment_plan
        text discharge_summary
        string record_type
        string status
        string digital_signature
        datetime signed_at
    }

    PRESCRIPTION {
        int prescription_id PK
        int record_id FK
        int doctor_id FK
        int patient_id FK
        datetime prescribed_at
        string status
        text notes
        int dispensed_by FK
        datetime dispensed_at
    }

    PRESCRIPTION_ITEM {
        int item_id PK
        int prescription_id FK
        int medicine_id FK
        string dosage
        string frequency
        int duration_days
        int quantity
        string route
        text instructions
    }

    MEDICINE {
        int medicine_id PK
        string medicine_code
        string brand_name
        string generic_name
        string strength
        string dosage_form
        string drug_class
        string manufacturer
        string registration_no
        boolean is_active
    }

    INVENTORY {
        int inventory_id PK
        int medicine_id FK
        string batch_number
        date manufacture_date
        date expiry_date
        int quantity_in_stock
        int min_stock_level
        decimal unit_price
        datetime last_updated
    }

    STOCK_TRANSACTION {
        int transaction_id PK
        int medicine_id FK
        int inventory_id FK
        string trans_type
        int quantity
        string reference_doc
        int performed_by FK
        datetime trans_date
    }

    LAB_ORDER {
        int lab_order_id PK
        int record_id FK
        int patient_id FK
        int ordered_by FK
        datetime ordered_at
        string status
        string priority
    }

    LAB_TEST {
        int test_id PK
        int lab_order_id FK
        string test_code
        string test_name
        string test_category
        string sample_type
        text result_value
        string unit
        string reference_range
        string abnormal_flag
        int performed_by FK
        datetime resulted_at
    }

    IMAGING_ORDER {
        int imaging_id PK
        int record_id FK
        int patient_id FK
        int ordered_by FK
        string modality
        string body_part
        string status
        string dicom_study_uid
        text radiologist_report
        datetime ordered_at
        datetime reported_at
    }

    INVOICE {
        int invoice_id PK
        int patient_id FK
        int record_id FK
        string invoice_number
        decimal subtotal
        decimal discount
        decimal tax_amount
        decimal total_amount
        decimal paid_amount
        decimal balance_due
        string status
        datetime issued_at
        datetime paid_at
    }

    PAYMENT {
        int payment_id PK
        int invoice_id FK
        decimal amount
        string payment_method
        string transaction_ref
        string status
        datetime payment_time
    }

    INVOICE_ITEM {
        int inv_item_id PK
        int invoice_id FK
        string service_type
        string item_name
        int quantity
        decimal unit_price
        decimal total_price
    }

    STAFF {
        int staff_id PK
        int user_id FK
        int department_id FK
        string staff_code
        string full_name
        string role
        date hire_date
        boolean is_active
    }

    OPERATING_ROOM_SCHEDULE {
        int or_schedule_id PK
        int patient_id FK
        int record_id FK
        string surgery_name
        string surgery_type
        int surgeon_id FK
        int anesthesiologist_id FK
        datetime scheduled_start
        datetime scheduled_end
        string status
        text operative_notes
    }

    USER_ACCOUNT {
        int user_id PK
        string username
        string password_hash
        string role
        boolean is_active
        datetime last_login
    }

    AUDIT_LOG {
        int log_id PK
        int user_id FK
        string action
        string table_name
        int record_id
        text old_value
        text new_value
        string ip_address
        datetime timestamp
    }

    PATIENT ||--o{ APPOINTMENT : "dat lich"
    PATIENT ||--o{ MEDICAL_RECORD : "co ho so kham"
    PATIENT ||--o{ PRESCRIPTION : "duoc ke don"
    PATIENT ||--o{ INVOICE : "thanh toan"
    PATIENT ||--o{ LAB_ORDER : "co chi dinh XN"
    PATIENT ||--o{ IMAGING_ORDER : "co chi dinh CDHA"
    PATIENT ||--o{ OPERATING_ROOM_SCHEDULE : "len lich mo"
    DOCTOR ||--o{ APPOINTMENT : "tiep nhan"
    DOCTOR ||--o{ MEDICAL_RECORD : "lap benh an"
    DOCTOR ||--o{ PRESCRIPTION : "ke don"
    DOCTOR ||--o{ OPERATING_ROOM_SCHEDULE : "thuc hien phau thuat"
    DEPARTMENT ||--o{ APPOINTMENT : "thuoc khoa"
    DEPARTMENT ||--o{ STAFF : "co nhan vien"
    APPOINTMENT ||--o| MEDICAL_RECORD : "tao ra ho so"
    MEDICAL_RECORD ||--o{ PRESCRIPTION : "chua don thuoc"
    MEDICAL_RECORD ||--o{ LAB_ORDER : "chua chi dinh XN"
    MEDICAL_RECORD ||--o{ IMAGING_ORDER : "chua chi dinh CDHA"
    MEDICAL_RECORD ||--o| INVOICE : "sinh ra hoa don"
    PRESCRIPTION ||--o{ PRESCRIPTION_ITEM : "gom cac dong thuoc"
    PRESCRIPTION_ITEM }o--|| MEDICINE : "chi dinh thuoc"
    MEDICINE ||--o{ INVENTORY : "luu kho theo lo"
    MEDICINE ||--o{ STOCK_TRANSACTION : "co giao dich kho"
    INVENTORY ||--o{ STOCK_TRANSACTION : "theo doi lo hang"
    LAB_ORDER ||--o{ LAB_TEST : "gom cac xet nghiem"
    INVOICE ||--o{ INVOICE_ITEM : "gom cac dong chi phi"
    INVOICE ||--o{ PAYMENT : "co cac lan thanh toan"
    USER_ACCOUNT ||--o| STAFF : "tai khoan he thong"
    USER_ACCOUNT ||--o| DOCTOR : "tai khoan bac si"
    USER_ACCOUNT ||--o{ AUDIT_LOG : "ghi nhat ky"
```


---

## 8. Yeu cau phi chuc nang (Non-Functional Requirements)

### 8.1 Hieu nang (Performance)

| Ma | Yeu cau | Chi so do luong |
|---|---|---|
| NFR-P-01 | Thoi gian phan hoi trang | Trang web tai trong <= 2 giay voi ket noi LAN 100 Mbps |
| NFR-P-02 | Tim kiem ho so benh nhan | Tra ket qua trong <= 3 giay voi co so du lieu >= 100.000 ho so |
| NFR-P-03 | Dong thoi nguoi dung | He thong ho tro >= 100 nguoi dung dong thoi khong suy giam hieu nang |
| NFR-P-04 | Thoi gian dong bo cloud | Du lieu duoc dong bo tu on-premise len cloud trong <= 5 phut sau khi phat sinh |
| NFR-P-05 | Kha dung he thong | Uptime >= 99.5% moi thang (tuong duong <= 3.6 gio downtime/thang). Du phong offline mode cho chuc nang loi khi mat internet |

### 8.2 Bao mat (Security)

#### 8.2.1 Xac thuc & Phan quyen

| Ma | Yeu cau |
|---|---|
| NFR-S-01 | Xac thuc da yeu to (MFA/OTP) bat buoc cho tai khoan Bac si, Admin va Quan ly |
| NFR-S-02 | Phan quyen theo vai tro (RBAC - Role-Based Access Control) chi tiet den tung chuc nang |
| NFR-S-03 | Phien dang nhap (session) tu dong het han sau 30 phut khong hoat dong |
| NFR-S-04 | Khoa tai khoan tu dong sau 5 lan dang nhap sai lien tiep |

#### 8.2.2 Ma hoa du lieu

| Ma | Yeu cau |
|---|---|
| NFR-S-05 | Toan bo du lieu truyen tai ma hoa TLS 1.3 (HTTPS bat buoc) |
| NFR-S-06 | Du lieu nhay cam (so CCCD, tien su benh, di ung) ma hoa AES-256 khi luu tru (at-rest encryption) |
| NFR-S-07 | Mat khau nguoi dung luu dang hash bcrypt (cost factor >= 12) |
| NFR-S-08 | Anh DICOM va ket qua XN duoc ma hoa va luu tru rieng biet voi quyen truy cap kiem soat |

#### 8.2.3 Tuan thu phap ly Viet Nam

| Ma | Yeu cau | Tham chieu |
|---|---|---|
| NFR-S-09 | Benh an dien tu co chu ky so cua bac si theo dung dinh dang quy dinh | Thong tu 54/2017/TT-BYT |
| NFR-S-10 | Du lieu benh nhan phai duoc luu tru tai Viet Nam (data residency) | Nghi dinh 13/2023/ND-CP |
| NFR-S-11 | Thoi gian luu tru benh an dien tu toi thieu 10 nam sau khi benh nhan xuat vien | Thong tu 54/2017/TT-BYT Dieu 20 |
| NFR-S-12 | He thong phai co tinh nang xuat bao cao cho So Y te / Bo Y te theo mau quy dinh | Thong tu 41/2011/TT-BYT |

#### 8.2.4 Kiem toan & Giam sat

| Ma | Yeu cau |
|---|---|
| NFR-S-13 | Ghi nhat ky kiem toan (audit log) khong the xoa/chinh sua cho moi thao tac: xem, tao, cap nhat, xoa du lieu benh nhan |
| NFR-S-14 | Nhat ky ghi nhan: thoi gian, user, IP, hanh dong, du lieu truoc/sau thay doi |
| NFR-S-15 | Giam sat xam nhap (IDS) va canh bao bat thuong theo thoi gian thuc |

### 8.3 Kha nang mo rong (Scalability & Maintainability)

| Ma | Yeu cau |
|---|---|
| NFR-SC-01 | **Kien truc Modular**: Cac module M1-M8 doc lap, co the bat/tat, nang cap ma khong anh huong den toan he thong |
| NFR-SC-02 | **Horizontal Scaling**: He thong ho tro them server/node xu ly ma khong can thay doi code khi nhu cau tang |
| NFR-SC-03 | **Mo rong chuyen khoa**: Them chuyen khoa moi, phong kham moi, chi nhanh moi thong qua giao dien cau hinh, khong can lap trinh lai |
| NFR-SC-04 | **API chuan HL7 FHIR R4**: Cung cap RESTful API chuan HL7 FHIR de tich hop voi thiet bi y te va he thong ben thu ba |
| NFR-SC-05 | **Co so du lieu**: Ho tro PostgreSQL voi phan vung (partitioning) theo nam cho bang lich su kham |

### 8.4 Kha nang su dung (Usability)

| Ma | Yeu cau |
|---|---|
| NFR-U-01 | Giao dien nguoi dung hoan toan bang tieng Viet, ho tro font chu Unicode day du |
| NFR-U-02 | Nhan vien moi co the thuc hien thao tac co ban (tiep nhan BN, ke don) sau toi da 4 gio dao tao |
| NFR-U-03 | Giao dien responsive, ho tro may tinh ban, may tinh bang va dien thoai di dong |
| NFR-U-04 | App di dong ho tro iOS 14+ va Android 10+ |

### 8.5 Sao luu & Phuc hoi (Backup & Recovery)

| Ma | Yeu cau |
|---|---|
| NFR-BR-01 | **RPO (Recovery Point Objective)**: Khong mat qua 1 gio du lieu trong truong hop su co |
| NFR-BR-02 | **RTO (Recovery Time Objective)**: Phuc hoi he thong hoan toan trong <= 4 gio |
| NFR-BR-03 | Sao luu tu dong hang ngay len cloud, luu giu 30 ngay gan nhat va 12 ban sao luu cuoi thang |
| NFR-BR-04 | Kiem tra khoi phuc (restore drill) bat buoc moi 6 thang mot lan |

---

*--- Het tai lieu SRS v1.0 ---*

> **Ghi chu:** Tai lieu nay duoc lap dua tren thong tin khao sat thu thap ngay 17/07/2026.
> Cac yeu cau can duoc xac nhan lai voi Ban Giam doc benh vien va doi ngu lam sang
> truoc khi chuyen sang giai doan thiet ke kien truc chi tiet va lap trinh.
