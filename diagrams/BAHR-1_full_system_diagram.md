# BAHR-1 Full System Architecture

The whole BAHR-1 mission in seven segments: the Red Sea monitoring buoy (power, sensing, and communications), the 868.300 MHz LR-FHSS uplink channel, the 6U CubeSat core avionics, the TREVO SDR processing and storage, the 2.250 GHz downlink chain, the OQPSK downlink channel, and the ground station with data reconstruction.

## Diagram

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

## Block-by-block details

### A - Red Sea Monitoring Buoy

- **Mission:** Acquire Red Sea environmental data and transmit it to SARI-2
- **Acquisition cycle:** One nominal acquisition cycle per hour
- **Hardware boundary:** Solar generation, marine battery, sensors, NexSens logger, communications controller, LR1121 RF chain, and external antenna
- **Source from supplied buoy diagram:** NexSens logger produces a 60-80 byte packed sensor/diagnostic frame on an hourly cycle
- **Communications:** 868.300 MHz EU868 LR-FHSS DR8 buoy uplink

| Block | Details |
|---|---|
| **Solar Array** | **Configuration:** Two parallel solar panels<br>**Power:** 30 W per panel |
| **MPPT Charger** | **Function:** Maximum-power-point tracking and battery charging<br>**Float voltage:** Approximately 13.8 V |
| **12 V Marine Battery** | **Telemetry:** Voltage, current and temperature |
| **Buoy Power Distribution** | **Outputs:** 9–36 VDC main rail; switched 12 V sensor rail<br>**Protection:** Fuses, disconnect, transient and reverse-polarity protection<br>**Grounding:** Single-reference power and signal ground |
| **Hourly Acquisition Scheduler** | **Minute 00:** Wake logger and enable sensors<br>**Minutes 01 05:** Acquire nitrate, wave and water-quality data<br>**Minute 05:** Disable sensors and build payload<br>**Minute 10:** Transfer payload to modem<br>**Minute 12:** Enter low-power sleep |
| **Environmental Sensors** | **Suna v2:** Nitrate sensor; RS-232 Port 3; switched 12 V; Hydro-Wiper<br>**Svs 603:** Wave IMU; RS-485 Port 4; 12 V; three-minute wave burst<br>**Exo2 or manta:** Multiparameter sonde; SDI-12 Port 2; switched 12 V<br>**Internal:** GPS, logger diagnostics, temperature and humidity |
| **NexSens Logger Data Output** | **Hardware:** NexSens X2-CB / X3-SUB class logger<br>**Input:** Sampled water-quality, nitrate, wave, GNSS, battery, and logger-health values<br>**Operation:** Aggregate and pack the measurement set<br>**Output:** 60-80 byte binary sensor/diagnostic frame<br>**Schedule:** Nominally hourly; measurement complete before communications window<br>**Port:** Port 5 half-duplex RS-485<br>**Supplied wiring:** Pin 3 A+, Pin 4 B-, Pin 5 signal reference; verify against the purchased logger cable drawing |
| **Optional .txt Test-File Source** | **Input:** Binary-safe .txt file<br>**Operation:** Assign file_id, total_length, byte_offset, and SHA-256 manifest; split into record payloads<br>**Output:** Same record interface used by live sensors<br>**Purpose:** Bit-for-bit end-to-end proof of concept |
| **Isolated Logger Interface** | **Hardware:** TI ISO1410 plus isolated logic supply and surge/ESD network<br>**Electrical:** 2-wire RS-485, A+/B-, 120 ohm termination<br>**Line rate:** 115200 bit/s, 8N1<br>**Logical protocol:** SARI2-HOST/1 request/response<br>**Framing:** COBS with 0x00 delimiter<br>**Integrity:** Header sequence plus CRC-32C<br>**Flow control:** Controller ACK/NAK; logger retries three times then retains the source record |
| **Timing and Transmission Scheduler** | **Time source:** GNSS UTC and RTC holdover<br>**Pass data:** Uploaded pass table or conservative periodic opportunity schedule<br>**Nominal cycle:** Hourly record generation; transmit near predicted satellite visibility<br>**Collision reduction:** Buoy-ID-seeded random delay<br>**Duty cycle guard:** Token-bucket airtime accounting blocks transmissions that exceed the authorized sub-band limit<br>**No ack behavior:** Transmit each fragment twice and continue; do not wait for RX1/RX2 |
| **Communications Controller** | **Hardware:** STM32U575ZI<br>**Firmware:** Secure boot, logger driver, record builder, fragment scheduler, LoRa Basics Modem host, watchdog<br>**Clock:** GNSS UTC when valid; temperature-compensated RTC holdover otherwise<br>**Nonvolatile state:** Buoy ID, keys, FCntUp, record sequence, retry ledger, seven-day local record cache<br>**Radio interface:** SPI at 8 MHz plus BUSY, RESET, DIO interrupt, and RF-switch GPIO<br>**Failure action:** Reset radio after timeout; preserve counters and unsent records across reset |
| **Authenticated Source Record** | **Format:** SARI2-BUOY-RECORD v1, network byte order<br>**Fields bytes:** version 1 \| message_type 1 \| buoy_id 4 \| UTC seconds 6 \| record_sequence 4 \| payload_length 1 \| payload 60-80 \| CRC-32C 4<br>**Typical total:** 81-101 bytes<br>**Timestamp quality:** GNSS_LOCKED, RTC_HOLDOVER, or UNSYNCHRONIZED flag<br>**Test file extension:** file_id 4 \| byte_offset 4 \| total_length 4; SHA-256 sent in manifest record<br>**Integrity scope:** CRC-32C covers the complete record except its CRC field |
| **DR8 Fragmentation and Retry Ledger** | **Reason:** EU868 DR8 application payload is limited to 50 bytes<br>**Fragment header:** record_sequence_low16 2 \| fragment_index 1 \| fragment_count 1 \| data_length 1 \| header_CRC8 1<br>**Fragment data:** 0-44 bytes<br>**Typical fragment count:** 2 fragments for records up to 88 bytes; 3 fragments for 89-101 bytes<br>**Ordering:** Zero-based fragment index<br>**Retry:** Two transmissions per fragment, randomized 5-15 s apart<br>**Expiry:** Retain source record for seven days; do not reuse record sequence within retention horizon |
| **LoRaWAN MAC and Security** | **Version:** LoRaWAN 1.0.4<br>**Activation:** ABP because this baseline has no satellite-to-buoy return link<br>**Message:** UnconfirmedDataUp<br>**Fport:** 10<br>**Identity:** DevAddr maps uniquely to buoy_id<br>**Counter:** 32-bit FCntUp, monotonic and checkpointed before transmission<br>**Security:** AES-128 network/application session keys and 32-bit MIC<br>**Mac payload max:** 58 bytes<br>**Application payload max:** 50 bytes with no FOpts |
| **LR1121 LR-FHSS Modem** | **Hardware:** Semtech LR1121<br>**Carrier:** 868.300 MHz<br>**Regional rate:** EU868 LR-FHSS DR8<br>**Modulation:** LR-FHSS GMSK micro-bursts<br>**Operating channel width:** 137 kHz<br>**Hop bandwidth:** 488 Hz<br>**Hop grid:** 3.9 kHz<br>**Coding rate:** 1/3<br>**Information bitrate:** 162 bit/s<br>**Header repetitions:** 3<br>**Payload hop time:** 102.4 ms<br>**Header hop time:** 233.472 ms<br>**Conducted power:** +14 dBm<br>**Reference:** 32 MHz TCXO, design target at most 0.5 ppm over operating temperature<br>**Simulation sample rate:** 1 MS/s in GNU Radio; the LR1121 performs the flight PHY internally |
| **RF Matching and Harmonic Filter** | **Input:** +14 dBm nominal from LR1121<br>**Network:** 868 MHz reference matching, RF switch, low-pass/harmonic filter, ESD protection<br>**Passband:** 863-870 MHz<br>**Total loss:** At most 1.0 dB including connector and short feed<br>**Impedance:** 50 ohm<br>**Acceptance:** Return loss at least 10 dB at 868.300 MHz; harmonics satisfy the authorized emission mask |
| **Marine 868 MHz Antenna** | **Selected model:** Taoglas TD.95.6H31<br>**Type:** Ground-plane-independent omnidirectional dipole<br>**Frequency range:** 860-928 MHz<br>**Gain used in budget:** +1.0 dBi<br>**Polarization:** Linear<br>**Impedance:** 50 ohm<br>**Environment:** IP67 outdoor enclosure<br>**Nominal eirp:** +14.0 dBm<br>**Installation:** Vertical, above conductive buoy hardware and clear of solar-panel shadowing |

