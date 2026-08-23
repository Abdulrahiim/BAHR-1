# BAHR-1 Communications Architecture — Block by Block

The complete BAHR-1 communications chain, from the NexSens logger output on the buoy to the reconstructed record at the national ground station. Every block is numbered for review and carries its hardware selection, interfaces, and operating parameters. This is the chain the GNU Radio simulations in this repository exercise.

## Diagram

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
    sat_rx_metadata -- "BAHR1-RX-PACKET + RF metadata" --> trevo_obc_data_link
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

## Block-by-block details

### B1 - Red Sea Buoy Communications Segment

- **Hardware boundary:** Inside weatherproof buoy electronics enclosure plus external antenna
- **Source from supplied buoy diagram:** NexSens logger produces a 60-80 byte packed sensor/diagnostic frame on an hourly cycle
- **Architecture change:** The supplied Plan-S Connecta modem block is replaced by a controllable BAHR-1 LR1121 transmitter so the selected 868.300 MHz DR8 waveform is guaranteed

| Block | Details |
|---|---|
| **B1.1 NexSens Logger Data Output** | **Hardware:** NexSens X2-CB / X3-SUB class logger<br>**Input:** Sampled water-quality, nitrate, wave, GNSS, battery, and logger-health values<br>**Operation:** Aggregate and pack the measurement set<br>**Output:** 60-80 byte binary sensor/diagnostic frame<br>**Schedule:** Nominally hourly; measurement complete before communications window<br>**Port:** Port 5 half-duplex RS-485<br>**Supplied wiring:** Pin 3 A+, Pin 4 B-, Pin 5 signal reference; verify against the purchased logger cable drawing |
| **B1.2 Optional .txt Test-File Source** | **Input:** Binary-safe .txt file<br>**Operation:** Assign file_id, total_length, byte_offset, and SHA-256 manifest; split into record payloads<br>**Output:** Same record interface used by live sensors<br>**Purpose:** Bit-for-bit end-to-end proof of concept |
| **B1.3 Isolated Logger Interface** | **Hardware:** TI ISO1410 plus isolated logic supply and surge/ESD network<br>**Electrical:** 2-wire RS-485, A+/B-, 120 ohm termination<br>**Line rate:** 115200 bit/s, 8N1<br>**Logical protocol:** BAHR1-HOST/1 request/response<br>**Framing:** COBS with 0x00 delimiter<br>**Integrity:** Header sequence plus CRC-32C<br>**Flow control:** Controller ACK/NAK; logger retries three times then retains the source record |
| **B1.4 Communications Controller** | **Hardware:** STM32U575ZI<br>**Firmware:** Secure boot, logger driver, record builder, fragment scheduler, LoRa Basics Modem host, watchdog<br>**Clock:** GNSS UTC when valid; temperature-compensated RTC holdover otherwise<br>**Nonvolatile state:** Buoy ID, keys, FCntUp, record sequence, retry ledger, seven-day local record cache<br>**Radio interface:** SPI at 8 MHz plus BUSY, RESET, DIO interrupt, and RF-switch GPIO<br>**Failure action:** Reset radio after timeout; preserve counters and unsent records across reset |
| **B1.5 Authenticated Source Record** | **Format:** BAHR1-BUOY-RECORD v1, network byte order<br>**Fields bytes:** version 1 \| message_type 1 \| buoy_id 4 \| UTC seconds 6 \| record_sequence 4 \| payload_length 1 \| payload 60-80 \| CRC-32C 4<br>**Typical total:** 81-101 bytes<br>**Timestamp quality:** GNSS_LOCKED, RTC_HOLDOVER, or UNSYNCHRONIZED flag<br>**Test file extension:** file_id 4 \| byte_offset 4 \| total_length 4; SHA-256 sent in manifest record<br>**Integrity scope:** CRC-32C covers the complete record except its CRC field |
| **B1.6 DR8 Fragmentation and Retry Ledger** | **Reason:** EU868 DR8 application payload is limited to 50 bytes<br>**Fragment header:** record_sequence_low16 2 \| fragment_index 1 \| fragment_count 1 \| data_length 1 \| header_CRC8 1<br>**Fragment data:** 0-44 bytes<br>**Typical fragment count:** 2 fragments for records up to 88 bytes; 3 fragments for 89-101 bytes<br>**Ordering:** Zero-based fragment index<br>**Retry:** Two transmissions per fragment, randomized 5-15 s apart<br>**Expiry:** Retain source record for seven days; do not reuse record sequence within retention horizon |
| **B1.7 LoRaWAN MAC and Security** | **Version:** LoRaWAN 1.0.4<br>**Activation:** ABP because this baseline has no satellite-to-buoy return link<br>**Message:** UnconfirmedDataUp<br>**Fport:** 10<br>**Identity:** DevAddr maps uniquely to buoy_id<br>**Counter:** 32-bit FCntUp, monotonic and checkpointed before transmission<br>**Security:** AES-128 network/application session keys and 32-bit MIC<br>**Mac payload max:** 58 bytes<br>**Application payload max:** 50 bytes with no FOpts |
| **B1.8 LR1121 LR-FHSS Modem** | **Hardware:** Semtech LR1121<br>**Carrier:** 868.300 MHz<br>**Regional rate:** EU868 LR-FHSS DR8<br>**Modulation:** LR-FHSS GMSK micro-bursts<br>**Operating channel width:** 137 kHz<br>**Hop bandwidth:** 488 Hz<br>**Hop grid:** 3.9 kHz<br>**Coding rate:** 1/3<br>**Information bitrate:** 162 bit/s<br>**Header repetitions:** 3<br>**Payload hop time:** 102.4 ms<br>**Header hop time:** 233.472 ms<br>**Conducted power:** +14 dBm<br>**Reference:** 32 MHz TCXO, design target at most 0.5 ppm over operating temperature<br>**Simulation sample rate:** 1 MS/s in GNU Radio; the LR1121 performs the flight PHY internally |
| **B1.9 RF Matching and Harmonic Filter** | **Input:** +14 dBm nominal from LR1121<br>**Network:** 868 MHz reference matching, RF switch, low-pass/harmonic filter, ESD protection<br>**Passband:** 863-870 MHz<br>**Total loss:** At most 1.0 dB including connector and short feed<br>**Impedance:** 50 ohm<br>**Acceptance:** Return loss at least 10 dB at 868.300 MHz; harmonics satisfy the authorized emission mask |
| **B1.10 Marine 868 MHz Antenna** | **Selected model:** Taoglas TD.95.6H31<br>**Type:** Ground-plane-independent omnidirectional dipole<br>**Frequency range:** 860-928 MHz<br>**Gain used in budget:** +1.0 dBi<br>**Polarization:** Linear<br>**Impedance:** 50 ohm<br>**Environment:** IP67 outdoor enclosure<br>**Nominal eirp:** +14.0 dBm<br>**Installation:** Vertical, above conductive buoy hardware and clear of solar-panel shadowing |
| **B1.11 Timing and Transmission Scheduler** | **Time source:** GNSS UTC and RTC holdover<br>**Pass data:** Uploaded pass table or conservative periodic opportunity schedule<br>**Nominal cycle:** Hourly record generation; transmit near predicted satellite visibility<br>**Collision reduction:** Buoy-ID-seeded random delay<br>**Duty cycle guard:** Token-bucket airtime accounting blocks transmissions that exceed the authorized sub-band limit<br>**No ack behavior:** Transmit each fragment twice and continue; do not wait for RX1/RX2 |

