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