### B - 868.300 MHz LR-FHSS Uplink Channel

- **Link:** 868.300 MHz EU868 LR-FHSS DR8
- **Direction:** Buoy to spacecraft only
- **Channel model:** LEO free-space plus atmosphere, polarization mismatch, attitude loss, Doppler, oscillator offset, interference, and noise

| Block | Details |
|---|---|
| **LEO Geometry and Visibility** | **Orbit baseline:** 550 km circular<br>**Range cases:** 550 / 1200 / 2000 km<br>**Operational mask:** Use mission-approved elevation mask; 2000 km is the worst design range<br>**Relative velocity:** Approximately 7.5 km/s maximum line-of-sight component<br>**Visibility:** Pass duration and AOS/LOS generated by OBC and ground orbit propagators |
| **Doppler and Frequency Uncertainty** | **Leo doppler:** Approximately +/-22 kHz at 868.300 MHz<br>**Doppler rate:** Predicted from orbit and buoy coordinates; residual tracked by SDR<br>**Buoy tcxo error:** Target at most +/-0.5 ppm, approximately +/-434 Hz<br>**Satellite lo error:** Disciplined by spacecraft 10 MHz reference<br>**Receiver strategy:** Apply coarse predicted Doppler before resolving each 488 Hz hop |
| **Losses, Noise, and Interference** | **Atmosphere:** 0.3 dB design loss<br>**Polarization:** 3.0 dB fixed linear-to-circular mismatch<br>**Attitude pointing:** 2.0 dB design allowance<br>**Pre lna loss:** 1.5 dB maximum<br>**Receiver noise figure:** 1.5 dB maximum<br>**Thermal noise 488 hz:** -145.62 dBm at 290 K including receiver NF<br>**Interference response:** 137 kHz capture, hop-wise occupancy rejection, CRC/MIC rejection, and duplicate combining |
| **Preliminary Uplink Link Budget** | **Equation:** Pr = EIRP - FSPL - atmosphere - polarization - pointing + Grx - pre-LNA loss<br>**Eirp:** +14.0 dBm<br>**Fspl best nominal worst:** 146.03 / 152.80 / 157.24 dB<br>**Satellite gain:** +8.0 dBi minimum at boresight<br>**Received power:** -130.83 / -137.60 / -142.04 dBm<br>**C n0:** 41.67 / 34.90 / 30.46 dB-Hz<br>**Eb n0 at 162 bps:** 19.57 / 12.80 / 8.36 dB before implementation loss<br>**Receiver acceptance target:** Demonstrate PER at most 1 percent at C/N0 = 27.5 dB-Hz with flight-equivalent Doppler<br>**Worst case reserve:** 2.96 dB above the receiver acceptance target |