### U1 - Buoy to 6U CubeSat RF Channel

- **Link:** 868.300 MHz EU868 LR-FHSS DR8
- **Direction:** Buoy to spacecraft only
- **Channel model:** LEO free-space plus atmosphere, polarization mismatch, attitude loss, Doppler, oscillator offset, interference, and noise

| Block | Details |
|---|---|
| **U1.1 LEO Geometry and Visibility** | **Orbit baseline:** 550 km circular<br>**Range cases:** 550 / 1200 / 2000 km<br>**Operational mask:** Use mission-approved elevation mask; 2000 km is the worst design range<br>**Relative velocity:** Approximately 7.5 km/s maximum line-of-sight component<br>**Visibility:** Pass duration and AOS/LOS generated by OBC and ground orbit propagators |
| **U1.2 Doppler and Frequency Uncertainty** | **Leo doppler:** Approximately +/-22 kHz at 868.300 MHz<br>**Doppler rate:** Predicted from orbit and buoy coordinates; residual tracked by SDR<br>**Buoy tcxo error:** Target at most +/-0.5 ppm, approximately +/-434 Hz<br>**Satellite lo error:** Disciplined by spacecraft 10 MHz reference<br>**Receiver strategy:** Apply coarse predicted Doppler before resolving each 488 Hz hop |
| **U1.3 Losses, Noise, and Interference** | **Atmosphere:** 0.3 dB design loss<br>**Polarization:** 3.0 dB fixed linear-to-circular mismatch<br>**Attitude pointing:** 2.0 dB design allowance<br>**Pre lna loss:** 1.5 dB maximum<br>**Receiver noise figure:** 1.5 dB maximum<br>**Thermal noise 488 hz:** -145.62 dBm at 290 K including receiver NF<br>**Interference response:** 137 kHz capture, hop-wise occupancy rejection, CRC/MIC rejection, and duplicate combining |
| **U1.4 Preliminary Uplink Link Budget** | **Equation:** Pr = EIRP - FSPL - atmosphere - polarization - pointing + Grx - pre-LNA loss<br>**Eirp:** +14.0 dBm<br>**Fspl best nominal worst:** 146.03 / 152.80 / 157.24 dB<br>**Satellite gain:** +8.0 dBi minimum at boresight<br>**Received power:** -130.83 / -137.60 / -142.04 dBm<br>**C n0:** 41.67 / 34.90 / 30.46 dB-Hz<br>**Eb n0 at 162 bps:** 19.57 / 12.80 / 8.36 dB before implementation loss<br>**Receiver acceptance target:** Demonstrate PER at most 1 percent at C/N0 = 27.5 dB-Hz with flight-equivalent Doppler<br>**Worst case reserve:** 2.96 dB above the receiver acceptance target |

