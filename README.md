# garment-production-capacity-forecasting
This is a dataset used for garment production capacity forecasting 
1. The corresponding meanings of the columns in the excel are as follows:
   Time - Unified timestamp representing the date and hour of observation
   Workstation - The serial number of workstation in the garment production line, correspoding to a specific sewing machine and operation
   Produciton order quantity - Planned total garment quantity per production order
   Operation name - Name of the sewing operation
   SOT (Standard Operation Time) - The standard processing time required to finish the target sewing operation
   AOT (Actual Operation Time) - The actual operation time spent by workers to complete the target sewing operation
   Thread trimming count - The required number of thread trimmings per sewing operation
   Daily line target - Target quantity of finished garments by the whole production line
   Daily line output - Actual quantity of finished garments by the whole production line
   Production capacity - Number of garment units that have finished the corresponding sewing operation at each workstation, used as the forecasting target
   Working duration - Total workstation operation duration 
   Downtime frequency - Total occurrence count of interruptions
   Total downtime - Total workstation downtime duration
2. The data collection time spans from 2025.5.1 to 2025.9.11 from a garment manufacturer in Taizhou, Zhejiang, China.
3. A garment production consits of multiple workstations, each workstation corresponding to a specific sewing mahcine and worker. The sewing operation differs on various workstations, inducing the difficulity in garment production forecasitng.