### C1 - 6U Core Avionics, EPS and Support

- **Scope:** Core spacecraft functions supporting the communications mission
- **Integration:** Provides power, timing, pointing, deployment, safe-mode control, and independent TT&C to the updated communications chain

| Block | Details |
|---|---|
| **6U Solar Arrays** | **Function:** Generate spacecraft electrical power from sunlight |
| **EPS MPPT** | **Function:** Operate the solar arrays at maximum power and control battery charging |
| **Flight Battery and BMS** | **Telemetry:** Voltage, current, SOC, cells and temperature |
| **Power Distribution Unit** | **Protection:** Electronic fuses and latching current limiters<br>**Functions:** Load switching, overcurrent and undervoltage protection |
| **Spacecraft Power Rails** | **Safe:** OBC, watchdog, EPS and TT&C<br>**Avionics:** OBC and storage<br>**Payload:** TREVO and RF receiver<br>**Rf pa:** Driver and downlink PA<br>**Support:** ADCS, GNSS, thermal and deployment |
| **Load Shedding Controller** | **Inputs:** SOC, voltage, current, temperature and mission mode<br>**Actions:** Disable PA, SDR or nonessential loads<br>**Safe mode:** Maintain OBC and TT&C |
| **Main Flight OBC** | **Role:** Primary spacecraft brain |
| **Boot and Initialization Stack** | **Functions:** Memory initialization, self-test and image validation<br>**Fallback:** Golden flight image and recovery mode |
| **Flight Software Executive** | **Functions:** Task scheduling, IPC, mode management and watchdogs<br>**Modes:** Boot, idle, low-power, buoy RX, processing, downlink and safe mode |
| **GNSS and Mission Time** | **Outputs:** UTC, PPS, position, velocity and orbit solution<br>**Users:** OBC, ADCS and Doppler predictor |
| **Reference Clock** | **Outputs:** AD9361 RF reference and FPGA sample reference<br>**Discipline:** GNSS PPS where supported |
| **ADCS** | **Sensors:** Sun sensors, magnetometers and gyroscopes<br>**Actuators:** Reaction wheels and magnetorquers<br>**Role:** Pass pointing, antenna pointing and safe-mode attitude |
| **Independent TT&C** | **Purpose:** Commands, health telemetry and acknowledgements<br>**Safe mode:** Remains available on essential rail |
| **Thermal and Deployment Control** | **Thermal:** Battery, TREVO and PA sensors; heaters as required<br>**Deployment:** Solar panels and antennas<br>**Interlock:** Prevent RF transmission before antenna deployment |