### S1 - 6U CubeSat 868 MHz Receive Chain

- **Hardware boundary:** External deployable antenna through TREVO RF/FPGA/SoC payload
- **Operating mode:** BUOY_RX_PREP, ACQUIRE, TRACK, DECODE, or STANDBY

| Block | Details |
|---|---|
| **S1.1 Deployable 868 MHz Helical Antenna** | **Selected family:** Oxford Space Systems deployable helical<br>**Custom tuning:** 868.300 MHz<br>**Polarization:** RHCP<br>**Gain acceptance:** At least +8.0 dBi realized gain at boresight<br>**Impedance:** 50 ohm<br>**Heritage basis:** Oxford IoT/M2M helical antennas have CubeSat flight heritage<br>**Faults:** Deployment failure, detuning, open/short feed, attitude mispointing<br>**Telemetry:** Deployment status and receiver noise-floor trend |
| **S1.2 Redundant-Antenna RF Switch** | **Type:** Latching SPDT, 50 ohm<br>**Purpose:** Select primary or redundant UHF antenna/feed<br>**Insertion loss:** At most 0.5 dB<br>**Isolation:** At least 30 dB<br>**Control:** Latched GPIO command from OBC through TREVO<br>**Fault response:** Switch to redundant path after open-feed or degraded-noise-floor diagnosis |
| **S1.3 ESD and RF Limiter** | **Purpose:** Protect the first LNA from ESD, nearby transmitters, and accidental high-level input<br>**Small signal loss:** At most 0.3 dB<br>**Clamp target:** Protect LNA input for incident levels up to the frontend qualification limit<br>**Failure modes:** Short causes loss of receive; open removes protection; leakage raises noise figure |
| **S1.4 UHF Preselector** | **Type:** Flight-custom band-pass filter<br>**Passband:** 863-870 MHz<br>**Insertion loss:** At most 0.7 dB<br>**Purpose:** Reject out-of-band spacecraft emissions before the LNA while passing full Doppler uncertainty<br>**Impedance:** 50 ohm<br>**Acceptance:** No compression or desensitization under worst-case onboard coexistence test |
| **S1.5 Low-Noise Amplifier** | **Implementation:** Alen Space custom UHF frontend<br>**Frequency:** 868.300 MHz<br>**Gain:** 22 dB nominal<br>**Noise figure:** At most 1.5 dB including pre-LNA losses in the system allocation<br>**Output p1db:** At least +15 dBm<br>**Purpose:** Set receiver noise performance before lossy downstream filtering<br>**Health:** Supply current, board temperature, gain/noise-floor trend<br>**Fault response:** Bypass or redundant receive path if the integrated frontend supports it |
| **S1.6 Post-LNA Channel Filter** | **Center:** 868.300 MHz after coarse predicted tuning<br>**Usable bandwidth:** 250 kHz<br>**Insertion loss:** At most 1.0 dB after LNA<br>**Purpose:** Limit integrated noise and blockers presented to the direct-conversion receiver<br>**Note:** The 250 kHz channel passes the 137 kHz OCW plus residual Doppler and frequency-error guard |
| **S1.7 Direct-Conversion SDR Receiver** | **Platform:** Alen Space TREVO wideband transceiver, AD9361-class signal path<br>**Lo:** 868.300 MHz plus predicted Doppler command<br>**Analog bandwidth:** 250 kHz<br>**Agc:** Slow attack during acquisition, frozen or bounded during hop tracking<br>**Corrections:** DC offset, quadrature imbalance, LO leakage, gain calibration<br>**Reference clock:** Spacecraft-disciplined 10 MHz<br>**Output:** 12-bit I and 12-bit Q complex samples |
| **S1.8 ADC and Digital Sample Interface** | **Complex sample rate:** 1 MS/s<br>**Sample format:** Signed 12-bit I plus signed 12-bit Q, expanded to 16-bit lanes<br>**Raw throughput:** 32 Mbit/s after 16-bit lane packing<br>**Interface:** Transceiver digital bus into TREVO FPGA<br>**Timestamp:** 64-bit sample counter latched to spacecraft 1 PPS<br>**Overflow:** Hardware counter and interrupt; raw snapshots may be discarded but valid packet path is protected |
| **S1.9 FPGA Sample Conditioning and DDC** | **Runs on:** TREVO Zynq UltraScale+ programmable logic<br>**Operations:** DC blocker, I/Q correction, digital AGC support, NCO Doppler wipeoff, complex FIR<br>**Coarse doppler range:** +/-30 kHz<br>**Decimation:** 4:1<br>**Output rate:** 250 kS/s complex<br>**Numeric format:** 16-bit I/Q fixed point plus RSSI and timestamp metadata<br>**Control:** OBC supplies time-tagged frequency polynomial; FPGA NCO slews without phase discontinuity |
| **S1.10 LR-FHSS Channelizer and Acquisition** | **Runs on:** TREVO FPGA<br>**Input:** 250 kS/s complex samples covering the 137 kHz OCW<br>**Implementation:** 1024-point overlap FFT / polyphase channelizer<br>**Bin spacing:** Approximately 244.14 Hz<br>**Functions:** Energy detection, header candidate search, residual CFO estimate, hop-time alignment, soft GMSK metrics<br>**Hop support:** 488 Hz hop bandwidth on a 3.9 kHz grid<br>**Metadata:** RSSI, SNR estimate, coarse/fine CFO, time of arrival, antenna path, AGC state |
| **S1.11 FPGA LR-FHSS Tracking** | **Runs on:** TREVO FPGA<br>**Functions:** Header repetition combining, hop scheduling, matched filtering, symbol timing, carrier tracking, soft-bit extraction<br>**Header:** Three repetitions, 233.472 ms header-hop timing<br>**Payload:** 102.4 ms payload-hop timing<br>**Output:** Time-tagged soft bits and erasure flags through AXI4-Stream<br>**Failure output:** Candidate metadata retained even when the payload cannot be decoded |
| **S1.12 Zynq SoC LR-FHSS and LoRaWAN Decode** | **Runs on:** TREVO Zynq UltraScale+ ARM cores under embedded Linux / GNU Radio-compatible service<br>**Functions:** Deinterleave, rate-1/3 FEC decode, descramble, frame extraction, PHY CRC, LoRaWAN parse, MIC verification, AES-128 decrypt<br>**Duplicate key:** DevAddr plus FCntUp plus fragment header<br>**Valid output:** BAHR1-RX-PACKET with fragment bytes and RF metadata<br>**Invalid output:** Reason code, soft metrics, time, CFO, RSSI, and optional bounded I/Q snapshot<br>**Watchdog:** Service heartbeat to OBC; automatic process restart then payload reset if heartbeat fails |
| **S1.13 Valid/Invalid Packet Metadata** | **Fields:** spacecraft_time \| antenna \| RSSI \| SNR \| Doppler \| CFO \| AGC \| decoder_metric \| PHY_CRC \| MIC \| DevAddr \| FCntUp<br>**Valid path:** Forward decrypted fragment to reassembly<br>**Invalid path:** Increment counters; retain compact diagnostic record; never insert into science queue<br>**Anti replay:** Reject stale or repeated FCntUp except explicitly allowed diversity copy |
| **S1.14 Spacecraft Clock and Doppler Reference** | **Inputs:** Spacecraft GNSS 1 PPS, 10 MHz reference, orbit state, buoy coordinates<br>**Outputs:** UTC correlation, sample-counter epoch, predicted uplink/downlink Doppler polynomials<br>**Holdover:** Disciplined TCXO/OCXO when GNSS is unavailable<br>**Quality flag:** LOCKED, HOLDOVER, or FREE_RUNNING included with every packet<br>**Fault response:** Widen acquisition only within safe blocker limits; flag degraded timestamps |

