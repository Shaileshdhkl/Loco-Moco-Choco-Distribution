# Loco Moco Choco Distribution

Shailesh Dhakal and Karun Tiwari developed this lab-scale milkshake batching system for EEL4657L.002 at the University of South Florida.

The operator selects Almond, Hazelnut, Both, or Plain and enters a batch count on a PanelView 5510. A CompactLogix 5380 sequences simulated filling, transfer, recipe-based dosing, mixing, cooling, and discharge. A PowerFlex 525 drives the motor for the second mix. The PLC counts completed batches and repeats until it reaches the requested quantity.

## Project files

| File | Use |
|---|---|
| `Tank_Batch_Transfer_Automated_System.ACD` | Open offline in Studio 5000 Logix Designer to review the PLC ladder logic. |
| `Tank_Batch_Transfer_Automated_System.vpd` | Open in Studio 5000 View Designer to review the PanelView project. This is the available HMI revision. |
| `Loco_Moco_Final_Project_Report.docx` | Project report with the sequence chart, I/O mapping, test record, and interface screenshots. |

Verify the HMI controller references and confirm that its tags match the PLC project before using these files together. Hardware and software revisions should be checked against the lab setup before any deployment.