### C3 - TREVO SDR, OBC Processing and Storage

- **Scope:** Decoded buoy fragments from TREVO through validated, persistent, prioritized downlink data
- **Processing split:** TREVO FPGA handles deterministic sample DSP; TREVO Linux handles PHY/MAC; OBC flight software owns mission validation, storage, scheduling, and fault policy

| Block | Details |
|---|---|
| **FPGA-to-SoC AXI DMA** | **Physical:** AXI4-Stream from FPGA to AXI DMA to Zynq DDR<br>**Word width:** 32 bits plus sideband timestamp/status<br>**Buffer:** 64 MiB circular DMA ring<br>**Interrupts:** Descriptor complete, high-water, overflow, and error<br>**Cache policy:** Coherent or explicitly flushed DMA buffers<br>**Backpressure:** AXI tready; preserve valid-packet descriptors before raw diagnostic samples |
| **TREVO-to-OBC Data Plane** | **Electrical:** Full-duplex differential RS-422, separate TX and RX pairs, 120 ohm termination<br>**Line rate:** 3 Mbit/s, 8N1<br>**Frame:** 0x00-delimited COBS envelope<br>**Logical fields:** magic 2 \| version 1 \| type 1 \| sequence 4 \| length 2 \| header_CRC16 2 \| payload \| CRC-32C 4<br>**Buffers:** 64 KiB transmit and receive rings at each endpoint<br>**Flow control:** Credit messages and ACK/NAK by frame sequence<br>**Retry:** Three retries at 100 ms spacing, then raise COMMS_DATA_LINK fault<br>**Capacity:** More than 8 times the 250 kbit/s information downlink requirement after framing overhead |
| **OBC Communications Service** | **Hardware:** Alen Space 6U-platform OBC / DARA-class Cortex-M7<br>**Software:** FreeRTOS flight software task set with hardware watchdog<br>**Input:** SARI2-RX-PACKET frames from TREVO<br>**Operations:** Schema check, length check, source authorization, time-quality check, and routing<br>**Priority:** Distress/alarm > calibration > routine sensor > diagnostics > raw I/Q<br>**Output:** Validated fragment object or rejection telemetry |
| **Fragment Reassembly** | **Key:** buoy_id plus record_sequence<br>**Checks:** fragment_count consistency, unique fragment_index, per-fragment CRC8, complete byte count<br>**Timeout:** Retain incomplete assemblies for seven days<br>**Duplicate policy:** Keep the fragment copy with the best valid decoder metric; count all diversity copies<br>**Complete output:** Original SARI2-BUOY-RECORD byte stream<br>**Incomplete output:** Missing-fragment bitmap for operations telemetry |
| **Record Validation and Enrichment** | **Integrity:** Verify full-record CRC-32C<br>**Identity:** Cross-check record buoy_id against provisioned DevAddr mapping<br>**Anti duplicate:** buoy_id plus record_sequence plus record CRC-32C<br>**Timestamp:** Preserve buoy UTC and add spacecraft receive UTC<br>**Position:** Add spacecraft ECEF position/velocity and geodetic subpoint at reception<br>**Corruption policy:** Store rejected record only in bounded diagnostics; never downlink as valid science data |
| **Persistent Communications Store** | **Media:** Two independent industrial SLC microSD devices, minimum 8 GB each, mirrored record files<br>**Index:** A/B journaled queue index in nonvolatile memory<br>**Record file:** BUOY_&lt;buoy_id>_&lt;UTC>_&lt;record_sequence>.s2b<br>**Write method:** Write temporary object, fsync, verify CRC-32C, atomically commit index<br>**Protection:** Per-record CRC-32C, file SHA-256, monotonically increasing journal generation<br>**Reset behavior:** Replay journal and verify committed objects before returning them to the queue<br>**Retention:** At least 30 days after first downlink; delete only after verified ground receipt or storage emergency policy |
| **Downlink Security and File Service** | **File delivery:** CCSDS CFDP Class 1 unacknowledged file transfer<br>**Confidentiality:** AES-256-GCM at the mission data-object layer<br>**Nonce:** spacecraft_id plus downlink_sequence plus epoch<br>**Authentication:** 16-byte GCM tag<br>**Manifest:** buoy_id, record range, byte count, record CRC list, and SHA-256<br>**Key handling:** Keys loaded through the spacecraft secure command service and never emitted in telemetry |
| **Priority Downlink Queue** | **Queue key:** priority, age, buoy_id, record_sequence<br>**Selection:** Oldest highest-priority undelivered object first<br>**Pass budget:** Limit selected bytes to predicted contact duration times conservative net rate<br>**Repeat:** Repeat unacknowledged objects on later passes<br>**Ground receipt:** Ground receipt report marks object DELIVERED; object remains protected until retention timer expires<br>**Storage pressure:** Delete acknowledged oldest objects first; never delete unacknowledged alarm records automatically |
| **Communications Pass Scheduler** | **Inputs:** Orbit state/TLE, buoy coordinates, ground-site coordinates, attitude availability, queue depth<br>**Buoy rx timing:** Configure and warm receiver 120 s before predicted buoy-region AOS<br>**Downlink timing:** Prepare files 120 s before ground AOS; enable S-band chain 60 s before AOS<br>**Mutual exclusion:** Prevent S-band TX from desensitizing 868 MHz RX unless coexistence test proves simultaneous operation<br>**Abort:** Stop RF on loss of time validity, PA fault, OBC command, or spacecraft safe-mode request |
| **Command and Health Plane** | **Electrical:** CAN_H/CAN_L differential bus, 120 ohm termination at bus ends<br>**Protocol:** CAN 2.0B at 1 Mbit/s with CubeSat Space Protocol<br>**Commands:** LOAD_CONFIG, SET_FREQ, LOAD_DOPPLER, RX_START, RX_STOP, TX_START, TX_STOP, SET_GAIN, SELF_TEST, RESET<br>**Telemetry:** State, heartbeat, temperatures, voltages reported by payload electronics, PLL lock, RSSI, buffer fill, packet counts, PA forward/reflected power<br>**Timeout:** Missing three heartbeats causes OBC-controlled TREVO reset and safe RF shutdown |
| **Communications Fault Detection and Recovery** | **Monitors:** TREVO heartbeat, decoder stalls, DMA overflow, RS-422 CRC errors, CAN errors, queue corruption, PLL unlock, PA reflected power<br>**Recovery order:** Restart software task; reset radio channel; reset TREVO; switch antenna path; disable payload RF and report fault<br>**Watchdogs:** Independent OBC hardware watchdog and TREVO service watchdog<br>**Safe state:** Both payload transmit chains disabled; stored buoy records retained<br>**Evidence:** Every recovery increments a persistent fault counter and captures time-tagged health telemetry |