### S2 - Satellite Communications Brain, Interface, and Queue

- **Scope:** Decoded buoy fragments from TREVO through validated, persistent, prioritized downlink data
- **Processing split:** TREVO FPGA handles deterministic sample DSP; TREVO Linux handles PHY/MAC; OBC flight software owns mission validation, storage, scheduling, and fault policy

| Block | Details |
|---|---|
| **S2.1 FPGA-to-SoC AXI DMA** | **Physical:** AXI4-Stream from FPGA to AXI DMA to Zynq DDR<br>**Word width:** 32 bits plus sideband timestamp/status<br>**Buffer:** 64 MiB circular DMA ring<br>**Interrupts:** Descriptor complete, high-water, overflow, and error<br>**Cache policy:** Coherent or explicitly flushed DMA buffers<br>**Backpressure:** AXI tready; preserve valid-packet descriptors before raw diagnostic samples |
| **S2.2 TREVO-to-OBC Data Plane** | **Electrical:** Full-duplex differential RS-422, separate TX and RX pairs, 120 ohm termination<br>**Line rate:** 3 Mbit/s, 8N1<br>**Frame:** 0x00-delimited COBS envelope<br>**Logical fields:** magic 2 \| version 1 \| type 1 \| sequence 4 \| length 2 \| header_CRC16 2 \| payload \| CRC-32C 4<br>**Buffers:** 64 KiB transmit and receive rings at each endpoint<br>**Flow control:** Credit messages and ACK/NAK by frame sequence<br>**Retry:** Three retries at 100 ms spacing, then raise COMMS_DATA_LINK fault<br>**Capacity:** More than 8 times the 250 kbit/s information downlink requirement after framing overhead |
| **S2.3 Command and Health Plane** | **Electrical:** CAN_H/CAN_L differential bus, 120 ohm termination at bus ends<br>**Protocol:** CAN 2.0B at 1 Mbit/s with CubeSat Space Protocol<br>**Commands:** LOAD_CONFIG, SET_FREQ, LOAD_DOPPLER, RX_START, RX_STOP, TX_START, TX_STOP, SET_GAIN, SELF_TEST, RESET<br>**Telemetry:** State, heartbeat, temperatures, voltages reported by payload electronics, PLL lock, RSSI, buffer fill, packet counts, PA forward/reflected power<br>**Timeout:** Missing three heartbeats causes OBC-controlled TREVO reset and safe RF shutdown |
| **S2.4 OBC Communications Service** | **Hardware:** Alen Space 6U-platform OBC / DARA-class Cortex-M7<br>**Software:** FreeRTOS flight software task set with hardware watchdog<br>**Input:** BAHR1-RX-PACKET frames from TREVO<br>**Operations:** Schema check, length check, source authorization, time-quality check, and routing<br>**Priority:** Distress/alarm > calibration > routine sensor > diagnostics > raw I/Q<br>**Output:** Validated fragment object or rejection telemetry |
| **S2.5 Fragment Reassembly** | **Key:** buoy_id plus record_sequence<br>**Checks:** fragment_count consistency, unique fragment_index, per-fragment CRC8, complete byte count<br>**Timeout:** Retain incomplete assemblies for seven days<br>**Duplicate policy:** Keep the fragment copy with the best valid decoder metric; count all diversity copies<br>**Complete output:** Original BAHR1-BUOY-RECORD byte stream<br>**Incomplete output:** Missing-fragment bitmap for operations telemetry |
| **S2.6 Record Validation and Enrichment** | **Integrity:** Verify full-record CRC-32C<br>**Identity:** Cross-check record buoy_id against provisioned DevAddr mapping<br>**Anti duplicate:** buoy_id plus record_sequence plus record CRC-32C<br>**Timestamp:** Preserve buoy UTC and add spacecraft receive UTC<br>**Position:** Add spacecraft ECEF position/velocity and geodetic subpoint at reception<br>**Corruption policy:** Store rejected record only in bounded diagnostics; never downlink as valid science data |
| **S2.7 Persistent Communications Store** | **Media:** Two independent industrial SLC microSD devices, minimum 8 GB each, mirrored record files<br>**Index:** A/B journaled queue index in nonvolatile memory<br>**Record file:** BUOY_&lt;buoy_id>_&lt;UTC>_&lt;record_sequence>.s2b<br>**Write method:** Write temporary object, fsync, verify CRC-32C, atomically commit index<br>**Protection:** Per-record CRC-32C, file SHA-256, monotonically increasing journal generation<br>**Reset behavior:** Replay journal and verify committed objects before returning them to the queue<br>**Retention:** At least 30 days after first downlink; delete only after verified ground receipt or storage emergency policy |
| **S2.8 Downlink Security and File Service** | **File delivery:** CCSDS CFDP Class 1 unacknowledged file transfer<br>**Confidentiality:** AES-256-GCM at the mission data-object layer<br>**Nonce:** spacecraft_id plus downlink_sequence plus epoch<br>**Authentication:** 16-byte GCM tag<br>**Manifest:** buoy_id, record range, byte count, record CRC list, and SHA-256<br>**Key handling:** Keys loaded through the spacecraft secure command service and never emitted in telemetry |
| **S2.9 Priority Downlink Queue** | **Queue key:** priority, age, buoy_id, record_sequence<br>**Selection:** Oldest highest-priority undelivered object first<br>**Pass budget:** Limit selected bytes to predicted contact duration times conservative net rate<br>**Repeat:** Repeat unacknowledged objects on later passes<br>**Ground receipt:** Ground receipt report marks object DELIVERED; object remains protected until retention timer expires<br>**Storage pressure:** Delete acknowledged oldest objects first; never delete unacknowledged alarm records automatically |
| **S2.10 Communications Pass Scheduler** | **Inputs:** Orbit state/TLE, buoy coordinates, ground-site coordinates, attitude availability, queue depth<br>**Buoy rx timing:** Configure and warm receiver 120 s before predicted buoy-region AOS<br>**Downlink timing:** Prepare files 120 s before ground AOS; enable S-band chain 60 s before AOS<br>**Mutual exclusion:** Prevent S-band TX from desensitizing 868 MHz RX unless coexistence test proves simultaneous operation<br>**Abort:** Stop RF on loss of time validity, PA fault, OBC command, or spacecraft safe-mode request |
| **S2.11 Communications Fault Detection and Recovery** | **Monitors:** TREVO heartbeat, decoder stalls, DMA overflow, RS-422 CRC errors, CAN errors, queue corruption, PLL unlock, PA reflected power<br>**Recovery order:** Restart software task; reset radio channel; reset TREVO; switch antenna path; disable payload RF and report fault<br>**Watchdogs:** Independent OBC hardware watchdog and TREVO service watchdog<br>**Safe state:** Both payload transmit chains disabled; stored buoy records retained<br>**Evidence:** Every recovery increments a persistent fault counter and captures time-tagged health telemetry |

