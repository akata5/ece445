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