### C4 - 2.250 GHz CubeSat Downlink Chain

- **Carrier:** 2.250 GHz
- **Waveform:** OQPSK with CCSDS AR4JA LDPC rate 1/2
- **Information rate:** 250 kbit/s nominal before physical framing overhead

| Block | Details |
|---|---|
| **CFDP PDU Generation** | **Input:** Selected encrypted data objects and manifests<br>**Mode:** CCSDS CFDP Class 1<br>**Functions:** Metadata PDU, file-data PDUs, EOF PDU, transaction sequence<br>**Recovery:** Ground identifies missing transactions; spacecraft repeats until receipt report or retention limit<br>**Output:** CFDP byte stream |
| **CCSDS Space Packets** | **Primary header:** Version 0 \| type 0 \| secondary-header flag 1 \| APID mission-configured \| sequence flags \| 14-bit sequence \| packet length<br>**Secondary header:** Spacecraft UTC, service type/subtype, downlink object ID<br>**Payload:** CFDP PDU segment<br>**Integrity:** Object AES-GCM tag plus source-record CRC-32C; packet length checked at receiver<br>**Output:** Variable-length CCSDS packets |
| **CCSDS TM Transfer Frame** | **Frame length:** 512 bytes fixed, including frame error-control field<br>**Fields:** version \| mission-assigned spacecraft ID \| virtual channel ID \| master/virtual counters \| data field \| FECF<br>**Virtual channels:** VC0 buoy data; VC1 communications health; VC7 idle/fill<br>**Fecf:** CRC-16<br>**Idle fill:** PN fill when queued data is insufficient<br>**Output:** 4096-bit LDPC information block |
| **CCSDS Randomizer** | **Input:** 4096-bit TM frame<br>**Operation:** CCSDS TM pseudo-randomizer sequence reset at each codeblock<br>**Purpose:** Ensure transition density and avoid spectral lines<br>**Output:** Randomized 4096-bit block |
| **CCSDS LDPC Encoder** | **Standard:** CCSDS 131.0-B-5<br>**Family:** AR4JA<br>**Code:** (8192,4096)<br>**Rate:** 1/2<br>**Input block:** 4096 bits<br>**Output codeword:** 8192 bits<br>**Information rate:** 250 kbit/s nominal<br>**Coded bit rate:** 500 kbit/s excluding ASM overhead<br>**Implementation:** TREVO FPGA streaming encoder |
| **Attached Sync Marker and CADU** | **Asm:** 0x1ACFFC1D, 32 bits<br>**Placement:** Prepend to every 8192-bit LDPC codeword<br>**Cadu size:** 1028 bytes<br>**Cadu time:** Approximately 16.448 ms at 500 kbit/s<br>**Net note:** ASM and higher-layer headers reduce usable payload below the nominal 250 kbit/s information rate |
| **OQPSK Bit Mapping** | **Input:** 500 kbit/s serial coded bits<br>**Mapping:** Alternate coded bits to I and Q branches<br>**Q offset:** Delay Q branch by one-half symbol, 2 microseconds<br>**Symbol rate:** 250 ksym/s<br>**Constellation:** OQPSK<br>**Output:** I/Q symbols at one sample/symbol |
| **RRC Pulse Shaping and Interpolation** | **Filter:** Root-raised-cosine<br>**Rolloff:** 0.35<br>**Samples per symbol:** 4<br>**Complex sample rate:** 1 MS/s<br>**Occupied bandwidth:** 337.5 kHz<br>**Implementation:** TREVO FPGA interpolating FIR<br>**Output:** Complex baseband I/Q samples |
| **DAC and S-Band Upconversion** | **Platform:** TREVO wideband transceiver, AD9361-class transmit path<br>**Input:** 1 MS/s complex baseband<br>**Dac:** 12-bit I and Q<br>**Lo:** 2.250 GHz<br>**Analog tx bandwidth:** 500 kHz minimum<br>**Corrections:** I/Q gain/phase calibration, LO-leakage null, digital gain control<br>**Output:** Low-level 2.250 GHz OQPSK RF |
| **Driver and S-Band Channel Filter** | **Implementation:** Mission-custom TREVO S-band frontend<br>**Center:** 2.250 GHz<br>**Passband:** 1 MHz<br>**Insertion loss:** At most 1.0 dB before final PA gain is calibrated<br>**Rejection:** At least 40 dB at allocated out-of-band mask points<br>**Driver output:** Set for the PA linear operating point<br>**Health:** PLL lock and driver current |
| **Linear S-Band Power Amplifier** | **Frequency:** 2.250 GHz<br>**Gain:** Approximately 30 dB, calibrated<br>**Linear output:** +30 dBm nominal<br>**Compression headroom:** At least 3 dB output backoff<br>**Linearity acceptance:** OQPSK EVM at most 10 percent and spectral mask compliance<br>**Protection:** Current limit, overtemperature shutdown, RF inhibit, and reflected-power trip<br>**Fault state:** RF muted and persistent fault telemetry |
| **Isolator, Coupler, and RF Monitor** | **Purpose:** Protect PA and measure forward/reflected RF power<br>**Post pa loss:** Included in 1.0 dB total PA-to-antenna allocation<br>**Telemetry:** Forward power, reflected power, inferred VSWR, PA current, PA temperature<br>**Trip:** Mute PA on excessive reflected power or antenna-path fault |
| **Flight-Proven S-Band Antenna** | **Selected model:** Anywaves S-Band TT&C antenna<br>**Frequency range:** 2.025-2.29 GHz<br>**Polarization:** RHCP<br>**Gain:** Greater than +6.5 dBi boresight; greater than +4.5 dBi at +/-30 degrees<br>**Beam:** Hemispherical, HPBW greater than 90 degrees<br>**Impedance:** 50 ohm SMA interface<br>**Nominal eirp:** +35.5 dBm boresight<br>**Heritage:** TRL 9 and flight heritage |