### S3 - CubeSat 2.250 GHz Downlink Generation and RF Chain

- **Carrier:** 2.250 GHz
- **Waveform:** OQPSK with CCSDS AR4JA LDPC rate 1/2
- **Information rate:** 250 kbit/s nominal before physical framing overhead

| Block | Details |
|---|---|
| **S3.1 CFDP PDU Generation** | **Input:** Selected encrypted data objects and manifests<br>**Mode:** CCSDS CFDP Class 1<br>**Functions:** Metadata PDU, file-data PDUs, EOF PDU, transaction sequence<br>**Recovery:** Ground identifies missing transactions; spacecraft repeats until receipt report or retention limit<br>**Output:** CFDP byte stream |
| **S3.2 CCSDS Space Packets** | **Primary header:** Version 0 \| type 0 \| secondary-header flag 1 \| APID mission-configured \| sequence flags \| 14-bit sequence \| packet length<br>**Secondary header:** Spacecraft UTC, service type/subtype, downlink object ID<br>**Payload:** CFDP PDU segment<br>**Integrity:** Object AES-GCM tag plus source-record CRC-32C; packet length checked at receiver<br>**Output:** Variable-length CCSDS packets |
| **S3.3 CCSDS TM Transfer Frame** | **Frame length:** 512 bytes fixed, including frame error-control field<br>**Fields:** version \| mission-assigned spacecraft ID \| virtual channel ID \| master/virtual counters \| data field \| FECF<br>**Virtual channels:** VC0 buoy data; VC1 communications health; VC7 idle/fill<br>**Fecf:** CRC-16<br>**Idle fill:** PN fill when queued data is insufficient<br>**Output:** 4096-bit LDPC information block |
| **S3.4 CCSDS Randomizer** | **Input:** 4096-bit TM frame<br>**Operation:** CCSDS TM pseudo-randomizer sequence reset at each codeblock<br>**Purpose:** Ensure transition density and avoid spectral lines<br>**Output:** Randomized 4096-bit block |
| **S3.5 CCSDS LDPC Encoder** | **Standard:** CCSDS 131.0-B-5<br>**Family:** AR4JA<br>**Code:** (8192,4096)<br>**Rate:** 1/2<br>**Input block:** 4096 bits<br>**Output codeword:** 8192 bits<br>**Information rate:** 250 kbit/s nominal<br>**Coded bit rate:** 500 kbit/s excluding ASM overhead<br>**Implementation:** TREVO FPGA streaming encoder |
| **S3.6 Attached Sync Marker and CADU** | **Asm:** 0x1ACFFC1D, 32 bits<br>**Placement:** Prepend to every 8192-bit LDPC codeword<br>**Cadu size:** 1028 bytes<br>**Cadu time:** Approximately 16.448 ms at 500 kbit/s<br>**Net note:** ASM and higher-layer headers reduce usable payload below the nominal 250 kbit/s information rate |
| **S3.7 OQPSK Bit Mapping** | **Input:** 500 kbit/s serial coded bits<br>**Mapping:** Alternate coded bits to I and Q branches<br>**Q offset:** Delay Q branch by one-half symbol, 2 microseconds<br>**Symbol rate:** 250 ksym/s<br>**Constellation:** OQPSK<br>**Output:** I/Q symbols at one sample/symbol |
| **S3.8 RRC Pulse Shaping and Interpolation** | **Filter:** Root-raised-cosine<br>**Rolloff:** 0.35<br>**Samples per symbol:** 4<br>**Complex sample rate:** 1 MS/s<br>**Occupied bandwidth:** 337.5 kHz<br>**Implementation:** TREVO FPGA interpolating FIR<br>**Output:** Complex baseband I/Q samples |
| **S3.9 DAC and S-Band Upconversion** | **Platform:** TREVO wideband transceiver, AD9361-class transmit path<br>**Input:** 1 MS/s complex baseband<br>**Dac:** 12-bit I and Q<br>**Lo:** 2.250 GHz<br>**Analog tx bandwidth:** 500 kHz minimum<br>**Corrections:** I/Q gain/phase calibration, LO-leakage null, digital gain control<br>**Output:** Low-level 2.250 GHz OQPSK RF |
| **S3.10 Driver and S-Band Channel Filter** | **Implementation:** Mission-custom TREVO S-band frontend<br>**Center:** 2.250 GHz<br>**Passband:** 1 MHz<br>**Insertion loss:** At most 1.0 dB before final PA gain is calibrated<br>**Rejection:** At least 40 dB at allocated out-of-band mask points<br>**Driver output:** Set for the PA linear operating point<br>**Health:** PLL lock and driver current |
| **S3.11 Linear S-Band Power Amplifier** | **Frequency:** 2.250 GHz<br>**Gain:** Approximately 30 dB, calibrated<br>**Linear output:** +30 dBm nominal<br>**Compression headroom:** At least 3 dB output backoff<br>**Linearity acceptance:** OQPSK EVM at most 10 percent and spectral mask compliance<br>**Protection:** Current limit, overtemperature shutdown, RF inhibit, and reflected-power trip<br>**Fault state:** RF muted and persistent fault telemetry |
| **S3.12 Isolator, Coupler, and RF Monitor** | **Purpose:** Protect PA and measure forward/reflected RF power<br>**Post pa loss:** Included in 1.0 dB total PA-to-antenna allocation<br>**Telemetry:** Forward power, reflected power, inferred VSWR, PA current, PA temperature<br>**Trip:** Mute PA on excessive reflected power or antenna-path fault |
| **S3.13 Flight-Proven S-Band Antenna** | **Selected model:** Anywaves S-Band TT&C antenna<br>**Frequency range:** 2.025-2.29 GHz<br>**Polarization:** RHCP<br>**Gain:** Greater than +6.5 dBi boresight; greater than +4.5 dBi at +/-30 degrees<br>**Beam:** Hemispherical, HPBW greater than 90 degrees<br>**Impedance:** 50 ohm SMA interface<br>**Nominal eirp:** +35.5 dBm boresight<br>**Heritage:** TRL 9 and flight heritage |

