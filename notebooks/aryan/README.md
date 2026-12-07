# Aryan’s Worklog

[[_TOC_]]

Clogged Gutter Detector · ECE 445, Fall 2026 · Team 15 · Aryan Kataria (akata5), Nyle Raina and Eric Zhou

# 2026-08-24 to 2026-09-07 - Choosing what to detect

Our starting question was whether we could spot a clog before someone saw water spilling over the gutter.

We considered using ultrasound to measure debris height. Leaf shape, position and material would all affect the reading. We decided to watch what the water did instead. A wet rain sensor tells us when to expect runoff, and a second sensor tells us whether water reaches the downspout. Light rain or a delay before runoff starts could give us the same readings as a blockage. That’s why we called the warning a *possible obstruction*. [Final report, Table 4][report] · [Design document, §1.1][design]

[proposal]: ../../ECE%20445%20Proposal.docx
[contract]: ../../ECE445_Team_Contract_Template_Sp23.docx
[design]: ../../Design%20Document%20ECE%20445.docx
[report]: ../../ECE_445_Final_Report_Team_15.docx
[slides]: ../../ECE%20445%20Presentation.pptx
[demo]: ../../ECE%20445%20demo%20printout.docx

# 2026-09-14 (week of) - Proposal and sensing method

For the proposal, we had to pick sensors for rain at the gutter and runoff in the downspout.

In our proposal we paired a DFRobot SEN0121 precipitation sensor with a SEN0217 inline Hall-effect flow sensor. We would count pulses from the rotor as water passed through it. That choice meant adding a dedicated 5 V boost supply and interfacing the pulse output to the ESP32’s 3.3 V inputs. We planned to power the outdoor node with a protected 18650 cell, supplement it with solar charging and send readings over Wi-Fi. Our question for review was whether a flow-rate measurement justified putting a moving part in the runoff path. [Proposal, §§1–2 and references][proposal] · [Final report, Table 4][report]

# 2026-09-25 - Team responsibilities

We used the contract to divide up the work and agree on how to review changes.

Nyle, Eric and I signed our contract on September 25. My responsibilities were ESP32 firmware, rain/flow logic, Wi-Fi alerts, sleep/wake behavior and integration debugging. Nyle focused on charging and regulation, and Eric on sensors and the test fixture. We agreed to share schematics and code and get a second review for major changes. By October, our design schedule also listed me for power bring-up, PCB review and power verification. [Team contract, roles and signatures][contract] · [Design document, §3.2][design]

# 2026-10-02 - Replacing the flow meter and setting power targets

We wanted a simpler way to distinguish a wet downspout from a dry one.

After our instructor’s feedback, we specified two electrodes on an insulating carrier, about 5 mm apart, positioned to intercept runoff along the wall. Insulation matters because a metal downspout could otherwise bridge the gap when dry. This change eliminated the rotor, the TPS61240 flow-sensor supply and its pulse-level divider. Figure 1 shows the revised probe. [Design document, §§1–2][design] · [Final report, §§2.1–2.2][report]

![Two electrodes and the ADC input circuit](probe.png)

*Figure 1. Conductivity probe circuit, reproduced from final report Figure 3.*

**Equation 1.** With the excitation GPIO high, the same steady-state current flows through the series resistor, water path and pull-down. Thus I = 3.3 V / (Rₛ + Rw + Rₚ), and the ADC node measures I × Rₚ. With Rₛ = Rₚ = 100 kΩ, we expect 1.65 V for a short, 1.10 V for 100 kΩ of water resistance, and 0.275 V for 1 MΩ. An open gap approaches 0 V. That range is why we needed to calibrate the wet threshold in our fixture. [Final report, Eq. 2][report]

**Power decision.** The MCP73871 shares available input between the load and cell. The TPS63031 regulates its output to 3.3 V as the input moves above or below that voltage. We targeted a rail within ±5% (3.135–3.465 V) and positive charge current with sufficient input power. We later tested battery-only and current-limited operation. [Design document][design] · [Presentation, fixture verification plan][slides]

# 2026-10-07 - Design review and PCB fabrication package

I wanted to check which parts we had actually specified for fabrication.

