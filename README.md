# Sergio Edmundo Beltran Abalos

**Mechatronics Engineering @ UTEC (Lima, Peru)** · **Robotics, R&D & Industrial Automation**<br>
Undergraduate Researcher @ **RIC (UTEC)** · Chair / President @ **IEEE RAS UTEC**

[LinkedIn](https://www.linkedin.com/in/sergio-beltran-abalos) · [Email](mailto:sergio.beltran@utec.edu.pe) · [4-DOF Robot Demo (YouTube)](https://youtube.com/shorts/tFkdfhnoOUY?feature=share) · *Entering my ninth academic semester in 2027 · Available for a 6-month undergraduate internship from January 2027*

---

## Selected Projects

<table>
  <tr>
    <td width="46%" valign="top">
      <a href="https://github.com/sergio-beltran-abalos/4dof-pcb-screwing-manipulator">
        <img src="assets/cards/card_4dof.jpg" alt="4-DOF Serial Manipulator for PCB Screwing" width="100%" />
      </a>
    </td>
    <td width="54%" valign="top">
      <h3><a href="https://github.com/sergio-beltran-abalos/4dof-pcb-screwing-manipulator">4-DOF Serial Manipulator for PCB Screwing</a></h3>
      <p>Owned high-level control: architected <strong>ROS 2 Humble</strong> nodes with Damped Least Squares (DLS) inverse kinematics, quintic trajectories, an RViz2 URDF digital twin, and overhead OpenCV hole detection, bridged to ESP32 via <strong>micro-ROS at 50 Hz</strong>.</p>
      <p>Integrated the team's high-level controller with a custom 2-layer KiCad PCB. Reported prototype results: <strong>0.8 mm mean positioning error</strong> (2.0 mm max) and <strong>100% hole detection in the documented PCB demonstration</strong>.</p>
      <p><a href="https://github.com/sergio-beltran-abalos/4dof-pcb-screwing-manipulator">Repository</a> · <a href="https://github.com/sergio-beltran-abalos/4dof-pcb-screwing-manipulator/tree/main/ros2_ws">ROS 2 source &amp; URDF</a> · <a href="https://youtube.com/shorts/tFkdfhnoOUY?feature=share">Demo Video</a></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/sergio-beltran-abalos/openmanipulator-x-intelligent-control">
        <img src="assets/cards/card_openmanipulator.png" alt="OpenMANIPULATOR-X 6-Controller Study" width="100%" />
      </a>
      <h3><a href="https://github.com/sergio-beltran-abalos/openmanipulator-x-intelligent-control">OpenMANIPULATOR-X — 6-Controller Study</a></h3>
      <p>Designed the Genetic Algorithm-optimized PI baseline within a six-controller comparative study. Evaluated control against NARX-identified Dynamixel X430 dynamics and physical hardware at <strong>100 Hz</strong>. GA-PI achieved <strong>0.0459 rad (2.6°) simulation RMSE</strong>.</p>
      <p><code>MATLAB/Simulink</code> · <code>NARX</code> · <code>GA-PI</code> · <code>Dynamixel X430</code></p>
      <p><a href="https://github.com/sergio-beltran-abalos/openmanipulator-x-intelligent-control/tree/main/matlab">Simulink models &amp; reproduced results</a> · <a href="https://github.com/sergio-beltran-abalos/openmanipulator-x-intelligent-control/tree/main/ros2_diagnostics">ROS 2 diagnostics</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/sergio-beltran-abalos/plc-hmi-pneumatic-hydraulic-automation">
        <img src="assets/cards/card_plc_hmi.png" alt="Siemens S7-1200 PLC and WinCC KTP700 HMI" width="100%" />
      </a>
      <h3><a href="https://github.com/sergio-beltran-abalos/plc-hmi-pneumatic-hydraulic-automation">Siemens S7-1200 PLC &amp; WinCC KTP700 HMI</a></h3>
      <p>Programmed TIA Portal Ladder logic (SET/RESET sequencers, TON/CTU, 8-group cascades, <code>NORM_X</code>/<code>SCALE_X</code> <strong>0–10 V</strong> pressure &amp; RPM scaling) with a 2-screen PROFINET HMI, FluidSIM validation, and physical Festo bench commissioning.</p>
      <p><code>Siemens S7-1200</code> · <code>TIA Portal</code> · <code>WinCC KTP700</code> · <code>Festo</code></p>
      <p><a href="https://github.com/sergio-beltran-abalos/plc-hmi-pneumatic-hydraulic-automation/blob/main/docs/lab_evidence.md">Original Ladder networks and bench evidence</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/sergio-beltran-abalos/nexum-1u-cubesat-validation">
        <img src="assets/cards/card_cubesat.png" alt="NEX-Sat 1U CubeSat Prototype Validation" width="100%" />
      </a>
      <h3><a href="https://github.com/sergio-beltran-abalos/nexum-1u-cubesat-validation">NEX-Sat — 1U CubeSat Prototype Validation</a></h3>
      <p>Assembled the 1U chassis and built a <strong>100 Hz Arduino DAQ</strong> for prototype thermal cycling (-1.5 °C to 51.6 °C), PSD vibration (<strong>5.19 g</strong>), and impact (<strong>23.7 g</strong>) bench tests, with no observed structural damage. <strong>CNPS Top 24 / 200+</strong>.</p>
      <p><code>ESP32 / LoRa</code> · <code>Arduino DAQ</code> · <code>PSD Vibration</code> · <code>CNPS</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/sergio-beltran-abalos/soft-robotic-rehab-glove-ric">
        <img src="assets/cards/card_ric_glove.png" alt="Soft Robotic Rehab Glove RIC UTEC" width="100%" />
      </a>
      <h3><a href="https://github.com/sergio-beltran-abalos/soft-robotic-rehab-glove-ric">Soft Robotic Rehab Glove (RIC UTEC)</a></h3>
      <p>Designed the open <strong>10-channel</strong> electronic and pneumatic architecture (Arduino, MOSFETs, solenoid valves and silicone actuators) and participated in initial actuator bench validation. EEG-BCI integration is part of the research roadmap. Presented at <strong>JOPICF 2026 (Poster #1788455)</strong>.</p>
      <p><code>Soft Robotics</code> · <code>10-Ch Pneumatics</code> · <code>Arduino</code> · <code>EEG-BCI</code></p>
    </td>
  </tr>
</table>

### Applied Software & Data

- [**Aethera Pulse + Ruta**](https://github.com/sergio-beltran-abalos/aethera-m5) — Led architecture, scheduling-constraint solver and attendance modeling for a student-service prototype. The repository includes modular Python code, a Gradio interface, offline fallback, evaluation scripts and a [demo video](https://youtu.be/JFBAkNGrbpo). The challenge used synthetic data, and model limitations are documented.
- [**UTEC Student Wellbeing — Statistical Analysis**](https://github.com/sergio-beltran-abalos/utec-student-wellbeing-statistical-analysis) ([Live HTML Report](https://sergio-beltran-abalos.github.io/utec-student-wellbeing-statistical-analysis/)) — Led an R/RStudio survey analysis and service-diagnostics project (201 observations, 29 variables) with analytical source and visualizations; awarded 20/20.

### Ongoing & Other Engineering Projects

- **Quadruped Robot Platform (IEEE RAS UTEC × AWS)** *(Ongoing)* — Leading development of a legged robotics platform combining reinforcement learning locomotion control with high-level agentic reasoning via Amazon Bedrock.
- **Automated Assembly Plant** — Conveyor and pick-and-place automation in Factory I/O with Siemens S7-1200 Ladder logic (including E-stop), Festo pneumatic/vacuum and 1:30 three-phase gearmotor sizing, and complete Autodesk Fusion 360 plant CAD.

---

## Research, Leadership & Recognitions

- **Undergraduate Researcher — RIC, UTEC** *(Apr 2025 – Present)*
  - Engineered the open electronic/pneumatic architecture of the [post-stroke soft robotic rehabilitation glove](https://github.com/sergio-beltran-abalos/soft-robotic-rehab-glove-ric) — presented at **2.5 JOPICF 2026** *(RIdeC & AEPIF, Poster #1788455)* and recognized at the **UTEC ELMT 2026-1 Projects Fair**.
  - Contributed to a **PRISMA 2020 systematic review** (~40 studies) on parallel mechanisms for rehabilitation and assistance.
- **President — IEEE RAS UTEC** *(Jan 2026 – Present)*
  - Lead a **10-member board**; directed **RAS LATAM 2026** *(11 chapters/sections across 7 countries)* and **Battle RAS 2026** *(20 teams across Peru)*. Coordinate project planning, tracking, documentation and teams with Google Workspace.
- **Director of Events & Institutional Image — IEEE RAS UTEC** *(2025)*
  - Led **40+ robotics & technology initiatives** for 100+ students across 6+ universities.
- **Selected Recognitions:** *CNPS National Finalist* (Top 24 / 200+ — NEX-Sat 1U CubeSat) · *JOPICF 2026 Scientific Poster Presenter* (RIdeC & AEPIF) · *UTEC ELMT 2026-1 Outstanding Participation* (2 projects) · *IEEE RAS Peru Spirit & Commitment Award 2025*.

---

## Technical Stack

| Area | Tools & Technologies |
| :--- | :--- |
| **Robotics & Control** | ROS 2 Humble, micro-ROS, RViz2/URDF, Forward & Inverse Kinematics (DLS), Quintic Trajectories, PID / GA-PI / Fuzzy / ANFIS, NARX Identification, OpenCV, MATLAB/Simulink, AWS Bedrock |
| **Embedded & Software** | C/C++, Python, ESP32 (ESP-IDF), ATmega328P, Arduino, Raspberry Pi, Git, UART, I2C, SPI, PWM |
| **Industrial Automation** | Siemens S7-1200 PLC, TIA Portal, Ladder (LAD), `NORM_X`/`SCALE_X`, WinCC KTP700 HMI, PROFINET, Factory I/O, FluidSIM, Festo Electropneumatics & Electrohydraulics |
| **Electronics, CAD & Data** | KiCad (2-layer PCB), Autodesk Fusion 360, Autodesk Inventor, R / RStudio (`tidyverse`, `ggplot2`), Power BI, Excel, Google Workspace |

**Languages:** Spanish (Native) · English (Advanced — TOEFL ITP)