### D1 - CubeSat to Ground S-Band RF Channel

- **Link:** 2.250 GHz OQPSK, CCSDS LDPC rate 1/2
- **Channel model:** LEO free-space, atmosphere, polarization, antenna pointing, Doppler, oscillator error, and ground receiver noise

| Block | Details |
|---|---|
| **D1.1 S-Band Doppler** | **Maximum:** Approximately +/-56 kHz<br>**Prediction:** Ground TLE/orbit propagator produces time-tagged Doppler curve<br>**Compensation:** SDR NCO removes predicted shift; carrier loop removes residual<br>**Sample rate:** 1 MS/s leaves adequate acquisition coverage around the 337.5 kHz waveform |
| **D1.2 Downlink Loss Allocation** | **Atmosphere:** 0.5 dB<br>**Polarization:** 0.5 dB<br>**Spacecraft pointing:** 2.0 dB<br>**Ground feed:** 0.5 dB<br>**Ground receiver nf:** 1.0 dB<br>**Thermal noise 337 5 khz:** -117.72 dBm at 290 K including receiver NF |
| **D1.3 Preliminary Downlink Link Budget** | **Equation:** Pr = EIRP - FSPL - atmosphere - polarization - pointing + Gground - feed<br>**Eirp:** +35.5 dBm<br>**Fspl best nominal worst:** 154.30 / 161.08 / 165.51 dB<br>**Ground gain:** +30.8 dBi<br>**Received power:** -91.50 / -98.28 / -102.71 dBm<br>**C n in 337 5 khz:** 26.22 / 19.44 / 15.01 dB<br>**Information eb n0:** 27.52 / 20.74 / 16.31 dB before implementation loss<br>**Qualification floor:** 7.0 dB information Eb/N0 including implementation allowances<br>**Worst case reserve:** 9.31 dB above qualification floor<br>**Limiting element:** Operational coverage is more sensitive to spacecraft antenna off-boresight gain and ground elevation mask than to thermal-noise margin |

