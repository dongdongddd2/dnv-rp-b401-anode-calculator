# DNV-RP-B401 (2021) & ISO 15589-2 Offshore Aluminum Sacrificial Anode Sizing Calculator & Open Dataset

[![Live Engineering Calculator](https://img.shields.io/badge/Live_Calculator-DNV--RP--B401_%26_ISO_15589--2-0284c7)](https://dongdongddd2.github.io/dnv-rp-b401-anode-calculator/)
[![Static App Mirror](https://img.shields.io/badge/Mirror-Hugging_Face_Space-0f172a)](https://cathpro-dnv-b401-anode-calculator.hf.space/)
[![DNV Alloy Certificate](https://img.shields.io/badge/DNV_TAS0000505-HYAL_Alloy_Material_Only-0369a1)](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505)
[![Direct Foundry RFQ](https://img.shields.io/badge/WhatsApp_Foundry_Desk-%2B86_159_7878_1890-15803d)](https://wa.me/8615978781890)

Zero-dependency, browser-native offshore cathodic protection (CP) sizing instrument and open 65-SKU specification dataset for **offshore platform jackets, offshore wind monopiles & transition pieces (TP), subsea pipeline half-shell bracelets, FPSO hulls, and marine tubular jetty piles**.

- **Live Web Calculator (GitHub Pages)**: <https://dongdongddd2.github.io/dnv-rp-b401-anode-calculator/>
- **Static App Mirror**: <https://cathpro-dnv-b401-anode-calculator.hf.space/>
- **Machine-Readable 65-SKU Dataset**: [`./dnv_b401_aluminum_skus.json`](./dnv_b401_aluminum_skus.json)
- **Foundry Engineering & Specifications**: <https://www.cathprocp.com/aluminum-anode-manufacturer-china.html>

---

## 1. DNV Type Approval Scope Notice (`TAS0000505`)

> **Mandatory Scope Statement**: DNV Type Approval Certificate **`TAS0000505`** (valid `2025-09-19` to `2030-09-18`, verifiable directly via DNV Approval Finder at <https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505>) covers the **CathPro HYAL Al-Zn-In sacrificial-anode alloy material only**. Finished-anode geometry, structural steel insert welding details, and project-specific cathodic protection layout are assessed separately per **DNV-RP-B401 (2021)**, **ISO 15589-2**, or **DNV-RP-F103**.

---

## 2. Governing Engineering Equations (DNV-RP-B401 & ISO 15589-2)

### 2.1 Coating Breakdown Factor $f_c(t)$ (DNV-RP-B401 Section 7.4.5 / Table A-4)

For coated submerged steel structures over a design life $t_f$ (years), coating degradation is modeled linearly with a physical upper bound of $1.00$:

$$f_{ci} = \min(1.0,\; a)$$

$$f_{cm} = \min\!\left(1.0,\; a + \frac{1}{2}\, b \cdot t_f\right)$$

$$f_{cf} = \min(1.0,\; a + b \cdot t_f)$$

| Coating Category | Coating System Specification | Depth `0–30 m` ($a$, $b$) | Depth `> 30 m` ($a$, $b$) |
| :--- | :--- | :--- | :--- |
| **Bare Steel** | Uncoated carbon / low-alloy structural steel | $a = 1.00,\; b = 0.000\text{ yr}^{-1}$ | $a = 1.00,\; b = 0.000\text{ yr}^{-1}$ |
| **Category I** | Single coat epoxy ($\ge 200\;\mu\text{m}$ DFT) | $a = 0.10,\; b = 0.100\text{ yr}^{-1}$ | $a = 0.10,\; b = 0.050\text{ yr}^{-1}$ |
| **Category II** | Multi-coat marine epoxy ($\ge 350\;\mu\text{m}$ DFT) | $a = 0.05,\; b = 0.025\text{ yr}^{-1}$ | $a = 0.05,\; b = 0.015\text{ yr}^{-1}$ |
| **Category III** | High-build offshore epoxy / PU ($\ge 450\;\mu\text{m}$ DFT) | $a = 0.02,\; b = 0.012\text{ yr}^{-1}$ | $a = 0.02,\; b = 0.008\text{ yr}^{-1}$ |
| **3LPE / 3LPP** | Subsea pipeline 3-layer polyolefin (ISO 15589-2) | $a = 0.005,\; b = 0.0002\text{ yr}^{-1}$ | $a = 0.005,\; b = 0.0002\text{ yr}^{-1}$ |
| **FBE + CWC** | Subsea pipeline FBE + concrete weight coating | $a = 0.010,\; b = 0.0005\text{ yr}^{-1}$ | $a = 0.010,\; b = 0.0005\text{ yr}^{-1}$ |

### 2.2 Structure Current Demand & Total Charge Demand

Given submerged/buried protected surface area $A_c$ ($\text{m}^2$) and bare-steel design current densities $i_{ci}, i_{cm}, i_{cf}$ ($\text{A/m}^2$ per DNV-RP-B401 Tables A-1 & A-2):

$$I_{ci} = A_c \cdot i_{ci} \cdot f_{ci}, \qquad I_{cm} = A_c \cdot i_{cm} \cdot f_{cm}, \qquad I_{cf} = A_c \cdot i_{cf} \cdot f_{cf}$$

$$Q_{\text{total}} = I_{cm} \cdot t_f \cdot 8760 \quad (\text{Ah}) \qquad \left[Q_{\text{total,kAh}} = \frac{Q_{\text{total}}}{1000}\right]$$

### 2.3 Minimum Electrochemical Electrochemical Mass & High-Temperature Derating

$$M_{\text{req}} = \frac{I_{cm} \cdot t_f \cdot 8760}{u \cdot \varepsilon(T)} \quad (\text{kg})$$

- **Seawater ($T \le 30\,^\circ\text{C}$)**: $\varepsilon = 2000\;\text{Ah/kg}$
- **Marine sediment / seabed mud ($T \le 30\,^\circ\text{C}$)**: $\varepsilon = 1500\;\text{Ah/kg}$
- **Elevated-temperature seawater ($30\,^\circ\text{C} < T \le 80\,^\circ\text{C}$, DNV-RP-F103 / ISO 15589-2)**:
  $$\varepsilon(T) = \max\!\big(760,\; 2000 - 27 \cdot (T - 30)\big) \quad (\text{Ah/kg})$$
- **Anode Utilization Factor $u$ (DNV-RP-B401 Table A-8)**:
  - Long slender stand-off ($L \ge 4r$): $u = 0.90$
  - Flush-mounted structural / hull block: $u = 0.85$
  - Subsea pipeline half-shell bracelet & circular disc: $u = 0.80$

Using each verified CathPro SKU's rated **Nominal Unit Capacity** $C_{\text{nom,kAh}}$ (specified at $2000\;\text{Ah/kg}$ in seawater $\le 30\,^\circ\text{C}$), the exact Faraday-conserving mass-governed quantity is:

$$N_{\text{mass}} = \left\lceil \frac{Q_{\text{total,kAh}}}{u \cdot C_{\text{nom,kAh}} \cdot (\varepsilon(T) / 2000)} \right\rceil$$

### 2.4 Dual Governing Check: End-of-Life Polarized Current Output ($N_{\text{current},f}$)

In coated offshore structures ($f_{cf} \gg f_{cm}$), end-of-life anodic resistance often governs over total charge mass. At end-of-life depletion ($u$):

1. **Slender Stand-Off Anodes — Modified Dwight Formula (DNV-RP-B401 Table A-7)**:
   $$R_a = \frac{\rho}{2 \pi L} \left( \ln\!\left(\frac{4L}{r}\right) - 1 \right)$$
   where $\rho$ is electrolyte resistivity ($\Omega\cdot\text{m}$), $r_i = C_{\text{perim}} / (2\pi)$ is initial equivalent cross-sectional radius ($\text{m}$), $L_f = 0.90 \cdot L_i$ is depleted length ($10\%$ end-depletion per DNV-RP-B401 Section 7.5.2), and $r_f$ is the depleted equivalent cylinder radius around the tubular steel insert.
2. **Flush-Mounted, Hull, Disc & Half-Shell Bracelet Anodes — McCoy Formula (DNV-RP-B401 Table A-7)**:
   $$R_a = \frac{0.315 \, \rho}{\sqrt{A}}$$
   where $A$ is the exposed anodic surface area ($\text{m}^2$) evaluated at initial ($A_i$) and depleted end-of-life ($A_f$) geometry.
3. **Single-Anode End-of-Life Current Output & Governing Anode Count**:
   With protective steel potential $E_c = -0.80\;\text{V}$ and closed-circuit Al-Zn-In potential $E_a = -1.05\;\text{V}$ vs $\text{Ag/AgCl/seawater}$ ($\Delta E = E_c - E_a = 0.25\;\text{V}$):
   $$I_{a,f} = \frac{E_c - E_a}{R_{a,f}}, \qquad N_{\text{current},f} = \left\lceil \frac{I_{cf}}{I_{a,f}} \right\rceil$$

   $$\mathbf{N_{\text{final}} = \max\!\big(N_{\text{mass}},\; N_{\text{current},f}\big)}$$

---

## 3. Worked 25-Year North Sea Offshore Jacket Calculation Example

### Design Basis
- **Structure**: 4-Leg Offshore Jacket Platform (`0–30 m` Temperate North Sea, $7\text{–}12\,^\circ\text{C}$)
- **Submerged Protected Steel Area ($A_c$)**: $12,500\;\text{m}^2$
- **Design Life ($t_f$)**: $25\;\text{years}$
- **Seawater Parameters**: $\rho = 0.30\;\Omega\cdot\text{m}$ ($30\;\Omega\cdot\text{cm}$), $T = 10\,^\circ\text{C} \Rightarrow \varepsilon = 2000\;\text{Ah/kg}$
- **Design Current Densities (Temperate `0–30 m`)**: $i_{ci} = 0.200\;\text{A/m}^2$, $i_{cm} = 0.100\;\text{A/m}^2$, $i_{cf} = 0.130\;\text{A/m}^2$
- **Coating System**: DNV Category III ($a = 0.02$, $b = 0.012\;\text{yr}^{-1}$)

### Step 1 — Coating Breakdown & Current Demand
- $f_{ci} = 0.020$, $\quad f_{cm} = 0.02 + 0.5(0.012)(25) = 0.170$, $\quad f_{cf} = 0.02 + (0.012)(25) = 0.320$
- $I_{ci} = 12500 \times 0.200 \times 0.020 = \mathbf{50.00\;\text{A}}$
- $I_{cm} = 12500 \times 0.100 \times 0.170 = \mathbf{212.50\;\text{A}}$
- $I_{cf} = 12500 \times 0.130 \times 0.320 = \mathbf{520.00\;\text{A}}$
- $Q_{\text{total}} = 212.50 \times 25 \times 8760 = \mathbf{46,537,500\;\text{Ah}} = \mathbf{46,537.50\;\text{kAh}}$
- Minimum active HYAL alloy requirement ($u = 0.90$):
  $$M_{\text{req}} = \frac{46,537,500}{0.90 \times 2000} = \mathbf{25,854.17\;\text{kg}}$$

### Step 2 — Dual Governing Check & Gross-Tonnage Optimization Across CathPro SKUs

| CathPro SKU | Body Dimensions ($\text{mm}$) | Unit Gross ($\text{kg}$) | Nominal Cap. ($\text{kAh}$) | $R_{a,f}$ ($\Omega$) | $I_{a,f}$ ($\text{A}$) | $N_{\text{mass}}$ / $N_{\text{cur},f}$ | **$N_{\text{final}}$ (Governing)** | **Total Shipment Gross ($\text{kg}$)** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`CP-AS-311`** | $2300 \times (220+240) \times 230$ | $336.5$ | $622.0$ | $0.0885$ | $2.83$ | $84$ / $185$ | **185 pcs** (Current) | **62,252.5 kg** (42 crates) |
| **`CP-AS-183`** | $1600 \times (200+210) \times 220$ | $202.5$ | $365.2$ | $0.1178$ | $2.12$ | $142$ / $246$ | **246 pcs** (Current) | **49,815.0 kg** (34 crates) |
| **`CP-AS-127`** | $1500 \times (170+200) \times 180$ | $142.2$ | $254.0$ | $0.1287$ | $1.94$ | $204$ / $268$ | **268 pcs** (Current) | **38,109.6 kg** (26 crates) |
| **`CP-AS-80`** | $850 \times (180+220) \times 180$ | $84.5$ | $160.0$ | $0.1891$ | $1.32$ | $324$ / $394$ | **394 pcs** (Current) | **33,293.0 kg** (23 crates) |

**Engineering Takeaway**: Sizing by total charge mass alone ($84\;\text{pcs}$ of `CP-AS-311`) yields only $84 \times 2.83 = 237.4\;\text{A}$ at Year 25—failing the $520.0\;\text{A}$ end-of-life repolarization demand by more than $54\%$. Conversely, switching from heavy `CP-AS-311` ($185\;\text{pcs} = 62.25\;\text{t}$ gross) to slender `CP-AS-127` ($268\;\text{pcs} = 38.11\;\text{t}$ gross) cuts **24.14 metric tons** of structural deadweight while satisfying both DNV-RP-B401 capacity and end-of-life current output limits.

---

## 4. Rigid Subsea Bracelet Curvature Law & Export Packaging Basis

1. **Rigid Saddle Curvature Law ($R_{\text{saddle}} = \text{OD}_{\text{pipe}} / 2$)**: Every rigid half-shell subsea bracelet casting must match the exact outer diameter of the coated line pipe (bare steel OD + anti-corrosion coating thickness). Cross-diameter saddle reuse across different nominal pipe diameters is prohibited to prevent localized point-loading and 3LPE/3LPP/FBE coating disbondment.
2. **Public Weight & Packaging Basis**: All public CathPro SKU tables and BOM outputs report finished **Unit Gross Weight ($\text{kg}$)**, **Nominal Unit Capacity ($\text{kAh}$)**, and **Total Shipment Gross Weight ($\text{kg}$)** packed in Fumigation-free plywood fumigation-free export plywood crates ($\le 1,500\;\text{kg}$ gross per crate).

---

## 5. Direct Foundry Engineering & Quotation Desk

- **Direct Foundry WhatsApp**: [+86 159 7878 1890](https://wa.me/8615978781890)
- **Engineering RFQ Email**: [sales@cathprocp.com](mailto:sales@cathprocp.com)
- **CathPro Aluminum Anode Foundry**: <https://www.cathprocp.com/aluminum-anode-manufacturer-china.html>
- **Full Aluminum Anode Specifications**: <https://www.cathprocp.com/aluminum-anode-specifications.html>
- **Offshore Pipeline Bracelet Anodes**: <https://www.cathprocp.com/offshore-pipeline-bracelet-anodes.html>
- **Marine & Offshore Sacrificial Aluminum Anodes**: <https://www.cathprocp.com/aluminum-sacrificial-anodes.html>
