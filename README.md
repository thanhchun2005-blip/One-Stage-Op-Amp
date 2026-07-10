# Báo cáo môn học: Thiết kế vi mạch tương tự (Analog IC Design)
## Đề tài: Thiết kế mạch khuếch đại thuật toán một tầng (One-Stage Op-Amp)

---

### **Thông tin chung**
* **Giảng viên hướng dẫn:** PGS.TS Võ Minh Huân
* **Sinh viên thực hiện (Nhóm):**
  1. **Nguyễn Thành Trung** - MSSV: `23119117`
  2. **Nguyễn Đức Phương** - MSSV: `23119097`
  3. **Ngô Quốc Tiến** - MSSV: `23119112`
* **Thời gian thực hiện:** Tháng 04 năm 2026
* **Đơn vị:** Khoa Điện - Điện tử, Trường Đại học Công nghệ Kỹ thuật Thành phố Hồ Chí Minh (HUTECH)

---

## **Mục lục**
1. [Giới thiệu](#1-giới-thiệu)
   * [1.1 Mạch khuếch đại thuật toán (Op-Amp)](#11-mạch-khuếch-đại-thuật-toán-operational-amplifier---op-amp)
   * [1.2 Transistor MOSFET](#12-transistor-mosfet)
2. [Yêu cầu thiết kế](#2-yêu-cầu-thiết-kế)
   * [2.1 Mạch khuếch đại một tầng (Single Stage Op-Amp)](#21-thiết-kế-mạch-khuếch-đại-1-tầng-single-stage-opamp)
   * [2.2 Cấu trúc mạch chi tiết](#22-cấu-trúc-mạch)
   * [2.3 Thông số yêu cầu thiết kế](#23-thông-số)
3. [Thiết kế & Tính toán lý thuyết](#3-thiết- kế)
   * [3.1 Các bước tính toán chi tiết](#31-tính-toán-thiết-kế)
   * [3.2 Bảng kết quả tổng hợp kích thước transistor](#32-bảng-kết-quả-tổng-hợp)
4. [Mô phỏng & Kiểm chứng (Cadence Virtuoso)](#4-mô-phỏng-và-kiểm-chứng)
   * [4.1 Sơ đồ mạch nguyên lý (Schematic)](#41-mô-phỏng-thiết-kế-và-thông-số-đã-tính)
   * [4.2 So sánh kết quả mô phỏng lý thuyết](#42-so-sánh-kết-quả-với-lý-thuyết)
   * [4.3 Hiệu chỉnh thiết kế để tối ưu hóa](#43-hiệu-chỉnh-thiết-kế)
   * [4.4 Kết quả sau hiệu chỉnh](#44-kết-quả-hiệu-chỉnh)
5. [Tài liệu tham khảo](#tài-liệu-tham-khảo)

---

## **1. Giới thiệu**

### **1.1 Mạch khuếch đại thuật toán (Operational Amplifier - Op-Amp)**

Mạch khuếch đại thuật toán (Op-Amp) là một mạch tích hợp (IC) tương tự có hệ số khuếch đại điện áp rất lớn. Nó là khối xây dựng cơ bản trong hầu hết các hệ thống xử lý tín hiệu tương tự như bộ khuếch đại, bộ lọc hoạt động, bộ so sánh và hệ thống điều khiển tự động.

<p align="center">
  <img src="images/image1.png" alt="Ký hiệu Op-Amp" width="400"/>
  <br>
  <em>Hình 1: Ký hiệu khối của mạch khuếch đại thuật toán (Op-Amp)</em>
</p>

Một Op-Amp lý tưởng có 3 cực chính:
* **Đầu vào không đảo (Non-inverting input):** Ký hiệu $V^+$
* **Đầu vào đảo (Inverting input):** Ký hiệu $V^-$
* **Đầu ra (Output):** Ký hiệu $V_{out}$

Nguyên lý hoạt động cơ bản dựa trên việc khuếch đại hiệu điện áp giữa hai đầu vào:
$$V_{out} = A_v \times (V^+ - V^-)$$
Trong đó $A_v$ là hệ số khuếch đại vòng hở (thường rất lớn).

---

### **1.2 Transistor MOSFET**

#### **1.2.1 Cấu tạo**
MOSFET (Metal-Oxide-Semiconductor Field-Effect Transistor) là transistor hiệu ứng trường phân cực bằng điện áp. Cấu trúc gồm ba cực chính: **Gate (G)**, **Source (S)**, và **Drain (D)**. Giữa cực Gate và kênh dẫn được cách điện bằng một lớp oxide cực mỏng ($SiO_2$), khiến dòng điện đi vào cực Gate gần như bằng không ($I_G \approx 0$).

#### **1.2.2 Nguyên lý hoạt động**
* Khi điện áp cực Gate $V_{GS}$ nhỏ hơn điện áp ngưỡng $V_{TH}$, kênh dẫn không được hình thành, transistor ở trạng thái khóa (**OFF**).
* Khi điện áp $V_{GS} > V_{TH}$, một trường điện từ xuất hiện bên dưới lớp cách điện Gate làm hút các hạt mang điện tự do tạo thành kênh dẫn nối liền giữa cực Source và cực Drain, cho phép dòng điện $I_D$ chạy qua (**ON**).

#### **1.2.3 MOSFET kênh N (NMOSFET)**
Dẫn điện khi $V_{GS} > V_{THn}$ (điện áp ngưỡng dương). Hạt tải điện chủ yếu là electron chạy từ cực Source sang cực Drain (dòng điện quy ước $I_D$ chạy từ Drain về Source).

#### **1.2.4 MOSFET kênh P (PMOSFET)**
Dẫn điện khi $V_{GS} < V_{THp}$ (điện áp ngưỡng âm, hay $|V_{GS}| > |V_{THp}|$). Hạt tải điện là lỗ trống chạy từ cực Source sang cực Drain.

---

## **2. Yêu cầu thiết kế**

### **2.1 Thiết kế Mạch khuếch đại 1 tầng (Single Stage Op-Amp)**

Single Stage Op-Amp là kiến trúc khuếch đại đơn giản nhất, thường được xây dựng từ cặp vi sai ngõ vào nối với tải gương dòng điện. Đây là kiến trúc cơ bản và rất phổ biến trong thiết kế vi mạch tương tự nhờ các đặc tính:

* **Ưu điểm:**
  * Cấu trúc đơn giản, dễ tính toán phân tích và kiểm soát.
  * Chỉ có một cực (pole) chủ đạo ở đầu ra nên độ ổn định pha rất cao, dễ bù tần số.
  * Tiêu thụ công suất thấp.
* **Nhược điểm:**
  * Độ lợi DC ($A_v$) không quá cao (thường $< 50\text{ dB}$).
  * Dải điện áp ngõ ra (Output Swing) bị giới hạn hơn các cấu trúc đa tầng.

---

### **2.2 Cấu trúc mạch**

Mạch Single Stage Op-Amp sử dụng trong đề tài này là **Cặp vi sai đầu vào NMOS tích hợp tải gương dòng điện PMOS** cùng với nguồn dòng đuôi $I_{SS}$ phân cực.

<p align="center">
  <img src="images/image2.png" alt="Sơ đồ khối Single Stage Op-Amp" width="500"/>
  <br>
  <em>Hình 2: Sơ đồ nguyên lý của cặp vi sai ngõ vào với tải gương dòng điện (Differential Pair with Current Mirror Load)</em>
</p>

Các thành phần chính trong sơ đồ nguyên lý:
1. **Cặp vi sai ngõ vào (M1, M2):** Transistor NMOS đối xứng chịu trách nhiệm nhận tín hiệu điện áp vi sai $V_{in}^+$ và $V_{in}^-$ và chuyển đổi chúng thành tín hiệu dòng điện.
2. **Tải gương dòng điện (M3, M4):** Transistor PMOS đóng vai trò là tải tích cực, trong đó M3 được kết nối dạng diode để sao chép dòng điện sang nhánh M4. Việc này giúp tổng hợp dòng điện từ hai nhánh về nút ngõ ra $V_{out}$ duy nhất (chuyển đổi từ vi sai sang đơn cực).
3. **Mạch gương dòng phân cực đuôi (M5, M6):** Tạo ra nguồn dòng đuôi $I_{SS}$ cấp cho cặp vi sai. Transistor M5 (diode-connected) nhận dòng tham chiếu $I_{ref}$ và gương qua M6 để duy trì dòng phân cực ổn định.
4. **Tụ tải ($C_L$):** Tụ điện kết nối tại ngõ ra $V_{out}$, mô phỏng tải của tầng tiếp theo hoặc thiết kế đo đạc.

#### **2.2.1 Tầng khuếch đại vi sai có tải gương dòng điện**
Khi tín hiệu vi sai $V_{in} = V_{in}^+ - V_{in}^-$ biến thiên, dòng điện qua M1 và M2 thay đổi ngược chiều nhau. Nhờ gương dòng M3-M4 chuyển dòng từ nhánh M1 sang, dòng điện tín hiệu được cộng dồn tại nút đầu ra $V_{out}$, tạo ra sự biến thiên điện áp lớn trên tụ tải $C_L$.

#### **2.2.2 Nguyên lý hoạt động tổng thể**
* **Trạng thái $V_{in} > 0$ ($V_{in}^+ > V_{in}^-$):**
  * Dòng điện qua M1 ($I_{D1}$) tăng $\rightarrow$ Dòng qua M3 tăng $\rightarrow$ Dòng qua M4 ($I_{D4}$) tăng.
  * Dòng điện qua M2 ($I_{D2}$) giảm do tổng dòng $I_{SS}$ không đổi.
  * Khi đó $I_{D4} > I_{D2}$, dòng dư thừa sẽ nạp vào tụ $C_L$, làm điện áp đầu ra $V_{out}$ tăng lên.
* **Trạng thái $V_{in} < 0$ ($V_{in}^+ < V_{in}^-$):**
  * Dòng qua M1 giảm $\rightarrow$ Dòng qua M4 giảm.
  * Dòng qua M2 tăng.
  * Khi đó $I_{D2} > I_{D4}$, dòng điện được xả từ tụ $C_L$ về đất qua M2, làm điện áp đầu ra $V_{out}$ giảm xuống.

Công thức tính hệ số khuếch đại điện áp vòng hở (DC open-loop gain):
$$A_v = -gm_{1,2} \times (r_{o2} \parallel r_{o4})$$
Trong đó:
* $gm_{1,2}$: Hỗ dẫn của NMOS ngõ vào M1, M2.
* $r_{o2}, r_{o4}$: Điện trở ra của M2 và M4.

---

### **2.3 Thông số**

Dưới đây là bảng các chỉ tiêu thiết kế đặt ra dựa trên công nghệ CMOS $0.5\text{ µm}$:

| Thông số | Giá trị | Giải thích & Lý do chọn |
| :--- | :--- | :--- |
| **$A_v$** | $> 80$ (~ $38\text{ dB}$) | Đảm bảo hệ số khuếch đại vòng hở đủ lớn để hoạt động ổn định khi hồi tiếp âm. |
| **ICMR** | $1\text{ V} < V_{ICM} < 2.7\text{ V}$ | Input Common-Mode Range. Khoảng điện áp đầu vào chung mà các transistor vẫn hoạt động trong vùng bão hòa. |
| **GB** | $10\text{ MHz}$ | Gain-Bandwidth Product. Băng thông tần số cắt của mạch. |
| **SR** | $5\text{ V/µs}$ | Slew Rate. Tốc độ đáp ứng đầu ra khi có sự thay đổi điện áp lớn đột ngột. |
| **$VDD$** | $3\text{ V}$ | Điện áp nguồn cung cấp định mức cho công nghệ CMOS 0.5µm. |
| **$V_{THn}$** | $0.7\text{ V}$ | Điện áp ngưỡng của transistor NMOS. |
| **$V_{THp}$** | $-0.8\text{ V}$ | Điện áp ngưỡng của transistor PMOS. |
| **$K_n$** | $134\text{ µA/V}^2$ | Hằng số dòng NMOS ($K_n = \mu_n C_{ox}$). |
| **$K_p$** | $38\text{ µA/V}^2$ | Hằng số dòng PMOS ($K_p = \mu_p C_{ox}$). |
| **$C_L$** | $5\text{ pF}$ | Tụ điện tải mô phỏng ở ngõ ra. |

<p align="center">
  <img src="images/image3.png" alt="Thông số công nghệ" width="550"/>
  <br>
  <em>Hình 3: Bảng thông số công nghệ 0.5µm dùng trong tính toán</em>
</p>

---

## **3. Thiết kế**

### **3.1 Tính toán thiết kế**

Dưới đây là tiến trình tính toán kích thước hình học ($W/L$) của các transistor trong mạch:

#### **Bước 1: Tính dòng điện đuôi $I_{SS}$**
Dòng điện đuôi được xác định thông qua yêu cầu Slew Rate ($SR$) và tụ tải $C_L$:
$$I_{SS} = SR \times C_L = 5\text{ V/µs} \times 5\text{ pF} = 25\text{ µA}$$

#### **Bước 2: Tính thông số hỗ dẫn $gm$ và tỷ số kích thước $(W/L)_{1,2}$**
Băng thông cắt đơn vị được liên hệ với $gm$ của cặp vi sai ngõ vào:
$$gm = gm_1 = gm_2 = 2\pi \times GB \times C_L = 2\pi \times 10\text{ MHz} \times 5\text{ pF} = 100\pi\text{ µS} \approx 314.16\text{ µS}$$

Ta có công thức liên hệ dòng điện phân cực nhánh $I_{D1} = I_{D2} = \frac{I_{SS}}{2} = 12.5\text{ µA}$:
$$gm = \sqrt{2 \cdot K_n \cdot \left(\frac{W}{L}\right)_{1,2} \cdot I_{D1}}$$
$$\Rightarrow \left(\frac{W}{L}\right)_{1,2} = \frac{gm^2}{2 \cdot K_n \cdot I_{D1}} = \frac{(314.16 \times 10^{-6})^2}{2 \times 134 \times 10^{-6} \times 12.5 \times 10^{-6}} \approx 29.46$$
Chọn chiều dài kênh tối thiểu $L_1 = L_2 = 0.5\text{ µm}$:
$$W_1 = W_2 = 29.46 \times 0.5\text{ µm} \approx 14.7\text{ µm}$$

#### **Bước 3: Tính tỷ số kích thước $(W/L)_{3,4}$ của tải gương PMOS**
Từ giới hạn ICMR ngõ vào cực đại ($V_{ICM,max} = 2.7\text{ V}$):
$$V_{ICM,max} = VDD - V_{SD3} + V_{THn} = VDD - \left(\sqrt{\frac{2 \cdot I_{D3}}{K_p \cdot (W/L)_{3,4}}} + |V_{THp}|\right) + V_{THn}$$
Thay số vào phương trình:
$$2.7 = 3 - \left(V_{ov3} + 0.8\right) + 0.7 \Rightarrow V_{ov3} = 0.2\text{ V}$$
Ta tính được tỷ số kích thước:
$$\left(\frac{W}{L}\right)_{3,4} = \frac{2 \cdot I_{D3}}{K_p \cdot V_{ov3}^2} = \frac{2 \times 12.5 \times 10^{-6}}{38 \times 10^{-6} \times (0.2)^2} \approx 16.45$$
Chọn chiều dài kênh $L_3 = L_4 = 0.5\text{ µm}$:
$$W_3 = W_4 = 16.45 \times 0.5\text{ µm} \approx 8.225\text{ µm}$$

#### **Bước 4: Tính tỷ số kích thước $(W/L)_{5,6}$ của gương dòng đuôi**
Từ giới hạn ICMR ngõ vào cực tiểu ($V_{ICM,min} = 1\text{ V}$):
$$V_{ICM,min} = V_{DS5} + V_{GS1} = V_{DS5} + V_{ov1} + V_{THn}$$
Với $V_{ov1} = \sqrt{\frac{2 \cdot I_{D1}}{K_n \cdot (W/L)_{1,2}}} = \sqrt{\frac{2 \times 12.5}{134 \times 29.46}} \approx 0.08\text{ V}$.
$$\Rightarrow V_{GS1} = 0.08 + 0.7 = 0.78\text{ V}$$
$$\Rightarrow V_{DS5} = V_{ov5} = V_{ICM,min} - V_{GS1} = 1 - 0.78 = 0.22\text{ V}$$
Tính kích thước cho nguồn dòng đuôi M5, M6:
$$\left(\frac{W}{L}\right)_{5,6} = \frac{2 \cdot I_{SS}}{K_n \cdot V_{ov5}^2} = \frac{2 \times 25 \times 10^{-6}}{134 \times 10^{-6} \times (0.22)^2} \approx 7.7$$
Chọn chiều dài kênh $L_5 = L_6 = 0.5\text{ µm}$:
$$W_5 = W_6 = 7.7 \times 0.5\text{ µm} \approx 3.85\text{ µm}$$

#### **Bước 5: Kiểm tra độ lợi DC $A_v$ thiết kế lý thuyết**
Xét hệ số điều chế chiều dài kênh $\lambda_n = 0.1\text{ V}^{-1}$, $\lambda_p = 0.2\text{ V}^{-1}$:
$$r_{on} = \frac{1}{\lambda_n I_D} = \frac{1}{0.1 \times 12.5\text{ µA}} = 800\text{ k}\Omega$$
$$r_{op} = \frac{1}{\lambda_p I_D} = \frac{1}{0.2 \times 12.5\text{ µA}} = 400\text{ k}\Omega$$
Điện trở đầu ra tổng hợp:
$$R_{out} = r_{on} \parallel r_{op} = 800\text{ k}\Omega \parallel 400\text{ k}\Omega \approx 266.7\text{ k}\Omega$$
Độ lợi điện áp vòng hở lý thuyết:
$$A_v = -gm \times R_{out} = -314.16\text{ µS} \times 266.7\text{ k}\Omega \approx -83.78 \text{ (~ } 38.46\text{ dB)}$$
(Đạt yêu cầu đặt ra ban đầu $A_v > 80$).

#### **Bước 6: Tính toán dải điện áp ngõ ra ($V_{out,min}$ và $V_{out,max}$)**
Để đảm bảo tất cả các transistor hoạt động ổn định trong vùng bão hòa:
* **Cực đại ngõ ra ($V_{out,max}$):** Transistor PMOS M4 phải giữ ở vùng bão hòa ($V_{SD4} > |V_{ov4}|$).
  $$V_{out,max} = VDD - V_{ov4} = 3\text{ V} - 0.2\text{ V} = 2.8\text{ V}$$
* **Cực tiểu ngõ ra ($V_{out,min}$):** Transistor NMOS M2 phải ở vùng bão hòa ($V_{DS2} > V_{ov2}$).
  $$V_{out,min} = V_{DS5} + V_{ov2} = 0.22\text{ V} + 0.08\text{ V} = 0.3\text{ V}$$

#### **Bước 7: Công suất tiêu thụ ($P_{diss}$)**
$$P_{diss} = VDD \times I_{SS} = 3\text{ V} \times 25\text{ µA} = 75\text{ µW}$$

---

### **3.2 Bảng kết quả tổng hợp**

Dựa trên kết quả tính toán chi tiết, nhóm đề xuất kích thước thực tế cho các linh kiện để đưa vào thiết kế mô phỏng:

| Transistor | Tỷ số $W/L$ lý thuyết | Kích thước đề xuất $W/L$ (µm/µm) | Kích thước thực tế chọn |
| :--- | :---: | :---: | :---: |
| **M1, M2** | $\approx 29.4$ | $30$ | **$15\text{ µm} / 0.5\text{ µm}$** |
| **M3, M4** | $\approx 16.3$ | $16.5$ | **$8.25\text{ µm} / 0.5\text{ µm}$** |
| **M5, M6** | $\approx 7.6$ | $8.0$ | **$4.0\text{ µm} / 0.5\text{ µm}$** |

---

## **4. Mô phỏng và kiểm chứng**

Quá trình mô phỏng được thực hiện trên phần mềm thiết kế vi mạch chuyên nghiệp **Cadence Virtuoso** sử dụng các file mô hình thông số công nghệ $0.5\text{ µm}$ thực tế.

### **4.1 Sơ đồ mạch nguyên lý (Schematic)**

<p align="center">
  <img src="images/image4.png" alt="Sơ đồ Cadence Schematic" width="600"/>
  <br>
  <em>Hình 4: Sơ đồ nguyên lý Schematic của One-Stage Op-Amp trên phần mềm Cadence Virtuoso</em>
</p>

Sơ đồ được thiết kế chính xác theo các thông số tính toán lý thuyết:
* Bộ vi sai NMOS: $W/L = 15/0.5$
* Bộ gương dòng PMOS: $W/L = 8.25/0.5$
* Bộ nguồn dòng phân cực: $W/L = 4/0.5$

---

### **4.2 So sánh kết quả với lý thuyết**

Sau khi vẽ mạch nguyên lý, nhóm tiến hành mô phỏng đáp ứng tần số (AC Analysis) để đo đạc độ lợi vòng hở và băng thông:

<p align="center">
  <img src="images/image5.png" alt="Đồ thị AC lý thuyết" width="600"/>
  <br>
  <em>Hình 5: Đồ thị đáp ứng tần số AC của Op-Amp (Bode Plot) dựa theo thông số tính toán tay</em>
</p>

* **Nhận xét kết quả AC:**
  * Độ lợi DC ($A_v$) đạt khoảng $42.5\text{ dB}$ (tương đương $\approx 133$ lần), cao hơn so với kết quả tính toán lý thuyết lý tưởng ($38.5\text{ dB}$).
  * Hệ số suy giảm độ lợi là $-20\text{ dB/decade}$ đúng như đặc tính của mạch khuếch đại một tầng (chỉ có một cực trội duy nhất).
  * Phase margin và đáp ứng pha hoạt động rất ổn định, đảm bảo không xảy ra tự dao động khi có phản hồi.

<p align="center">
  <img src="images/image6.png" alt="Tính toán độ lợi trên Cadence" width="550"/>
  <br>
  <em>Hình 6: Kết quả đo đạc độ lợi trực tiếp trên phần mềm Cadence</em>
</p>

Dưới đây là dạng sóng đáp ứng thời gian (Transient Response) ngõ ra trước hiệu chỉnh:

<p align="center">
  <img src="images/image7.png" alt="Dạng sóng ngõ ra trước hiệu chỉnh" width="600"/>
  <br>
  <em>Hình 7: Dạng sóng điện áp ngõ ra (Transient) trước khi hiệu chỉnh mạch</em>
</p>

---

### **4.3 Hiệu chỉnh thiết kế**

Mặc dù thiết kế ban đầu đã hoạt động rất gần với yêu cầu, tuy nhiên để tối ưu hóa hiệu năng, đặc biệt là giảm thiểu độ méo dạng sóng và bù trừ ảnh hưởng của hiệu ứng chiều dài kênh thực tế trong transistor (hiệu ứng Early/Channel Length Modulation), nhóm đã tiến hành tối ưu hóa (hiệu chỉnh) kích thước transistor đầu vào.

Kích thước của cặp vi sai ngõ vào $M_1, M_2$ được điều chỉnh nhỏ đi để tối ưu transconductance ($gm$) và độ ổn định:
* **Trước hiệu chỉnh:** $W_{1,2} = 15\text{ µm}$
* **Sau hiệu chỉnh:** **$W_{1,2} = 6\text{ µm}$** ($L = 0.5\text{ µm}$)

Sự thay đổi này giúp giảm bớt độ lợi dư thừa không cần thiết, làm mạch hoạt động "mềm mại" và ổn định hơn, đồng thời giảm đáng kể điện dung ký sinh tại các nút bên trong mạch.

---

### **4.4 Kết quả hiệu chỉnh**

Sau khi thay đổi kích thước transistor ngõ vào sang giá trị hiệu chỉnh, nhóm tiến hành mô phỏng lại toàn bộ mạch:

<p align="center">
  <img src="images/image8.png" alt="Đồ thị AC sau hiệu chỉnh" width="600"/>
  <br>
  <em>Hình 8: Đồ thị đáp ứng tần số AC (Bode Plot) sau khi đã hiệu chỉnh kích thước</em>
</p>

* **Thông số sau hiệu chỉnh:**
  * **Độ lợi DC ($A_v$):** Đạt **$38.3\text{ dB}$** (tương đương $\approx 82.2$ lần). Kết quả này bám cực kỳ sát với giá trị lý thuyết thiết kế ban đầu ($38.5\text{ dB}$ hay $A_v > 80$).
  * **Băng thông cắt đơn vị ($f_T$):** Ổn định tại mức **$10\text{ MHz}$**, hoàn toàn trùng khớp với thông số yêu cầu.
  * **Đặc tính pha:** Pha bắt đầu từ $180^\circ$ và giảm dần một cách mượt mà, không có sự xuất hiện của các cực phụ ở tần số thấp, đảm bảo mạch cực kỳ ổn định.

<p align="center">
  <img src="images/image9.png" alt="Đo độ lợi sau hiệu chỉnh" width="550"/>
  <br>
  <em>Hình 9: Đo đạc độ lợi DC thực tế sau hiệu chỉnh đạt 38.30 dB trên Cadence</em>
</p>

Mô phỏng Transient (đáp ứng thời gian) sau hiệu chỉnh khi cấp tín hiệu đầu vào hình sin có biên độ đỉnh - đỉnh lớn ($V_{pp} \approx 2\text{ V}$):

<p align="center">
  <img src="images/image10.png" alt="Dạng sóng ngõ ra sau hiệu chỉnh" width="600"/>
  <br>
  <em>Hình 10: Dạng sóng điện áp ngõ ra (Transient) cực kỳ mượt mà và không méo dạng sau hiệu chỉnh</em>
</p>

* **Kết luận hiệu chỉnh:**
  Việc hiệu chỉnh kích thước giúp thực hiện một sự đánh đổi (trade-off) hoàn hảo trong thiết kế IC:
  1. Chấp nhận hạ bớt độ lợi cực đại từ $42.5\text{ dB}$ xuống $38.3\text{ dB}$ để bám sát chỉ tiêu thiết kế lý thuyết và cải thiện đáng kể độ ổn định pha của mạch.
  2. Băng thông được kiểm soát tốt ở mức $10\text{ MHz}$, hạn chế các nhiễu tần số cao lọt vào hệ thống.
  3. Mạch hoạt động ổn định tuyệt đối và tiêu thụ năng lượng tĩnh ở mức tối ưu.

---

## **5. Tài liệu tham khảo**

1. **Behzad Razavi** – *Design of Analog CMOS Integrated Circuits*, Chapter 9: "Operational Amplifiers", McGraw-Hill Education (2016), 2nd edition.
2. **AIC Design Tutorial** – *Single Stage Op-Amp Design Procedure*, [Link tài liệu](https://aicdesign.org/wp-content/uploads/2018/12/41_Single_Stage_Op_Amp_Design180817.pdf).
3. **Bài giảng Thiết kế vi mạch tương tự** - PGS.TS Võ Minh Huân.

---
*(Bản báo cáo hoàn chỉnh được xuất bản bởi nhóm nghiên cứu vi mạch tương tự HUTECH).*