### D - 2.250 GHz OQPSK Downlink Channel

- **Link:** 2.250 GHz OQPSK, CCSDS LDPC rate 1/2
- **Channel model:** LEO free-space, atmosphere, polarization, antenna pointing, Doppler, oscillator error, and ground receiver noise

| Block | Details |
|---|---|
| **S-Band Doppler** | **Maximum:** Approximately +/-56 kHz<br>**Prediction:** Ground TLE/orbit propagator produces time-tagged Doppler curve<br>**Compensation:** SDR NCO removes predicted shift; carrier loop removes residual<br>**Sample rate:** 1 MS/s leaves adequate acquisition coverage around the 337.5 kHz waveform |
| **Downlink Loss Allocation** | **Atmosphere:** 0.5 dB<br>**Polarization:** 0.5 dB<br>**Spacecraft pointing:** 2.0 dB<br>**Ground feed:** 0.5 dB<br>**Ground receiver nf:** 1.0 dB<br>**Thermal noise 337 5 khz:** -117.72 dBm at 290 K including receiver NF |
| **Preliminary Downlink Link Budget** | **Equation:** Pr = EIRP - FSPL - atmosphere - polarization - pointing + Gground - feed<br>**Eirp:** +35.5 dBm<br>**Fspl best nominal worst:** 154.30 / 161.08 / 165.51 dB<br>**Ground gain:** +30.8 dBi<br>**Received power:** -91.50 / -98.28 / -102.71 dBm<br>**C n in 337 5 khz:** 26.22 / 19.44 / 15.01 dB<br>**Information eb n0:** 27.52 / 20.74 / 16.31 dB before implementation loss<br>**Qualification floor:** 7.0 dB information Eb/N0 including implementation allowances<br>**Worst case reserve:** 9.31 dB above qualification floor<br>**Limiting element:** Operational coverage is more sensitive to spacecraft antenna off-boresight gain and ground elevation mask than to thermal-noise margin |
| **C2 - 868.300 MHz CubeSat Receive Chain** | **Hardware boundary:** External deployable antenna through TREVO RF/FPGA/SoC payload<br>**Operating mode:** BUOY_RX_PREP, ACQUIRE, TRACK, DECODE, or STANDBY |