Our design review was scheduled for 9:00 a.m. in room 2070. We exported the Gerbers at 3:01 p.m. that afternoon. The 15-file package includes front and back copper, masks, paste, silkscreen, board outline, drill data, BOM, placements and an IPC netlist. We listed the board in PCBWay Round 2. I have the export timestamp but no order timestamp. The BOM lists U1 as MCP73871-2AA, U2 as TPS63031DSK and U3 as ESP32-WROOM-32UE. We named a WROOM-32E in the design documents. I’d need the board marking or an assembly record to identify which module we fitted. [Fabrication package](../../gutter.kicad_pcb%20%281%29.zip) · [KiCad schematic](../../gutter%20%281%29.kicad_sch) · [KiCad board](../../gutter%20%283%29.kicad_pcb) · [Final report, Table 4][report]

![Solar input, charge controller and regulator schematic](power.png)

*Figure 2. Power schematic used in the presentation, reproduced from final report Figure 5.*

**Equation 2.** The VPCC divider in Figure 2 scales the input voltage to the charger’s 1.23 V control threshold. Solving 1.23 V = Vin × R2 / (R1 + R2) gives Vin = 1.23 V × (R1 + R2) / R2. The archived BOM lists 250 kΩ and 100 kΩ for R1 and R2, giving a nominal 4.305 V threshold. As the source sags, reducing charge current leaves more current available to the load. The input capacitor supports short load steps as the ESP32 wakes. [Final report, §2.4 and Eq. 3][report] · [Fabrication BOM](../../gutter.kicad_pcb%20%281%29.zip)

# 2026-10-14 - Breadboard demonstration

We wanted to see each channel respond to water on its own before combining the readings to infer a blockage.

Our breadboard demonstration was scheduled for 9:00 a.m. in room 2070. We checked the downspout probe dry and in contact with water. The exposed sensor responded when wetted. The later demo sheet describes dripping water on the precipitation sensor and dipping the probes, then observing each channel on the website. I don’t have ADC counts, water conductivity or a trial tally for the October check. The dated traces appear in the December 4 entry. [Final report, Table 4][report] · [Demo verification sheet][demo]

# 2026-10-19 to 2026-11-30 - Diagnosing the charging fault

We needed to find out why the board could run while the cell failed to charge.

When we brought up the board, the charge indicator stayed dark and the cell failed to charge. We re-soldered the charger circuitry. The LED came on, and the battery voltage started climbing on the dashboard. That narrowed the fault to the charger area. We suspected a joint around the MCP73871, but we never identified a particular pin in the report. Power bring-up was my assignment. The report gives the repair window without naming who did the soldering. [Final report, §3.2 and Table 4][report] · [Design document, §3.2][design]

# 2026-11-04 - Progress demo and later mock-demo preparation

For the demo, we needed a way to tell where a failure started. Did the sensor respond? Did the website classify it correctly? Did the board stay powered through the upload?

Our progress demo was scheduled for 9:30 a.m. in room 2070. We recorded our later mock-demo preparation in the week of November 16. Our demo procedure called for dripping water on the rain sensor, dipping the downspout probe, checking website updates, and running first on battery and then with a current-limited 5 V source. If the ESP32 kept uploading, we knew it was still running. To check the ±5% voltage target, we would also need to probe the 3.3 V rail during an upload. We didn’t list oscilloscope or rail-measurement settings on the sheet. [Final report, Table 4][report] · [Demo sheet][demo]

# 2026-11-30 (week of) - Integrating the dashboard

We wanted the dashboard to recognize drainage even if the probe only saw runoff intermittently.

We integrated the ESP32, ThingSpeak and GutterGuard. The device sampled about every 5 s and uploaded about every 15 s. The website evaluated distinct cloud readings. Three consecutive rain readings ≥2500 ADC counts opened the runoff check. Three or more readings ≥1000 counts among ten probe samples indicated runoff. Fewer than three with rain persisting indicated a possible obstruction. A rain reading below 2500 cancelled the evaluation. Figure 3 shows the upload path and Figure 4 the displayed state. [Final report, §2.3 and Table 4][report]

![Node and external communications path](architecture.png)

*Figure 3. Sensing, power and telemetry paths, from final report Figure 1.*

![GutterGuard dashboard with sensor and battery telemetry](dashboard.png)

*Figure 4. Dashboard showing the last known state and delayed-data indication, from final report Figure 4.*