### G1 - Ground Station Reception and Reconstruction

- **Selected system:** Alen Space GS-Kit with S-Band SDR-Rack and processing server
- **Output:** Verified original buoy sensor record or bit-identical .txt file

| Block | Details |
|---|---|
| **G1.1 Pass Prediction and Antenna Tracking** | **Inputs:** TLE/orbit solution, ground coordinates, UTC<br>**Operations:** Predict AOS/LOS, azimuth, elevation, range, range rate, and Doppler<br>**Hardware:** Azimuth/elevation rotors and control computer<br>**Timing:** Start tracking and recording 60 s before predicted AOS<br>**Clock:** GPS-disciplined 10 MHz and 1 PPS |
| **G1.2 1.9 m S-Band Dish** | **Type:** Tracked parabolic reflector<br>**Diameter:** 1.9 m<br>**Frequency:** 2.250 GHz<br>**Polarization:** RHCP feed<br>**Gain used in budget:** +30.8 dBi at 60 percent aperture efficiency<br>**Pointing:** Closed-loop rotor tracking; log azimuth/elevation error<br>**Faults:** Rotor limit, wind stow, feed detuning, obstruction, polarization error |
| **G1.3 Ground RF Front End** | **Chain:** Feed -> lightning protection -> 2.20-2.29 GHz BPF -> mast LNA -> coax/diplexer<br>**Lna gain:** At least 30 dB<br>**System noise figure:** At most 1.0 dB<br>**Feed loss:** At most 0.5 dB before LNA<br>**Impedance:** 50 ohm<br>**Telemetry:** LNA current, temperature, noise floor, calibration tone response |
| **G1.4 Alen S-Band SDR-Rack** | **Rf input:** 2.250 GHz OQPSK plus Doppler<br>**Capture rate:** 1 MS/s complex I/Q<br>**Reference:** External GPSDO 10 MHz and 1 PPS<br>**Tuning:** 2.250 GHz plus predicted Doppler NCO<br>**Recording:** Time-tagged raw I/Q file for every pass<br>**Output:** Complex baseband stream to GNU Radio receiver |
| **G1.5 Doppler, Carrier, and Timing Recovery** | **Operations:** Predicted Doppler wipeoff, DC/IQ correction, AGC, RRC matched filter, symbol timing, residual carrier tracking<br>**Rrc:** Alpha 0.35<br>**Symbol rate:** 250 ksym/s<br>**Samples per symbol:** 4 at capture, then decimate after synchronization<br>**Demodulation:** Undo Q half-symbol offset and generate soft I/Q bit metrics<br>**Output:** 500 kbit/s soft coded-bit stream |
| **G1.6 CADU Sync and LDPC Decode** | **Frame sync:** Correlate 0x1ACFFC1D ASM<br>**Code:** CCSDS AR4JA (8192,4096), rate 1/2<br>**Decoder:** Soft-decision layered min-sum or sum-product with early termination<br>**Output:** 4096-bit randomized information block<br>**Telemetry:** ASM correlation, iterations, corrected errors, decoder convergence, frame-erasure count |
| **G1.7 CCSDS Frame and Packet Recovery** | **Operations:** Derandomize, verify TM FECF CRC-16, remove idle fill, reorder virtual-channel frames, extract CCSDS Space Packets<br>**Checks:** Spacecraft ID, VCID, frame counters, APID, packet sequence, packet length<br>**Gap handling:** Record missing frame and packet ranges; continue later valid frames<br>**Output:** CFDP PDUs and communications telemetry |
| **G1.8 CFDP and Object Reconstruction** | **Mode:** CFDP Class 1 receiver<br>**Operations:** Process Metadata/FileData/EOF PDUs, place segments by offset, detect missing ranges<br>**Security:** Verify AES-256-GCM tag and decrypt mission data object<br>**Output:** BAHR-1 buoy record files and SHA-256 manifests<br>**Failure:** Quarantine object on tag failure, impossible length, or overlapping inconsistent segments |
| **G1.9 Original Buoy Data Reconstruction** | **Sensor mode:** Parse BAHR1-BUOY-RECORD and restore timestamped engineering values<br>**Test file mode:** Sort chunks by file_id and byte_offset and write the original byte stream<br>**Duplicate removal:** buoy_id plus record_sequence plus CRC-32C<br>**Completeness:** Check all record sequences or all file byte ranges<br>**Output:** Reconstructed sensor dataset or .txt file |
| **G1.10 Verification and Evidence** | **Record check:** Recompute and compare source CRC-32C<br>**File check:** Recompute SHA-256 and compare with transmitted manifest<br>**Protocol checks:** LoRaWAN MIC result, TM CRC-16, LDPC convergence, AES-GCM tag, CFDP EOF status<br>**Pass criteria:** Zero missing bytes, matching length, matching SHA-256, and no unresolved record sequence gaps<br>**Evidence:** Raw I/Q, decoder logs, CADUs, TM frames, CFDP transaction log, reconstructed file, checksums, and pass report |
| **G1.11 Ground Receipt Report** | **Contents:** Object IDs, buoy record ranges, SHA-256 results, received/missing ranges, UTC<br>**Mission control:** Archive report and generate signed queue-release command<br>**Return path:** Use the spacecraft's separately qualified command link; this payload data diagram does not assign a new command frequency<br>**Spacecraft action:** Mark objects delivered; retain until the 30-day protection timer expires<br>**No report:** Spacecraft repeats the object on later downlink passes |