### E - Ground Station and Data Reconstruction

- **Selected system:** Alen Space GS-Kit with S-Band SDR-Rack and processing server
- **Output:** Verified original buoy sensor record or bit-identical .txt file

| Block | Details |
|---|---|
| **Pass Prediction and Antenna Tracking** | **Inputs:** TLE/orbit solution, ground coordinates, UTC<br>**Operations:** Predict AOS/LOS, azimuth, elevation, range, range rate, and Doppler<br>**Hardware:** Azimuth/elevation rotors and control computer<br>**Timing:** Start tracking and recording 60 s before predicted AOS<br>**Clock:** GPS-disciplined 10 MHz and 1 PPS |
| **1.9 m S-Band Dish** | **Type:** Tracked parabolic reflector<br>**Diameter:** 1.9 m<br>**Frequency:** 2.250 GHz<br>**Polarization:** RHCP feed<br>**Gain used in budget:** +30.8 dBi at 60 percent aperture efficiency<br>**Pointing:** Closed-loop rotor tracking; log azimuth/elevation error<br>**Faults:** Rotor limit, wind stow, feed detuning, obstruction, polarization error |
| **Ground RF Front End** | **Chain:** Feed -> lightning protection -> 2.20-2.29 GHz BPF -> mast LNA -> coax/diplexer<br>**Lna gain:** At least 30 dB<br>**System noise figure:** At most 1.0 dB<br>**Feed loss:** At most 0.5 dB before LNA<br>**Impedance:** 50 ohm<br>**Telemetry:** LNA current, temperature, noise floor, calibration tone response |
| **Alen S-Band SDR-Rack** | **Rf input:** 2.250 GHz OQPSK plus Doppler<br>**Capture rate:** 1 MS/s complex I/Q<br>**Reference:** External GPSDO 10 MHz and 1 PPS<br>**Tuning:** 2.250 GHz plus predicted Doppler NCO<br>**Recording:** Time-tagged raw I/Q file for every pass<br>**Output:** Complex baseband stream to GNU Radio receiver |
| **Doppler, Carrier, and Timing Recovery** | **Operations:** Predicted Doppler wipeoff, DC/IQ correction, AGC, RRC matched filter, symbol timing, residual carrier tracking<br>**Rrc:** Alpha 0.35<br>**Symbol rate:** 250 ksym/s<br>**Samples per symbol:** 4 at capture, then decimate after synchronization<br>**Demodulation:** Undo Q half-symbol offset and generate soft I/Q bit metrics<br>**Output:** 500 kbit/s soft coded-bit stream |
| **CADU Sync and LDPC Decode** | **Frame sync:** Correlate 0x1ACFFC1D ASM<br>**Code:** CCSDS AR4JA (8192,4096), rate 1/2<br>**Decoder:** Soft-decision layered min-sum or sum-product with early termination<br>**Output:** 4096-bit randomized information block<br>**Telemetry:** ASM correlation, iterations, corrected errors, decoder convergence, frame-erasure count |
| **CCSDS Frame and Packet Recovery** | **Operations:** Derandomize, verify TM FECF CRC-16, remove idle fill, reorder virtual-channel frames, extract CCSDS Space Packets<br>**Checks:** Spacecraft ID, VCID, frame counters, APID, packet sequence, packet length<br>**Gap handling:** Record missing frame and packet ranges; continue later valid frames<br>**Output:** CFDP PDUs and communications telemetry |
| **CFDP and Object Reconstruction** | **Mode:** CFDP Class 1 receiver<br>**Operations:** Process Metadata/FileData/EOF PDUs, place segments by offset, detect missing ranges<br>**Security:** Verify AES-256-GCM tag and decrypt mission data object<br>**Output:** SARI-2 buoy record files and SHA-256 manifests<br>**Failure:** Quarantine object on tag failure, impossible length, or overlapping inconsistent segments |
| **Original Buoy Data Reconstruction** | **Sensor mode:** Parse SARI2-BUOY-RECORD and restore timestamped engineering values<br>**Test file mode:** Sort chunks by file_id and byte_offset and write the original byte stream<br>**Duplicate removal:** buoy_id plus record_sequence plus CRC-32C<br>**Completeness:** Check all record sequences or all file byte ranges<br>**Output:** Reconstructed sensor dataset or .txt file |
| **Verification and Evidence** | **Record check:** Recompute and compare source CRC-32C<br>**File check:** Recompute SHA-256 and compare with transmitted manifest<br>**Protocol checks:** LoRaWAN MIC result, TM CRC-16, LDPC convergence, AES-GCM tag, CFDP EOF status<br>**Pass criteria:** Zero missing bytes, matching length, matching SHA-256, and no unresolved record sequence gaps<br>**Evidence:** Raw I/Q, decoder logs, CADUs, TM frames, CFDP transaction log, reconstructed file, checksums, and pass report |
| **Ground Receipt Report** | **Contents:** Object IDs, buoy record ranges, SHA-256 results, received/missing ranges, UTC<br>**Mission control:** Archive report and generate signed queue-release command<br>**Return path:** Use the spacecraft's separately qualified command link; this payload data diagram does not assign a new command frequency<br>**Spacecraft action:** Mark objects delivered; retain until the 30-day protection timer expires<br>**No report:** Spacecraft repeats the object on later downlink passes |
| **Ground TT&C Transmitter** | **Security:** Authenticated telecommand required |
