[![BAHR-1 mission film](docs/preview.gif)](https://abdulrahiim.github.io/BAHR-1/)

**[▶ Watch the full animated mission film](https://abdulrahiim.github.io/BAHR-1/)**

---

# BAHR-1 — Communications Simulations & Architecture

**SSA SARI-II Mission Concept · Team BAHR**

BAHR-1 is a 6U CubeSat that collects water-quality records straight from moored buoys in the Red Sea and the Arabian Gulf and delivers them **bit-for-bit intact** to a national ground station — no coastal networks involved. Buoys transmit on 868.300 MHz LR-FHSS, the satellite validates and stores each record on board, and a 2.250 GHz S-band downlink lands the queue at one national site.

This repository is the engineering evidence behind that design: every claim about the link — waveform choices, Doppler handling, end-to-end integrity — is backed by a runnable GNU Radio simulation, a block-level architecture diagram, or a CAD model of the platform that carries it.

```mermaid
flowchart LR
    A["Marine buoy<br/>LR-FHSS terminal"] -->|"868.300 MHz LR-FHSS<br/>137 kHz band"| B["BAHR-1 6U CubeSat<br/>receive · validate · store"]
    B -->|"2.250 GHz OQPSK + LDPC 1/2<br/>250 kbit/s CCSDS"| C["National ground station<br/>verify · reconstruct · alert"]
```

## What this repository proves

| Claim | Proof |
|---|---|
| A real file crosses both RF hops and arrives **byte-exact** (SHA-256 verified) | `04_buoy_trevo_ground_file_poc.grc` |
| Our modulation choices win a **fair trade study** under identical LEO conditions | `90_leo_channel_comparison.grc` |
| The receiver survives the **full Doppler swing of a 550 km pass** (7.6 km/s) | `91_dynamic_leo_pass_tracking.grc` |
| The chain runs on **commercial hardware today** (USRP B210, Alen Space TREVO) | `01`, `02`, `03` flowgraphs |
| Every block, buoy logger to ground data service, is **designed end-to-end** | [architecture diagrams](#architecture-diagrams) below |
| The spacecraft and the buoy are **modeled in CAD**, component by component | [design models](#spacecraft-and-buoy-design) below |

## Repository contents

```
BAHR-1/
├── README.md
├── Design/
│   ├── Buoy.f3d                           ← Fusion 360 buoy CAD source model (Git LFS)
│   ├── Buoy Dim.png                       ← NexSens CB-1250 buoy dimensional drawing
│   ├── Buoy.png                           ← marine buoy CAD model
│   ├── overall_Assembly.f3z               ← 6U CubeSat overall assembly CAD source model (Git LFS)
│   └── SAT-1.png                          ← 6U CubeSat CAD model, component layout
├── diagrams/
│   ├── BAHR-1_communications_diagram.md   ← communications chain, every block detailed
│   └── BAHR-1_full_system_diagram.md      ← full mission architecture, every block detailed
└── GNU Radio Simulations/
    ├── 01_buoy_b210_bpsk_tx.grc           ← buoy transmitter        (hardware: USRP B210)
    ├── 02_trevo_bpsk_to_gmsk_relay.grc    ← satellite relay         (hardware: TREVO/AD9361)
    ├── 03_ground_b210_gmsk_rx.grc         ← ground receiver         (hardware: USRP B210)
    ├── 04_buoy_trevo_ground_file_poc.grc  ← end-to-end flight-waveform sim  (no hardware)
    ├── 90_leo_channel_comparison.grc      ← modulation trade study         (no hardware)
    └── 91_dynamic_leo_pass_tracking.grc   ← full-pass Doppler tracking     (no hardware)
```

## The simulations

### 04 — End-to-end proof with the flight waveforms *(start here — no hardware needed)*

The complete telemetry chain in one flowgraph. A real text file is chunked, CRC-32 framed, coded with a DR8-style rate-1/3 model, and sent as an **LR-FHSS hopping signal at 868.300 MHz** through AWGN and the Doppler of a 7.6 km/s pass. The satellite removes predicted Doppler, acquires the hops, validates every CRC, and reconstructs the file — then re-frames it with **rate-1/2 LDPC** and sends **RRC-shaped OQPSK at 2.250 GHz** through a second impaired channel to the ground.

Both hops are verified with **SHA-256**: when the run ends, the ground file is byte-identical to the buoy file — the mission's core promise, and success criterion 3 of our proposal. Live GUI panels show per-stage packet counts, integrity flags, Doppler removal, and reassembly progress; a CSV report is written. If the input file is missing, the flowgraph generates one — it runs out of the box.

### 90 — Why we chose these modulations *(no hardware needed)*

A reproducible Monte-Carlo trade of four candidate waveforms, each given the **same** payload, coding (rate-1/2 K=7), Eb/N0 (12 dB), velocity, and acquisition assumptions:

| Candidate | Carrier | Role in the trade |
|---|---|---|
| Coherent BPSK, 5 ksym/s | 401.5 MHz | narrowband uplink reference |
| LoRa-style CSS, SF7 / 125 kHz | 900 MHz | the spread-spectrum family behind **LR-FHSS** (our uplink) |
| GMSK, 250 ksym/s, BT 0.5 | 2.250 GHz | our selected downlink band |
| GMSK, 250 ksym/s, BT 0.5 | 3.0 GHz | higher-band comparison |

It reports cumulative **BER, packet error rate, per-band Doppler, and delivered goodput**, live and to CSV. The Doppler numbers alone make the argument: the same pass gives ±10 kHz at 401.5 MHz but ±56 kHz at 2.25 GHz — so the cheap +14 dBm buoys live in the sub-GHz band, and the tracked ground station carries the S-band burden. A fixed random seed makes every run repeat identically.

### 91 — Surviving a real pass *(no hardware needed)*

A full 550 km LEO pass, time-compressed 60×: the Doppler S-curve from approach to recession, 99.5% predicted-Doppler removal, and a 25 Hz tracking loop absorbing the residual. Live panels show the uplink waterfall bending through zero Doppler, the downlink constellation, the link budget through the pass, and tracking history — the exact mechanism the proposal relies on for its ±22 kHz Doppler claim.

### 01 / 02 / 03 — The same architecture on real hardware

A **hardware-in-the-loop demonstrator** of the store-and-forward chain on bench equipment:

- **01 — Buoy TX** (USRP B210, 401.5 MHz): timestamped packets with CCSDS sync marker `0x1ACFFC1D`, CRC-32, rate-1/2 K=7 coding, coherent RRC BPSK, burst-gated like a battery-powered buoy.
- **02 — Satellite relay** (Alen Space TREVO / AD9361, headless): Doppler correction, matched filter, Gardner timing + Costas carrier recovery, **Viterbi decode, CRC validation, de-duplication, on-board storage** — a true regenerative relay, not a bent pipe — then GMSK at 2.250 GHz in 256 ms slots.
- **03 — Ground RX** (USRP B210): GMSK demod, Viterbi decode, **both CRC-32 layers** checked, duplicates rejected, records appended as human-readable JSON Lines.

The bench chain uses BPSK/GMSK so every dB is observable; flowgraph 04 carries the LR-FHSS/OQPSK flight waveforms over the identical architecture. Together: this is not a paper design.

## Architecture diagrams

Click a diagram to expand it, or open the linked page for **every block's hardware, interfaces, and parameters**.

<details>
<summary><b>📡 Communications chain — buoy logger to ground reconstruction</b> (7 segments, 67 blocks — full details in <a href="diagrams/BAHR-1_communications_diagram.md">BAHR-1_communications_diagram.md</a>)</summary>

```mermaid
flowchart TD
    subgraph buoy_communications_segment ["B1 - Red Sea Buoy Communications Segment"]
        buoy_logger["B1.1 NexSens Logger Data Output"]
        buoy_test_file_source["B1.2 Optional .txt Test-File Source"]
        buoy_rs485["B1.3 Isolated Logger Interface"]
        buoy_mcu["B1.4 Communications Controller"]
        buoy_record_builder["B1.5 Authenticated Source Record"]
        buoy_fragmenter["B1.6 DR8 Fragmentation and Retry Ledger"]
        buoy_lorawan_mac["B1.7 LoRaWAN MAC and Security"]
        buoy_lr1121["B1.8 LR1121 LR-FHSS Modem"]
        buoy_tx_filter["B1.9 RF Matching and Harmonic Filter"]
        buoy_antenna["B1.10 Marine 868 MHz Antenna"]
        buoy_time_scheduler["B1.11 Timing and Transmission Scheduler"]
    end
    subgraph uplink_propagation_segment ["U1 - Buoy to 6U CubeSat RF Channel"]
        uplink_geometry["U1.1 LEO Geometry and Visibility"]
        uplink_doppler["U1.2 Doppler and Frequency Uncertainty"]
        uplink_impairments["U1.3 Losses, Noise, and Interference"]
        uplink_link_budget["U1.4 Preliminary Uplink Link Budget"]
    end
    subgraph cubesat_receive_segment ["S1 - 6U CubeSat 868 MHz Receive Chain"]
        sat_uhf_antenna["S1.1 Deployable 868 MHz Helical Antenna"]
        sat_rx_switch["S1.2 Redundant-Antenna RF Switch"]
        sat_rx_limiter["S1.3 ESD and RF Limiter"]
        sat_rx_preselector["S1.4 UHF Preselector"]
        sat_rx_lna["S1.5 Low-Noise Amplifier"]
        sat_rx_channel_filter["S1.6 Post-LNA Channel Filter"]
        sat_ad9361_rx["S1.7 Direct-Conversion SDR Receiver"]
        sat_rx_adc["S1.8 ADC and Digital Sample Interface"]
        sat_fpga_conditioning["S1.9 FPGA Sample Conditioning and DDC"]
        sat_fpga_channelizer["S1.10 LR-FHSS Channelizer and Acquisition"]
        sat_fpga_lrfhss["S1.11 FPGA LR-FHSS Tracking"]
        sat_zynq_decode["S1.12 Zynq SoC LR-FHSS and LoRaWAN Decode"]
        sat_rx_metadata["S1.13 Valid/Invalid Packet Metadata"]
        sat_clock_sync["S1.14 Spacecraft Clock and Doppler Reference"]
    end
    subgraph satellite_data_processing_segment ["S2 - Satellite Communications Brain, Interface, and Queue"]
        trevo_axi_dma["S2.1 FPGA-to-SoC AXI DMA"]
        trevo_obc_data_link["S2.2 TREVO-to-OBC Data Plane"]
        trevo_obc_control_link["S2.3 Command and Health Plane"]
        obc_comms_service["S2.4 OBC Communications Service"]
        obc_fragment_reassembly["S2.5 Fragment Reassembly"]
        obc_record_validation["S2.6 Record Validation and Enrichment"]
        obc_secure_store["S2.7 Persistent Communications Store"]
        obc_downlink_security["S2.8 Downlink Security and File Service"]
        obc_downlink_queue["S2.9 Priority Downlink Queue"]
        obc_pass_scheduler["S2.10 Communications Pass Scheduler"]
        obc_comms_fdir["S2.11 Communications Fault Detection and Recovery"]
    end
    subgraph cubesat_downlink_segment ["S3 - CubeSat 2.250 GHz Downlink Generation and RF Chain"]
        downlink_cfdp["S3.1 CFDP PDU Generation"]
        downlink_space_packets["S3.2 CCSDS Space Packets"]
        downlink_tm_frame["S3.3 CCSDS TM Transfer Frame"]
        downlink_randomizer["S3.4 CCSDS Randomizer"]
        downlink_ldpc["S3.5 CCSDS LDPC Encoder"]
        downlink_asm["S3.6 Attached Sync Marker and CADU"]
        downlink_oqpsk_mapper["S3.7 OQPSK Bit Mapping"]
        downlink_rrc["S3.8 RRC Pulse Shaping and Interpolation"]
        sat_ad9361_tx["S3.9 DAC and S-Band Upconversion"]
        sat_sband_driver_filter["S3.10 Driver and S-Band Channel Filter"]
        sat_sband_pa["S3.11 Linear S-Band Power Amplifier"]
        sat_sband_coupler["S3.12 Isolator, Coupler, and RF Monitor"]
        sat_sband_antenna["S3.13 Flight-Proven S-Band Antenna"]
    end
    subgraph downlink_propagation_segment ["D1 - CubeSat to Ground S-Band RF Channel"]
        downlink_doppler["D1.1 S-Band Doppler"]
        downlink_impairments["D1.2 Downlink Loss Allocation"]
        downlink_link_budget["D1.3 Preliminary Downlink Link Budget"]
    end
    subgraph ground_receive_segment ["G1 - Ground Station Reception and Reconstruction"]
        gs_pass_tracker["G1.1 Pass Prediction and Antenna Tracking"]
        gs_dish["G1.2 1.9 m S-Band Dish"]
        gs_rf_frontend["G1.3 Ground RF Front End"]
        gs_sdr["G1.4 Alen S-Band SDR-Rack"]
        gs_oqpsk_sync["G1.5 Doppler, Carrier, and Timing Recovery"]
        gs_ldpc_decode["G1.6 CADU Sync and LDPC Decode"]
        gs_ccsds_decode["G1.7 CCSDS Frame and Packet Recovery"]
        gs_cfdp_reassembly["G1.8 CFDP and Object Reconstruction"]
        gs_buoy_reconstruction["G1.9 Original Buoy Data Reconstruction"]
        gs_bit_verification["G1.10 Verification and Evidence"]
        gs_receipt_report["G1.11 Ground Receipt Report"]
    end
    buoy_logger -- "60-80 B sensor frame · Port 5 RS-485" --> buoy_rs485
    buoy_test_file_source -- "Test chunks + SHA-256 manifest" --> buoy_mcu
    buoy_rs485 -- "115200 8N1 · COBS · CRC-32C" --> buoy_mcu
    buoy_time_scheduler -- "UTC, pass opportunity, randomized transmit time" --> buoy_mcu
    buoy_mcu -- "Logger bytes + buoy ID + UTC + sequence" --> buoy_record_builder
    buoy_record_builder -- "81-101 B authenticated source record" --> buoy_fragmenter
    buoy_fragmenter -- "2-3 fragments · 6 B header + ≤44 B data" --> buoy_lorawan_mac
    buoy_lorawan_mac -- "LoRaWAN UnconfirmedDataUp · FPort 10 · AES-128 MIC" --> buoy_lr1121
    buoy_mcu -- "SPI 8 MHz + BUSY/RESET/DIO/GPIO control" --> buoy_lr1121
    buoy_lr1121 -- "868.300 MHz DR8 LR-FHSS · +14 dBm" --> buoy_tx_filter
    buoy_tx_filter -- "50 ohm RF · ≤1.0 dB total loss" --> buoy_antenna
    buoy_antenna -- "+14.0 dBm EIRP · linear polarization" --> uplink_propagation_segment
    uplink_geometry -- "Range and range-rate" --> uplink_doppler
    uplink_doppler -- "Frequency/time-varying channel" --> uplink_impairments
    uplink_impairments -- "Loss and noise allocations" --> uplink_link_budget
    uplink_propagation_segment -- "Weak 868.300 MHz LR-FHSS · up to +/-22 kHz Doppler" --> sat_uhf_antenna
    sat_uhf_antenna -- "50 ohm RHCP RF" --> sat_rx_switch
    sat_rx_switch -- "Selected antenna path" --> sat_rx_limiter
    sat_rx_limiter -- "Protected weak RF" --> sat_rx_preselector
    sat_rx_preselector -- "863-870 MHz preselected RF" --> sat_rx_lna
    sat_rx_lna -- "+22 dB low-noise amplification" --> sat_rx_channel_filter
    sat_rx_channel_filter -- "250 kHz conditioned RF" --> sat_ad9361_rx
    sat_clock_sync -- "10 MHz reference + predicted LO command" --> sat_ad9361_rx
    sat_ad9361_rx -- "Direct conversion to 12-bit I/Q" --> sat_rx_adc
    sat_rx_adc -- "1 MS/s complex · 32 Mbit/s packed" --> sat_fpga_conditioning
    sat_clock_sync -- "1 PPS epoch + Doppler polynomial" --> sat_fpga_conditioning
    sat_fpga_conditioning -- "250 kS/s corrected I/Q" --> sat_fpga_channelizer
    sat_fpga_channelizer -- "Hop candidates + soft GMSK metrics" --> sat_fpga_lrfhss
    sat_fpga_lrfhss -- "AXI4-Stream soft bits + erasures + timestamps" --> trevo_axi_dma
    trevo_axi_dma -- "DMA descriptors into 64 MiB DDR ring" --> sat_zynq_decode
    sat_zynq_decode -- "Valid fragment or invalid-candidate diagnostic" --> sat_rx_metadata
    sat_rx_metadata -- "SARI2-RX-PACKET + RF metadata" --> trevo_obc_data_link
    trevo_obc_data_link -- "3 Mbit/s RS-422 · COBS · sequence · CRC-32C" --> obc_comms_service
    trevo_obc_control_link -- "CSP/CAN configuration, start/stop, reset" --> sat_zynq_decode
    sat_zynq_decode -- "Heartbeat and decoder/RF telemetry" --> trevo_obc_control_link
    obc_comms_service -- "Authorized CRC-valid fragment" --> obc_fragment_reassembly
    obc_fragment_reassembly -- "Complete original buoy record" --> obc_record_validation
    obc_record_validation -- "Validated, enriched, deduplicated record" --> obc_secure_store
    obc_secure_store -- "Committed record file + SHA-256 manifest" --> obc_downlink_security
    obc_downlink_security -- "AES-256-GCM object + CFDP transaction" --> obc_downlink_queue
    obc_pass_scheduler -- "Time-tagged RX/TX mode and Doppler commands" --> trevo_obc_control_link
    obc_downlink_queue -- "Pass-bounded prioritized objects" --> downlink_cfdp
    downlink_cfdp -- "Metadata, FileData, EOF PDUs" --> downlink_space_packets
    downlink_space_packets -- "CCSDS packet multiplexing by virtual channel" --> downlink_tm_frame
    downlink_tm_frame -- "512 B TM frame · CRC-16" --> downlink_randomizer
    downlink_randomizer -- "4096 randomized bits" --> downlink_ldpc
    downlink_ldpc -- "8192-bit AR4JA rate-1/2 codeword" --> downlink_asm
    downlink_asm -- "CADU · ASM 0x1ACFFC1D + codeword" --> downlink_oqpsk_mapper
    downlink_oqpsk_mapper -- "250 ksym/s OQPSK symbols" --> downlink_rrc
    downlink_rrc -- "1 MS/s shaped complex I/Q · alpha 0.35" --> sat_ad9361_tx
    sat_clock_sync -- "10 MHz reference + transmit time" --> sat_ad9361_tx
    sat_ad9361_tx -- "Low-level 2.250 GHz OQPSK" --> sat_sband_driver_filter
    sat_sband_driver_filter -- "1 MHz filtered linear drive" --> sat_sband_pa
    sat_sband_pa -- "+30 dBm linear RF" --> sat_sband_coupler
    sat_sband_coupler -- "Monitored 50 ohm RF · ≤1 dB post-PA loss" --> sat_sband_antenna
    sat_sband_coupler -- "Forward/reflected power, PA current, temperature" --> trevo_obc_control_link
    sat_sband_antenna -- "+35.5 dBm EIRP · RHCP · 2.250 GHz" --> downlink_propagation_segment
    downlink_doppler -- "Time-varying carrier and range" --> downlink_impairments
    downlink_impairments -- "Loss and ground-noise allocations" --> downlink_link_budget
    downlink_propagation_segment -- "Weak OQPSK RF · up to +/-56 kHz Doppler" --> gs_dish
    gs_pass_tracker -- "Azimuth/elevation pointing commands" --> gs_dish
    gs_pass_tracker -- "UTC + predicted Doppler curve" --> gs_sdr
    gs_dish -- "2.250 GHz RHCP · +30.8 dBi receive gain" --> gs_rf_frontend
    gs_rf_frontend -- "Filtered, low-noise amplified 50 ohm RF" --> gs_sdr
    gs_sdr -- "1 MS/s time-tagged complex I/Q" --> gs_oqpsk_sync
    gs_oqpsk_sync -- "500 kbit/s soft coded bits" --> gs_ldpc_decode
    gs_ldpc_decode -- "4096-bit corrected randomized blocks" --> gs_ccsds_decode
    gs_ccsds_decode -- "Validated CCSDS Space Packets and CFDP PDUs" --> gs_cfdp_reassembly
    gs_cfdp_reassembly -- "Authenticated decrypted record objects" --> gs_buoy_reconstruction
    gs_buoy_reconstruction -- "Sensor dataset or reconstructed .txt bytes" --> gs_bit_verification
    gs_bit_verification -- "Bit-exact result + missing-range report" --> gs_receipt_report
    gs_receipt_report -- "Signed delivery confirmation through existing spacecraft command service" --> obc_downlink_queue
    obc_comms_fdir -- "Recovery, reset, antenna switch, or RF inhibit" --> trevo_obc_control_link
    trevo_obc_control_link -- "Heartbeat, bus errors, PLL/PA/RF health" --> obc_comms_fdir
```

</details>

<details>
<summary><b>🛰️ Full mission — power, sensing, avionics, comms, and ground</b> (7 segments, 75 blocks — full details in <a href="diagrams/BAHR-1_full_system_diagram.md">BAHR-1_full_system_diagram.md</a>)</summary>

```mermaid
flowchart TD
    subgraph buoy_full_system ["A - Red Sea Monitoring Buoy"]
        buoy_solar["Solar Array"]
        buoy_mppt["MPPT Charger"]
        buoy_battery["12 V Marine Battery"]
        buoy_power["Buoy Power Distribution"]
        buoy_scheduler["Hourly Acquisition Scheduler"]
        buoy_sensors["Environmental Sensors"]
        buoy_logger["NexSens Logger Data Output"]
        buoy_test_file_source["Optional .txt Test-File Source"]
        buoy_rs485["Isolated Logger Interface"]
        buoy_time_scheduler["Timing and Transmission Scheduler"]
        buoy_mcu["Communications Controller"]
        buoy_record_builder["Authenticated Source Record"]
        buoy_fragmenter["DR8 Fragmentation and Retry Ledger"]
        buoy_lorawan_mac["LoRaWAN MAC and Security"]
        buoy_lr1121["LR1121 LR-FHSS Modem"]
        buoy_tx_filter["RF Matching and Harmonic Filter"]
        buoy_antenna["Marine 868 MHz Antenna"]
    end
    subgraph uplink_propagation_segment ["B - 868.300 MHz LR-FHSS Uplink Channel"]
        uplink_geometry["LEO Geometry and Visibility"]
        uplink_doppler["Doppler and Frequency Uncertainty"]
        uplink_impairments["Losses, Noise, and Interference"]
        uplink_link_budget["Preliminary Uplink Link Budget"]
    end
    subgraph spacecraft_support ["C1 - 6U Core Avionics, EPS and Support"]
        sat_solar["6U Solar Arrays"]
        sat_mppt["EPS MPPT"]
        sat_battery["Flight Battery and BMS"]
        sat_pdu["Power Distribution Unit"]
        sat_power_rails["Spacecraft Power Rails"]
        power_mode["Load Shedding Controller"]
        main_obc["Main Flight OBC"]
        boot_stack["Boot and Initialization Stack"]
        flight_software["Flight Software Executive"]
        gnss["GNSS and Mission Time"]
        reference_clock["Reference Clock"]
        adcs["ADCS"]
        ttc_radio["Independent TT&C"]
        thermal_deployment["Thermal and Deployment Control"]
    end
    subgraph satellite_data_processing_segment ["C3 - TREVO SDR, OBC Processing and Storage"]
        trevo_axi_dma["FPGA-to-SoC AXI DMA"]
        trevo_obc_data_link["TREVO-to-OBC Data Plane"]
        obc_comms_service["OBC Communications Service"]
        obc_fragment_reassembly["Fragment Reassembly"]
        obc_record_validation["Record Validation and Enrichment"]
        obc_secure_store["Persistent Communications Store"]
        obc_downlink_security["Downlink Security and File Service"]
        obc_downlink_queue["Priority Downlink Queue"]
        obc_pass_scheduler["Communications Pass Scheduler"]
        trevo_obc_control_link["Command and Health Plane"]
        obc_comms_fdir["Communications Fault Detection and Recovery"]
    end
    subgraph cubesat_downlink_segment ["C4 - 2.250 GHz CubeSat Downlink Chain"]
        downlink_cfdp["CFDP PDU Generation"]
        downlink_space_packets["CCSDS Space Packets"]
        downlink_tm_frame["CCSDS TM Transfer Frame"]
        downlink_randomizer["CCSDS Randomizer"]
        downlink_ldpc["CCSDS LDPC Encoder"]
        downlink_asm["Attached Sync Marker and CADU"]
        downlink_oqpsk_mapper["OQPSK Bit Mapping"]
        downlink_rrc["RRC Pulse Shaping and Interpolation"]
        sat_ad9361_tx["DAC and S-Band Upconversion"]
        sat_sband_driver_filter["Driver and S-Band Channel Filter"]
        sat_sband_pa["Linear S-Band Power Amplifier"]
        sat_sband_coupler["Isolator, Coupler, and RF Monitor"]
        sat_sband_antenna["Flight-Proven S-Band Antenna"]
    end
    subgraph downlink_propagation_segment ["D - 2.250 GHz OQPSK Downlink Channel"]
        downlink_doppler["S-Band Doppler"]
        downlink_impairments["Downlink Loss Allocation"]
        downlink_link_budget["Preliminary Downlink Link Budget"]
        cubesat_receive_segment["C2 - 868.300 MHz CubeSat Receive Chain"]
    end
    subgraph ground_receive_segment ["E - Ground Station and Data Reconstruction"]
        gs_pass_tracker["Pass Prediction and Antenna Tracking"]
        gs_dish["1.9 m S-Band Dish"]
        gs_rf_frontend["Ground RF Front End"]
        gs_sdr["Alen S-Band SDR-Rack"]
        gs_oqpsk_sync["Doppler, Carrier, and Timing Recovery"]
        gs_ldpc_decode["CADU Sync and LDPC Decode"]
        gs_ccsds_decode["CCSDS Frame and Packet Recovery"]
        gs_cfdp_reassembly["CFDP and Object Reconstruction"]
        gs_buoy_reconstruction["Original Buoy Data Reconstruction"]
        gs_bit_verification["Verification and Evidence"]
        gs_receipt_report["Ground Receipt Report"]
        ground_ttc["Ground TT&C Transmitter"]
    end
    buoy_solar -- "[POWER] Solar DC" --> buoy_mppt
    buoy_mppt -- "[POWER] MPPT charging" --> buoy_battery
    buoy_battery -- "[POWER] 12 V battery bus" --> buoy_power
    buoy_power -- "[POWER] Switched 12 V" --> buoy_sensors
    buoy_power -- "[POWER] Logger supply" --> buoy_logger
    buoy_scheduler -- "[CMD] Start hourly cycle" --> buoy_logger
    buoy_logger -- "[CMD] Sensor power control" --> buoy_power
    buoy_sensors -- "[DATA] RS-232, RS-485 and SDI-12" --> buoy_logger
    boot_stack -- "[CONTROL] Start validated flight software" --> flight_software
    main_obc -- "[CONTROL] OBC execution" --> flight_software
    sat_solar -- "[POWER] Solar energy" --> sat_mppt
    sat_mppt -- "[POWER] Controlled battery charging" --> sat_battery
    sat_battery -- "[POWER] Primary battery bus" --> sat_pdu
    sat_pdu -- "[POWER] Protected regulated rails" --> sat_power_rails
    sat_battery -- "[TM] SOC, voltage, current and temperature" --> power_mode
    flight_software -- "[CMD] Mission power mode" --> power_mode
    power_mode -- "[CMD] Load enable and shedding" --> sat_pdu
    sat_power_rails -- "[POWER] OBC and avionics rail" --> main_obc
    sat_power_rails -- "[POWER] GNSS rail" --> gnss
    sat_power_rails -- "[POWER] ADCS rail" --> adcs
    sat_power_rails -- "[POWER] Essential TT&C rail" --> ttc_radio
    gnss -- "[DATA] Orbit and time solution" --> adcs
    adcs -- "[TM] Attitude and pointing status" --> flight_software
    flight_software -- "[CMD] Pass-pointing command" --> adcs
    thermal_deployment -- "[TM] Temperature and deployment state" --> flight_software
    flight_software -- "[CMD] Heater, deployment and RF inhibit" --> thermal_deployment
    ground_ttc -- "[RF/CMD] Ground telecommand uplink" --> ttc_radio
    ttc_radio -- "[CMD] Authenticated acknowledgement" --> flight_software
    buoy_logger -- "60-80 B sensor frame · Port 5 RS-485" --> buoy_rs485
    buoy_test_file_source -- "Test chunks + SHA-256 manifest" --> buoy_mcu
    buoy_rs485 -- "115200 8N1 · COBS · CRC-32C" --> buoy_mcu
    buoy_time_scheduler -- "UTC, pass opportunity, randomized transmit time" --> buoy_mcu
    buoy_mcu -- "Logger bytes + buoy ID + UTC + sequence" --> buoy_record_builder
    buoy_record_builder -- "81-101 B authenticated source record" --> buoy_fragmenter
    buoy_fragmenter -- "2-3 fragments · 6 B header + ≤44 B data" --> buoy_lorawan_mac
    buoy_lorawan_mac -- "LoRaWAN UnconfirmedDataUp · FPort 10 · AES-128 MIC" --> buoy_lr1121
    buoy_mcu -- "SPI 8 MHz + BUSY/RESET/DIO/GPIO control" --> buoy_lr1121
    buoy_lr1121 -- "868.300 MHz DR8 LR-FHSS · +14 dBm" --> buoy_tx_filter
    buoy_tx_filter -- "50 ohm RF · ≤1.0 dB total loss" --> buoy_antenna
    buoy_antenna -- "+14.0 dBm EIRP · linear polarization" --> uplink_propagation_segment
    uplink_geometry -- "Range and range-rate" --> uplink_doppler
    uplink_doppler -- "Frequency/time-varying channel" --> uplink_impairments
    uplink_impairments -- "Loss and noise allocations" --> uplink_link_budget
    uplink_propagation_segment -- "Weak 868.300 MHz LR-FHSS · up to +/-22 kHz Doppler" --> sat_uhf_antenna
    sat_uhf_antenna -- "50 ohm RHCP RF" --> sat_rx_switch
    sat_rx_switch -- "Selected antenna path" --> sat_rx_limiter
    sat_rx_limiter -- "Protected weak RF" --> sat_rx_preselector
    sat_rx_preselector -- "863-870 MHz preselected RF" --> sat_rx_lna
    sat_rx_lna -- "+22 dB low-noise amplification" --> sat_rx_channel_filter
    sat_rx_channel_filter -- "250 kHz conditioned RF" --> sat_ad9361_rx
    sat_clock_sync -- "10 MHz reference + predicted LO command" --> sat_ad9361_rx
    sat_ad9361_rx -- "Direct conversion to 12-bit I/Q" --> sat_rx_adc
    sat_rx_adc -- "1 MS/s complex · 32 Mbit/s packed" --> sat_fpga_conditioning
    sat_clock_sync -- "1 PPS epoch + Doppler polynomial" --> sat_fpga_conditioning
    sat_fpga_conditioning -- "250 kS/s corrected I/Q" --> sat_fpga_channelizer
    sat_fpga_channelizer -- "Hop candidates + soft GMSK metrics" --> sat_fpga_lrfhss
    sat_fpga_lrfhss -- "AXI4-Stream soft bits + erasures + timestamps" --> trevo_axi_dma
    trevo_axi_dma -- "DMA descriptors into 64 MiB DDR ring" --> sat_zynq_decode
    sat_zynq_decode -- "Valid fragment or invalid-candidate diagnostic" --> sat_rx_metadata
    sat_rx_metadata -- "SARI2-RX-PACKET + RF metadata" --> trevo_obc_data_link
    trevo_obc_data_link -- "3 Mbit/s RS-422 · COBS · sequence · CRC-32C" --> obc_comms_service
    trevo_obc_control_link -- "CSP/CAN configuration, start/stop, reset" --> sat_zynq_decode
    sat_zynq_decode -- "Heartbeat and decoder/RF telemetry" --> trevo_obc_control_link
    obc_comms_service -- "Authorized CRC-valid fragment" --> obc_fragment_reassembly
    obc_fragment_reassembly -- "Complete original buoy record" --> obc_record_validation
    obc_record_validation -- "Validated, enriched, deduplicated record" --> obc_secure_store
    obc_secure_store -- "Committed record file + SHA-256 manifest" --> obc_downlink_security
    obc_downlink_security -- "AES-256-GCM object + CFDP transaction" --> obc_downlink_queue
    obc_pass_scheduler -- "Time-tagged RX/TX mode and Doppler commands" --> trevo_obc_control_link
    obc_downlink_queue -- "Pass-bounded prioritized objects" --> downlink_cfdp
    downlink_cfdp -- "Metadata, FileData, EOF PDUs" --> downlink_space_packets
    downlink_space_packets -- "CCSDS packet multiplexing by virtual channel" --> downlink_tm_frame
    downlink_tm_frame -- "512 B TM frame · CRC-16" --> downlink_randomizer
    downlink_randomizer -- "4096 randomized bits" --> downlink_ldpc
    downlink_ldpc -- "8192-bit AR4JA rate-1/2 codeword" --> downlink_asm
    downlink_asm -- "CADU · ASM 0x1ACFFC1D + codeword" --> downlink_oqpsk_mapper
    downlink_oqpsk_mapper -- "250 ksym/s OQPSK symbols" --> downlink_rrc
    downlink_rrc -- "1 MS/s shaped complex I/Q · alpha 0.35" --> sat_ad9361_tx
    sat_clock_sync -- "10 MHz reference + transmit time" --> sat_ad9361_tx
    sat_ad9361_tx -- "Low-level 2.250 GHz OQPSK" --> sat_sband_driver_filter
    sat_sband_driver_filter -- "1 MHz filtered linear drive" --> sat_sband_pa
    sat_sband_pa -- "+30 dBm linear RF" --> sat_sband_coupler
    sat_sband_coupler -- "Monitored 50 ohm RF · ≤1 dB post-PA loss" --> sat_sband_antenna
    sat_sband_coupler -- "Forward/reflected power, PA current, temperature" --> trevo_obc_control_link
    sat_sband_antenna -- "+35.5 dBm EIRP · RHCP · 2.250 GHz" --> downlink_propagation_segment
    downlink_doppler -- "Time-varying carrier and range" --> downlink_impairments
    downlink_impairments -- "Loss and ground-noise allocations" --> downlink_link_budget
    downlink_propagation_segment -- "Weak OQPSK RF · up to +/-56 kHz Doppler" --> gs_dish
    gs_pass_tracker -- "Azimuth/elevation pointing commands" --> gs_dish
    gs_pass_tracker -- "UTC + predicted Doppler curve" --> gs_sdr
    gs_dish -- "2.250 GHz RHCP · +30.8 dBi receive gain" --> gs_rf_frontend
    gs_rf_frontend -- "Filtered, low-noise amplified 50 ohm RF" --> gs_sdr
    gs_sdr -- "1 MS/s time-tagged complex I/Q" --> gs_oqpsk_sync
    gs_oqpsk_sync -- "500 kbit/s soft coded bits" --> gs_ldpc_decode
    gs_ldpc_decode -- "4096-bit corrected randomized blocks" --> gs_ccsds_decode
    gs_ccsds_decode -- "Validated CCSDS Space Packets and CFDP PDUs" --> gs_cfdp_reassembly
    gs_cfdp_reassembly -- "Authenticated decrypted record objects" --> gs_buoy_reconstruction
    gs_buoy_reconstruction -- "Sensor dataset or reconstructed .txt bytes" --> gs_bit_verification
    gs_bit_verification -- "Bit-exact result + missing-range report" --> gs_receipt_report
    gs_receipt_report -- "Signed delivery confirmation through existing spacecraft command service" --> obc_downlink_queue
    obc_comms_fdir -- "Recovery, reset, antenna switch, or RF inhibit" --> trevo_obc_control_link
    trevo_obc_control_link -- "Heartbeat, bus errors, PLL/PA/RF health" --> obc_comms_fdir
    buoy_power -- "[POWER] Communications-controller rail" --> buoy_mcu
    buoy_battery -- "[TM] Battery voltage, current and temperature" --> buoy_record_builder
    buoy_scheduler -- "[CONTROL] Acquisition completion and transmit opportunity" --> buoy_time_scheduler
    main_obc -- "[IPC/DATA] Flight-OBC host interface to communications service" --> obc_comms_service
    flight_software -- "[CMD] Communications mode, policy and authorization" --> obc_comms_service
    obc_comms_service -- "[TM] Communications state, counters and faults" --> flight_software
    flight_software -- "[CMD] Mission mode and pass execution authorization" --> obc_pass_scheduler
    obc_comms_fdir -- "[FAULT] Escalation and safe-mode request" --> flight_software
    flight_software -- "[CMD] Recovery authorization and reset policy" --> obc_comms_fdir
    sat_power_rails -- "[POWER] Communications-storage rail" --> obc_secure_store
    sat_power_rails -- "[POWER] TREVO receive/transceiver rail" --> sat_ad9361_rx
    sat_power_rails -- "[POWER] TREVO SoC/FPGA rail" --> sat_zynq_decode
    sat_power_rails -- "[POWER] UHF front-end rail" --> sat_rx_lna
    sat_power_rails -- "[POWER] TREVO transmit/transceiver rail" --> sat_ad9361_tx
    sat_power_rails -- "[POWER] S-band PA rail" --> sat_sband_pa
    power_mode -- "[CMD] Payload receive-chain enable or load shed" --> sat_ad9361_rx
    power_mode -- "[CMD] PA enable, inhibit or emergency load shed" --> sat_sband_pa
    gnss -- "[CLOCK/DATA] UTC, 1 PPS, position and velocity" --> sat_clock_sync
    gnss -- "[DATA] Spacecraft position and UTC association" --> obc_record_validation
    reference_clock -- "[CLOCK] 10 MHz reference and holdover status" --> sat_clock_sync
    reference_clock -- "[CLOCK] Receiver RF reference" --> sat_ad9361_rx
    reference_clock -- "[CLOCK] Transmitter RF reference" --> sat_ad9361_tx
    adcs -- "[TM] Attitude, pointing error and readiness" --> obc_pass_scheduler
    obc_pass_scheduler -- "[CMD] Buoy-region or ground-station pointing request" --> adcs
    thermal_deployment -- "[TM/INTERLOCK] UHF antenna deployment and temperature" --> sat_uhf_antenna
    thermal_deployment -- "[TM/INTERLOCK] S-band antenna availability and temperature" --> sat_sband_antenna
    gs_receipt_report -- "[CMD] Signed delivery acknowledgement or retransmission request" --> ground_ttc
    ground_ttc -- "[RF/CMD] Independent authenticated command uplink" --> ttc_radio
    ttc_radio -- "[CMD] Authenticated ground command or receipt report" --> flight_software
    flight_software -- "[CMD] Retain, repeat or release acknowledged objects" --> obc_downlink_queue
```

</details>

Every block exercised by the flowgraphs appears in these chains, with its role in the full system visible.

## Spacecraft and buoy design

<p align="center"><img src="Design/SAT-1.png" alt="BAHR-1 6U CubeSat CAD model with labeled components" width="900"></p>

**The BAHR-1 6U CubeSat.** Our CAD model (`Design/overall_Assembly.f3z`) with the component layout that the communications chain lives in: the **SDR stack** on top is the TREVO-class payload that runs the receive-validate-store relay (flowgraph `02`), fed by the deployed **antennas**; the cylindrical **RGB+NIR camera** is the secondary payload that images only when a confirmed buoy alert calls for it; and the supporting avionics — **OBC, EPS, GPS, star tracker, sun sensor** — sit inside the 6U **chassis** under four deployed **solar panel** wings.

| Our buoy CAD model (`Design/Buoy.f3d`) | Dimensional baseline (NexSens CB-1250) |
|:---:|:---:|
| <img src="Design/Buoy.png" alt="BAHR-1 marine buoy CAD model" width="420"> | <img src="Design/Buoy%20Dim.png" alt="NexSens CB-1250 data buoy dimensional drawing" width="420"> |

**The marine node.** Left: our model of the buoy that talks to the satellite — three-panel solar tower, data well, foam hull, and single-point mooring down to the anchor. Right: the commercial platform it is based on, the NexSens CB-1250 data buoy (drawing © NexSens Technology): 48-inch hull, three 71 W solar panels, and an instrument cage for the water-quality suite. This is the platform class behind block **B1.1** of the [communications chain](diagrams/BAHR-1_communications_diagram.md) — the NexSens logger whose 60–80 byte records the entire link exists to deliver.

## How to run

Requires [GNU Radio](https://www.gnuradio.org/) 3.10+ (built with GRC 3.10.12); Python blocks use only NumPy and the standard library.

```
gnuradio-companion "GNU Radio Simulations/04_buoy_trevo_ground_file_poc.grc"
```

- **No hardware:** `04`, `90`, `91` — open, press run. Each produces live GUI evidence plus a CSV report, and fixed random seeds mean you see the same numbers we did.
- **Hardware:** `01`/`03` need a USRP B210 (UHD); `02` targets the TREVO's AD9361 through gr-iio. Gains and attenuations are bench-safe starting values for conducted testing.

## Design choices at a glance

| Decision | Reason | Evidence |
|---|---|---|
| **LR-FHSS @ 868.300 MHz** uplink | Recovers +14 dBm buoys from LEO, many nodes at once, hopping tolerates Doppler and interference | `04`, `90` |
| **OQPSK + LDPC 1/2 (CCSDS) @ 2.250 GHz** downlink | 250 kbit/s empties the daily queue with margin; standard CCSDS keeps the ground segment interoperable | `04`, `02`/`03` |
| **Store-and-forward with on-board validation** | A record is accepted once, stored once, deleted only after verified delivery — an alert that holds up as evidence | `02`, `04` |
| **Predicted-Doppler removal + tracking loops** | The 550 km / 35° orbit swings ±22 kHz at 868 MHz; prediction removes ~99%, loops absorb the rest | `91`, `02`/`03` |
| **GMSK for the bench downlink** | Constant envelope lets the demonstrator run a nonlinear PA at full efficiency through the identical framing/FEC chain | `02`/`03` |

---

*BAHR-1 — bahr (بحر) is the Arabic word for sea. Team BAHR, Saudi Space Agency SARI-II mission concept competition, 2026.*
