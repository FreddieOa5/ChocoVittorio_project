# Lines 1 and 2 have process yield losses, Tempering and Conching are the operational factors

Power BI .  83,000 observational production data recorded at 15-minutes intervals

**Executive Summary**
ChocoVittorio, a renowned premium chocolatier under the LogiMax Group, is recognized for its high-quality products, particularly its flagship chocolate, Little Vitto.However, the complexity of its manufacturing process presents operational challenges that affect production efficiency and product quality.This analysis evaluates production performance to identify key sources of yield losses and the operational factors contributing to defects.

# The Findings

To identify where process-yield losses are occurring and what operational factors may be driving them

### 1.Lines 1 and 2 are below the yield target 
![Factory Overview](images/choco1.png)

Lines 1 and Line 2 recorded yields of 92.7% and 90.4%, respectively, against the 99% target, with 101k and 133k defects, while Line 3 exceeded the target by 0.2%, leaving the company's overall process yield at 94.1%.Each recorded defect represents about €3 in lost revenue, making these yield losses a financial concern for the business.

### 2. The tempering and conching stages are the operational factors 
![Line Drill-through](images/choco2.png)
![Machine Drill-through](images/choco3.png)

With line 1, the tempering stage is the worst stage with a defect contribution of 19.6% whilst the temperature of the tempering machines went above the limits for 6 days i.e. from Jan 3 to 7 and 19. 

With line 2, both the tempering and conching stages and tempering recorded 16.9% defect contirbution rate. The humidity for the both machines went above the limits for 4 days and 3 days respectively. The machine yield by day for tempering dropped from 99.91% on Jan 21 to 87.36% on Jan 23 whilsts conching dropped from 99.9% on Jan 21 to 91.39% on Jan 23.

### What needs further investigation
1.Whether the conditions caused the defects. The dashboard shows when they happen together.

### About the data
The dataset contains approximately 83,000 observations, corresponding to one month of production data recorded at 15-minute intervals across all machines and production lines.
Each record includes the following variables:
• timestamp: date and time of the observation,
• line_id: production line identifier,
• machine_id: machine identifier,
• stage: production stage (e.g., Roasting, Conching, Packaging),
• shift: production shift,
Process variables and control ranges:
• temperature, temp_target, temp_min, temp_max,
• pressure, pres_target, pres_min, pres_max,
• humidity, hum_target, hum_min, hum_max,
Process deviation indicators:
• temp_out_of_band,
• pres_out_of_band,
• hum_out_of_band,
• machine_severity: aggregated indicator of machine condition.
Production and quality metrics:
• total_units: total units produced,
• good_units: units meeting quality standards,
• defects: defective units,
• defect_rate: proportion of defective units,
• yield_pct1: row-level machine yield percentage2 for a specific machine observa
tion

Contact: Godfred Owusu | www.linkedin.com/in/godfred-owusu-a04235407
