# A. Emre Sönmez — Engineering Project Portfolio

Hi! I'm **A. Emre Sönmez**, an Electrical and Electronics Engineering graduate from Istanbul Bilgi University .

Throughout my undergraduate studies, I built hands-on projects in embedded systems, RF communications, power electronics, and digital design, complemented by industrial field experience in electrical and instrumentation maintenance across power generation and petrochemical facilities. This repository hosts the technical reports and concise summaries of my core engineering projects.

## 📬 Contact & Links
* **LinkedIn:** [linkedin.com/in/adilemresonmez](https://linkedin.com/in/adilemresonmez)
* **Email:** [a.emresonmez@gmail.com](mailto:a.emresonmez@gmail.com)
* **Location:** Adana, Turkey

---

## 📂 Project Reports

| Project | Domain | Key Tools & Technologies | Report |
| :--- | :--- | :--- | :---: |
| **UWB Indoor Localization System** | Embedded Systems & PCB | Zephyr RTOS, nRF52840, DWM3000, KiCad, BLE, MQTT | [PDF](./UWB%20Localization%20System%20Design%20%28Senior%20Graduation%20Project%29.pdf) |
| **836 MHz OOK RF Transceiver Design** | RF & Analog IC Design | TSMC 180 nm CMOS, LTspice | [PDF](./EEEN%20431-%20Project%20Report.pdf) |
| **Closed-Loop DC-DC Boost Converter** | Power Electronics & Embedded C | LTspice, ATtiny85, C, PWM/ADC | [PDF](./Power%20Electronics%20-%20Project%20Report.pdf) |
| **Diabetes Diagnosis with Machine Learning** | Data Science & ML | Python, Scikit-Learn, Pandas | [PDF](./Diabetes%20Diagnosis%20Using%20Machine%20Learning.pdf) |
| **3D Virtual Reconstruction of Magnesia** | Virtual Reality (VR) | Unreal Engine 5, Heightmap, DWG/FBX | [PDF](./EEEN_380___VR_Project_Report.pdf) |
| **2D & 3D Modeling of Ancient Ephesus** | CAD & Technical Drawing | AutoCAD (2D/3D, Rendering) | [PDF](./EEEN210_Final_Project.pdf) |

---

## 🔬 Project Summaries

### 1. UWB-Based Indoor Localization System *(Senior Graduation Project — TÜBİTAK 2209-A)*
Developed a multi-node 2D indoor positioning system running on Zephyr RTOS using Nordic nRF52840 and Qorvo DWM3000 modules with DS-TWR and IEEE 802.15.4z STS/SDC secure ranging. Designed a custom 2-layer PCB in KiCad for the mobile tag featuring 50 Ω SPI impedance matching and an antenna Keep-Out Zone. Raw distance measurements are streamed to a host PC over BLE NUS in JSON format for Python-based real-time trilateration and MQTT-enabled live web visualization. Following antenna delay calibration and EMA filtering (α = 0.30), the system achieved a **1.8 cm static error (±3.8 cm std. dev.) at 6 m** and **~130 ms dynamic tracking latency**.
- **Tech Stack:** `Zephyr RTOS` `C` `KiCad` `UWB (DWM3000)` `nRF52840` `BLE NUS` `Python` `MQTT`
- 📄 [View Technical Report (PDF)](./UWB%20Localization%20System%20Design%20%28Senior%20Graduation%20Project%29.pdf)

### 2. TSMC 180 nm CMOS 836 MHz OOK RF Transceiver Design
Designed and verified a transistor-level OOK RF transceiver in LTspice using TSMC 180 nm CMOS technology for 1 Mbps data transmission in the GSM-850 band. Built a cross-coupled differential LC VCO based on MOS varactor characterization, achieving an **816.6–876.6 MHz tuning range**, **~1.5 Vpp output swing**, and **4.5 mW power consumption** at 1.8 V. Locked the VCO into an 836 MHz PLL and integrated differential TX/RX switching mixers, tuned LC loads, baseband filtering, and a comparator to verify end-to-end digital data recovery.
- **Tech Stack:** `LTspice` `TSMC 180 nm CMOS` `LC VCO` `PLL` `RF Mixers` `OOK`
- 📄 [View Technical Report (PDF)](./EEEN%20431-%20Project%20Report.pdf)

### 3. Closed-Loop DC-DC Boost Converter & LED Flashlight
Modeled and simulated a non-isolated Continuous Conduction Mode (CCM) DC-DC Boost converter in LTspice incorporating real-world component losses (DCR, ESR, MOSFET, and Schottky diode). Developed an embedded C firmware on an ATtiny85 microcontroller utilizing ADC current feedback (~62.5 kHz PWM, 25 mA regulation, soft-start) and built a physical prototype stepping up a 9 V battery input to a regulated **33.25 V output** at **84.0% measured power efficiency**.
- **Tech Stack:** `LTspice` `ATtiny85` `Embedded C` `PWM` `ADC` `Power Electronics`
- 📄 [View Technical Report (PDF)](./Power%20Electronics%20-%20Project%20Report.pdf)

### 4. Diabetes Diagnosis Using Machine Learning
Built and benchmarked four supervised classification models (Logistic Regression, Random Forest, KNN, and Naive Bayes) on the PIMA Indian Diabetes clinical dataset using Python. Applied missing-value imputation, IQR outlier removal, StandardScaler normalization, EDA, 5-fold cross-validation, GridSearchCV hyperparameter tuning, and SelectKBest feature selection, achieving **78.86% accuracy (0.63 F1-score) with Random Forest** and **0.86 ROC-AUC with Logistic Regression**.
- **Tech Stack:** `Python` `Scikit-Learn` `Pandas` `EDA` `GridSearchCV`
- 📄 [View Technical Report (PDF)](./Diabetes%20Diagnosis%20Using%20Machine%20Learning.pdf)

### 5. 3D Virtual Reconstruction of Ancient Magnesia *(Virtual Reality)*
Reconstructed the Stadion, Market Basilica, and Theater sectors of ancient Magnesia ad Maeandrum in Unreal Engine 5. Generated real-world topography from an 8129×8129 heightmap (1:1 scale) and OpenStreetMap references, aligned architectural FBX/DWG assets to a 50 m Hippodamian grid, and completed landscape sculpting, slope-based multi-layer texturing, VR-ready rendering optimization, and a cinematic flythrough.
- **Tech Stack:** `Unreal Engine 5` `3D Environment Design` `VR Optimization` `DWG/FBX`
- 📄 [View Technical Report (PDF)](./EEEN_380___VR_Project_Report.pdf)

### 6. 2D & 3D Technical Modeling of Ancient Ephesus
Created scaled 2D architectural drawings and 3D solid models of the Prytaneion, Temple of Domitian, and Odeon in AutoCAD. Applied material textures, spatially integrated all three landmarks into a unified 3D scene according to real-world coordinates, and generated final renders.
- **Tech Stack:** `AutoCAD` `2D Drafting` `3D Solid Modeling`
- 📄 [View Technical Report (PDF)](./EEEN210_Final_Project.pdf)

---

## 🛠️ Technical Skills
- **Programming & Analytics:** Python, C, MATLAB, MS Office (Excel, Word, PowerPoint), LaTeX
- **Embedded Systems & Communications:** Zephyr RTOS, UWB (IEEE 802.15.4a/4z), BLE NUS, SPI, MQTT, 4–20 mA, Fiber Optics
- **Design & Simulation:** KiCad, LTspice, AutoCAD, EKTS, Unreal Engine 5
- **Hardware & Field Systems:** nRF52840, Qorvo DWM3000, ATtiny85, Siemens PLC, Emerson DeltaV DCS, Lab & Field Test Instruments