**Timing check.** At our nominal upload interval, we would see the third qualifying cloud entry about 30 s after the first. Our original rain-detection target was 10 s. I can use the dashboard to check that an upload arrived, but I’d need timestamps from the ESP32 to check when it woke and went back to sleep. [Design document, §1.3][design] · [Final report, §§2.3 and 3.1][report]

# 2026-12-04 - Final demonstration and bench verification

Our final demonstration was scheduled for 11:00 a.m. in room 2070. The December 4 measurements below include readings collected later that afternoon. We wanted to compare wet ADC levels with the implemented thresholds and observe battery behavior as input power changes.

In Figure 5 both dry channels sit near zero. The wetted probe reaches about 1030–1290 counts. At the low end we had only about 30 counts of margin above our 1000-count cutoff. The precipitation channel reaches about 3200–4095 counts, above its 2500-count threshold and at times near full scale. If we repeat this test, I’d record water conductivity and how much moisture remained between trials. [Final report, §3.1 and Fig. 6][report]

![December 4 probe and precipitation ADC traces](sensor-traces.png)

*Figure 5. Probe (left) and precipitation (right) in raw ADC counts, from final report Figure 6.*

**Power setup and results.** We substituted a current-limited 5 V DC supply at the solar input, with the protected cell connected and the ESP32 running. We recorded the supply settings and battery trends below. Our telemetry plot is dated December 4, but we didn’t list a time for each setting. [Final report, §3.2 and Table 1][report] · [Presentation, power results][slides]

| Supply limit | ESP32 observation | Battery observation |
| --- | --- | --- |
| 0 mA | Stable | Discharging |
| 100 mA | Stable | Charging slowly |
| 500 mA | Stable | Charging |

Figure 6 shows battery voltage climbing from about 2.95 V to nearly 3.50 V, then falling toward 3.10 V. The report describes sufficient solar input from 16:00 to 17:15, followed by disconnection. Its current-limit table describes a bench supply. I can’t match individual points on that trace to our bench-supply settings. [Final report, §3.2 and Fig. 7][report]

![Battery voltage rising with input power, then falling after disconnection](battery.png)

*Figure 6. December 4 battery-voltage telemetry, from final report Figure 7.*

# 2026-12-07 - Final presentation and verification results

For the presentation, we went back to our original targets. The wet/dry trial counts were straightforward. Sleep timing and rail voltage were harder to pin down from the measurements we kept.

Our final presentation was scheduled for 3:40 p.m. in room 2074. The final paper was due December 9. We summarized our verification in Tables 5 and 6. For a repeat build, I’d want to keep the readings from each trial alongside our totals. [Final report, §§3, 5–6][report]

| Check | What we reported |
| --- | --- |
| Rain sensor and probe | 10/10 sprays and 10/10 dips detected, with no dry false positives reported |
| Drainage decision | 10/10 normal and 10/10 possible-clog decisions |
| Alert and sleep | Cloud and website updated consistently |
| Supply rail | ESP32 remained running under the tested conditions |
| Charge and endurance | Meter reading of 200 mA with adequate input. Over 24 h of battery-only uploads |
| Temperature and enclosure | Hours of operation without observed overheating. Interior stayed dry after a splash test |

**Our proposed field test.** We want to install the detector on a real gutter and compare classifications with observed drainage during light rain and after rain stops. I’d record the sensor position, rain exposure, raw readings and observed drainage together. A sheltered rain sensor can miss an event, while residual wetness can keep a runoff evaluation open after the rain ends. We spent $58.29 on parts including spares, excluding shipping. We estimated 120 hours per person from our schedule. [Final report, §§4 and 6][report]

## Technical references

I’ve linked our proposal, design document, presentation, demo sheet and final report alongside the entries they support. We cited these component sources for our sensing and power decisions.

- DFRobot, *Gravity Analog Steam & Water Sensor*, SEN0121. [Product documentation](https://www.dfrobot.com/product-798.html)
- Espressif Systems, *ESP32-WROOM-32E & ESP32-WROOM-32UE Datasheet*. [Final report, ref. 5][report]
- Microchip Technology, *MCP73871 Stand-Alone System Load Sharing and Li-Ion/Li-Polymer Battery Charge Management Controller*, DS20002090F. [Final report, ref. 6][report]
- Texas Instruments, *TPS6303x High Efficiency Single Inductor Buck-Boost Converter With 1-A Switches*. [Datasheet](https://www.ti.com/lit/ds/symlink/tps63031.pdf)
