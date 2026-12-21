# Javier Durón Cortiz

**MSc Electronics & ICT Engineering Technology — Chip Design** · **KU Leuven** (Belgium)  
*Embedded Systems · Semiconductor & Electro-Optical Devices · Industrial Instrumentation · Mechatronics*

[![Website & Portfolio](https://img.shields.io/badge/Portfolio-jduroncortiz.github.io-0f172a?style=flat-square&logo=googlechrome&logoColor=white)](https://jduroncortiz.github.io/)
[![Online CV](https://img.shields.io/badge/CV-Online%20Resum%C3%A9-1e293b?style=flat-square&logo=readthedocs&logoColor=white)](https://jduroncortiz.github.io/cv.html)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-javierduron-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/javierduron/)
[![Email](https://img.shields.io/badge/Email-jduroncortiz%40gmail.com-334155?style=flat-square&logo=gmail&logoColor=white)](mailto:jduroncortiz@gmail.com)

---

### About Me

I am an Electronics & ICT Engineering MSc student at **KU Leuven** specializing in **Chip Design**, with particular interest in **photonics**, **semiconductor devices**, and **quantum hardware**.

Before returning to academia full-time, I spent **~8 years in industrial R&D automation and experimental instrumentation** at **Veolia / SUEZ Water Technologies & Solutions** (following an industrial mechatronics internship at **General Electric**), where I designed, built, commissioned, and modernized custom laboratory test systems, data-acquisition (DAQ) architectures, and PLC/LabVIEW control platforms.

I enjoy bridging hardware and software end-to-end—from analog signal conditioning and bare-metal **C/C++** firmware up to **LabVIEW** test benches, **self-hosted Linux/Docker IoT platforms**, and **AI-assisted engineering workflows** for rapid prototyping, testing, and verification.

---

### Engineering Focus & Technical Stack

| Domain | Technologies & Tools |
| :--- | :--- |
| **Chip Design & Hardware** | Integrated circuit design, **KLayout / EDA layout extraction & optimization**, semiconductor & electro-optical devices, analog signal conditioning, PCB / HAT design, experimental validation |
| **Embedded Systems** | Embedded **C / C++**, **ESP32 / ESP8266**, **PIC18** (MPLAB X / XC8), **AVR / Arduino**, SPI, I²C, UART, nRF24L01, WebSockets |
| **Automation & Instrumentation** | **NI LabVIEW**, PLC & process control, custom DAQ architectures, sensor integration, root-cause diagnostics |
| **Software & Self-Hosted IoT** | **Python**, Linux, **Raspberry Pi**, **Docker**, MariaDB / SQL, Java / Android (JNI), local-first home automation, Git / GitHub Actions |
| **AI-Assisted Workflows** | Agentic coding & verification, automated testing pipelines, hardware/software documentation & data analysis |
| **CAD & Mechatronics** | SolidWorks, FreeCAD, AutoCAD / NanoCAD, electromechanical enclosure & test-rig design |

---

### Selected Public Repositories

- **[`PEoC-VLJ/peoc-layout-toolkit`](https://github.com/PEoC-VLJ/peoc-layout-toolkit)** ([Academic Website](https://peoc-vlj.github.io/peoc-layout-toolkit-website/)) — *PEoC Extractor: KLayout Power-Transistor Extraction & Layout Optimization (KU Leuven)*  
  Distributed thin-sheet FEM resistance extraction, current-density / EM screening, and constrained equal-area Metal3 & multilayer layout optimization in **KLayout** (IHP SG13G2 & GF180MCU profiles, coupled PSP103/ngspice MOSFET analysis, and exploratory S542 measured-silicon comparison; `v0.5.0rc7.post1`).
- **[`DSO2512G-Firmware`](https://github.com/Jduroncortiz/DSO2512G-Firmware)** — *DSO2512G Oscilloscope Reverse Engineering, Bare-Metal ARM9 Reconstruction & USB/PC Stack*  
  Clean-room **Allwinner F1C100s (ARM926EJ-S)** standalone firmware reconstruction & USB CDC-ACM extension (`#WAV3,1` waveform export, non-modal live mode) with bit-exact **xPack GCC 14.2.1** builds, **ASan/UBSan** host verification, and deterministic patch tooling (developer preview, host-tested).
- **[`homeserver-platform`](https://github.com/Jduroncortiz/homeserver-platform)** — *Self-Hosted Home Automation, SCADA & Greenhouse IoT Suite*  
  Local-first Raspberry Pi / Docker Compose platform (PHP 8, Node.js WebSocket hub, MariaDB with 32 SQL migrations, in-browser Arduino CLI firmware builder, and Wake-on-LAN daemon) driving 4 **ESP32/ESP8266** peripheral firmwares without external cloud dependency.
- **[`jarvis-prototype`](https://github.com/Jduroncortiz/jarvis-prototype)** — *Bounded-Latency Local CPU Voice & Web AI Assistant*  
  Privacy-preserving multi-user assistant running 100% locally on consumer CPU hardware (`llama.cpp` GGUF supervisor, Faster-Whisper STT + VAD, Piper neural TTS, and SSRF-hardened private SearXNG retrieval across 12 modular Docker Compose overlays).
- **[`build4public`](https://github.com/Jduroncortiz/build4public)** — *Distributed Embedded Monitoring & Control System (KU Leuven)*  
  Multi-node hospital ICU room prototype combining an **ESP32-S3** central supervisory node (HTTP/WebSocket dashboard + I²C LCD) with **PIC18F57Q43** peripheral nodes for ECG/patient monitoring, environmental comfort control, and SPI RFID access control, plus SolidWorks 3D enclosures.
- **[`HomeVoice`](https://github.com/Jduroncortiz/HomeVoice)** — *Offline Wake-Word Android Voice Client (Kotlin & Jetpack Compose)*  
  Always-ready Android companion for HomeServer featuring on-device **Vosk** wake-word and smart-home grammar recognition, Bluetooth SCO speakerphone timing calibration, and automatic night-mode scheduling.
- **[`Arduino_IR`](https://github.com/Jduroncortiz/Arduino_IR)** — *38 kHz Infrared Protocol Analyzer & HVAC Transmitter*  
  Embedded C++ firmware suite for ESP32 and Arduino AVR capturing microsecond mark/space IR pulse envelopes and synthesizing deterministic 38 kHz carrier bursts over UART.
- **[`simpleLibTado`](https://github.com/Jduroncortiz/simpleLibTado)** — *Python Tado Cloud OAuth2 & Telemetry Client*  
  Lightweight Python library & CLI scripts implementing Tado's OAuth2 Device Authorization Flow with automatic refresh-token rotation, indoor ambient sensing, weather queries, and historical daily reports—built to feed local self-hosted dashboards.
- **[`Arduino-LabVIEW_LIFA-Base`](https://github.com/Jduroncortiz/Arduino-LabVIEW_LIFA-Base)** — *Arduino–LabVIEW Serial DAQ & Control Firmware*  
  Adapted LabVIEW Interface for Arduino (LIFA) firmware in C/C++ for rapid laboratory instrumentation, serial command framing, and continuous analog/digital data acquisition.
- **[`ESP8266_Send-and-receive`](https://github.com/Jduroncortiz/ESP8266_Send-and-receive)** — *UART-to-Wi-Fi Remote Analog Datalogger*  
  Two-node Arduino/ESP8266 C++ firmware pairing serial analog burst acquisition with an embedded HTTP server rendering live SVG waveform plots over Wi-Fi / mDNS.
- **[`jduroncortiz.github.io`](https://github.com/Jduroncortiz/jduroncortiz.github.io)** — *Personal Portfolio & Online CV*  
  Clean, print-ready engineering portfolio and curriculum vitae covering industrial instrumentation projects, academic research, and open-source work.

---

📍 *Leuven area, Belgium* · 🌐 **[jduroncortiz.github.io](https://jduroncortiz.github.io/)**
