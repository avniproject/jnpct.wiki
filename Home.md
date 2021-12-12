# Reports for Jashoda Narottam Public Charitable Trust

For JNPCT reports are set up on JasperReports. JasperReports is an open-source Java reporting tool that can write a variety of reports.

Report Link - [https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=searchFlow](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=searchFlow)

Requirement Document - https://docs.google.com/spreadsheets/d/1rilYb_F-zWMTyiYdXjHHmIoAiLCe_ok8/edit#gid=1955342939

##  Report List

1. [Registration of Pregnant Woman](https://github.com/avniproject/jnpct/wiki#1-registration-of-pregnant-woman)

2. [Current ANC - actionable](https://github.com/avniproject/jnpct/wiki#2-current-anc---actionable)

3. [Delivered Women - Achievement](https://github.com/avniproject/jnpct/wiki#3-delivered-women---achievement)

4. [Status of anemia among registered ANC and PNC](https://github.com/avniproject/jnpct/wiki#4-status-of-anemia-among-registered-anc-and-pnc)

5. [Delivery Care](https://github.com/avniproject/jnpct/wiki#5-delivery-care)

6. [Delivery Care of High Risk](https://github.com/avniproject/jnpct/wiki#6-delivery-care-of-high-risk)

7. [Newborn Care](https://github.com/avniproject/jnpct/wiki#7-newborn-care)

8. [KMC Care](https://github.com/avniproject/jnpct/wiki#8-kmc-care)

9. [Child Growth Monitoring](https://github.com/avniproject/jnpct/wiki#9-child-growth-monitoring)

10. [Child Growth Monitoring (7 months to 5 years)](https://github.com/avniproject/jnpct/wiki#10-child-growth-monitoring-7-months-to-5-years)

11. [Child and Maternal Death](https://github.com/avniproject/jnpct/wiki#11-child-and-maternal-death)

12. [High-risk Delivery Care](https://github.com/avniproject/jnpct/wiki#12-high-risk-delivery-care)

13. [Expectant Mothers with Number of Risks](https://github.com/avniproject/jnpct/wiki#13-expectant-mothers-with-number-of-risks)

14. [Growth Monitoring(nutritional status)](https://github.com/avniproject/jnpct/wiki#14-growth-monitoringnutritional-status)

15. [Child - Morbidity Status Within 0-59 Days](https://github.com/avniproject/jnpct/wiki#15-child---morbidity-status-within-0-59-days)

16. [Child - Not visited within 60 days of birth](https://github.com/avniproject/jnpct/wiki#16-child---not-visited-within-60-days-of-birth)

17. [Task generated and task completed](https://github.com/avniproject/jnpct/wiki#17-task-generated-and-task-completed)

## 1. Registration of Pregnant Woman

**Criteria / Logic for data:** 
This report shows the data of all the pregnant women who are enrolled in the pregnancy program.

**Title of Report in Jasper:** [Registration of Pregnant Woman](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FRegistration_of_pregnant_women&standAlone=true)

**Columns (along with logic for columns except for the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|First Trimester|Number of women enrolled in pregnancy program in their first trimester of pregnancy. 1st trimester period 1-3 months of pregnancy|
|Second trimester|Number of women enrolled in pregnancy program in their second trimester of pregnancy. 2nd trimester - 4-6 months of pregnancy|
|Third trimester|Number of women enrolled in pregnancy program in their second trimester of pregnancy.3rd trimester - 7-9 months of pregnancy|
|Total|Total women enrolled in pregnancy program|

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FLinelist_for_ANC&PARAM_DYNAMIC_WHERE=and+pregnancy_week+between+0+and+12&_eventId_drillReport=&_flowExecutionKey=e161s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - On enrolment date.

PHC: List of PHCs

Subcenter: List of subcenters

Village: List of villages

Exit Status: Yes/No

## 2. Current ANC - actionable

**Criteria / Logic for data:**
This report shows the data where pregnant women have completed their 32 weeks of pregnancy but complete checkup is not done.

**Title of Report in Jasper:** [Current ANC - actionable](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FCurrent_ANC___Actionable&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Complete Hospital Checkup Done	|Number of pregnant women in 32 weeks of pregnancy and ANC done for them.|
|Complete Hospital Checkup Pending|Number of pregnant women in 32 weeks of pregnancy and ANC checkup not done|
|TD Vaccine Received|Number of pregnant women in 32 weeks of pregnancy and TD vaccine are given|

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FLinelist_for_ANC&PARAM_DYNAMIC_WHERE=and+TRUNC%28DATE_PART%28%27day%27%2C++now%28%29+-+TO_TIMESTAMP%28%22LMP%22%2C%27dd-mm-yyyy%27%29%29%2F7%29+%3E%3D32+and+%22Complete+hospital+checkup+done%22+%3D+%27Yes%27+and+delivery_reported+is+null&PARAM_PHC_NAME=Mohnakavchali&_eventId_drillReport=&_flowExecutionKey=e173s2&reportLocale=en_GB)

**Filters:**

Start date and End Date: 32 weeks of pregnancy completed.

PHC: List of PHCs

Subcenter: List of Subcenters

Village: List of Villages

Exit Status: Yes/No

## 3. Delivered Women - Achievement

**Criteria / Logic for data:**
This report shows the achievement of the team. how many women have delivered and their complete checkup was done.

**Title of Report in Jasper:** [Delivered Women - Achievement](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FDelivered_Women___Achievement&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Complete Hospital Checkup Done	|Number of women delivered with complete ANC checkup done|
|Complete Hospital Checkup Pending|Number of women delivered but complete checkup is pending|
|TD Vaccine Received|Number of women delivered and received TD vaccine|

[Line List of this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FLinelist_for_Mother_PNC&PARAM_DYNAMIC_WHERE=&PARAM_PHC_NAME=Sildha&PARAM_DYNAMIC_INNER_WHERE=+and+exists%28select+%22Enc.Complete+hospital+checkup+done%22+from+jnpct_anc_combined_visit_view+anc+where+pnc.%22Ind.Id%22+%3D+anc.%22Ind.Id%22+and+%22Enc.Complete+hospital+checkup+done%22+%3D+%27Yes%27%29&_eventId_drillReport=&_flowExecutionKey=e170s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - Delivery date

PHC: List of PHCs

Subcenter: List of subcenters

Village: List of villages

Exit Status: Yes/No

## 4. Status of anemia among registered ANC and PNC

**Criteria / Logic for data:**
This report shows how many women are in pregnancy program and severe anemic, moderate anemicetc.

**Title of Report in Jasper:** [Status of anemia among registered ANC and PNC](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FStatus_of_anemia_among_registered_ANC__and_PNC&standAlone=true)

**Columns (along with logic for columns except for the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Severe anaemia	- ANC|Women with severe anaemia (HB<7 gms) and in ANC period|
|Severe anaemia	- PNC|Women with severe anaemia (HB<7 gms) and in PNC period|
|Moderate anaemia - ANC|Women with moderate anaemia (HB 7-9.99 gms) and in ANC period|
|Moderate anaemia - PNC|Women with moderate anaemia (HB 7-9.99 gms) and in PNC period|
|Mild anaemia - ANC|Women with mild anaemia (HB 10-10.9 gms) and in ANC period|
|Mild anaemia - PNC|Women with mild anaemia (HB 10-10.9 gms) and in PNC period|

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FLinelist_for_Mother_PNC&PARAM_DYNAMIC_WHERE=and+%22H.B%22%3A%3ANumeric+between+7+and+9.9&_eventId_drillReport=&_flowExecutionKey=e176s2&reportLocale=en_GB)

**Filters:**

Start date and End Date: Encounter date

PHC: List of PHCs

Subcenter: List of subcenters

Village: List of villages

Exit Status: Yes/No

## 5. Delivery Care

**Criteria / Logic for data:**
This report shows the data of all the deliveries that happened in the program area.

**Title of Report in Jasper:** [Delivery Care](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FDelivery_care&standAlone=true)

**Columns (along with logic for columns except for the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Delivery outcome - Live birth|Number of live birth|
|Delivery outcome - Still birth|Number of still birth|
|Delivery outcome - Total|Number f total outcome received|
|Place of delivery - Home|Number of deliveries conducted at home|
|Place of delivery - Hospita|Number of deliveries conducted at Hospital|
|Place of delivery - On way|Number of deliveries conducted on the way to hospital|
|Place of delivery - Total|Total of deliveries conducted at home, hospital and on the way|
|Presence of Arogya Shaheli - Home|Number of deliveries conducted at home in the presence of Arogya Saheli|
|Presence of Arogya Shaheli - Hospital|Number of deliveries conducted at a hospital in the presence of Arogya Saheli|
|Presence of Arogya Shaheli - On way|Number of deliveries conducted on the way in the presence of Arogya Saheli|
|Presence of Arogya Shaheli - Total|Number of total deliveries conducted in the presence of Arogya Saheli|

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FDelivery_line_list&PARAM_DYNAMIC_WHERE=and+phc+%3D+%27Mohnakavchali%27+and+delivery_place+%3D+%27On+the+way%27&_eventId_drillReport=&_flowExecutionKey=e179s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - Date of deliveries

PHC - List of PHCs

Subcenter - List of Sub-centers

Village - List of Villages

Exit Status - Yes/No

## 6. Delivery Care of High Risk

**Criteria / Logic for data:**
This report shows the data of delivery where the pregnancy was a high-risk pregnancy.

**Title of Report in Jasper:** [Delivery Care of High Risk](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FDelivery_care_of_High_risk_Pregnancy&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Height <145 cm|Number of women delivered with the height <145 cms|
|Age < 18 Yrs.|Number of women delivered with the Age <18 years (underage pregnancy)|
|BMI <16|Number of women delivered, with the BMI <16 (Underweight pregnancy) during pregnancy|
|MUAC <18.5|Number of women delivered with the MUAC <18.5 during pregnancy|
|Hb <7gm % DURING ANC|Number of women delivered with HB <7gms% (Severe Anemic) during their pregnancy period|
|Gravida > 4|Number of women delivered with the Gravida > 4 (Multipara)|
|APH|Number of women delivered with the Anti Partum haemorrhage episode during their pregnancy|
|Sickle Cell Disease|Number of women delivered with sickle cell disease|
|Twins|Number of women delivered twins|
|Placenta Previa|Number of women delivered with Placenta previs|
|LSCS|Number women delivered with LSCS|
|High BP|Number of women delivered, who had high BP during their pregnancy|

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FDelivery_care_of_High_risk_Pregnancy_Linelist&PARAM_DYNAMIC_WHERE=+%22PHC%22%3D+%27Mohnakavchali%27+and+danger_sign+like+%27%25APH%25%27&_eventId_drillReport=&_flowExecutionKey=e185s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - Delivery date

PHC - List of PHCs

Subcenter - List of Subcenters

Village - List of Villages

Exit Status - Yes/No

## 7. Newborn Care

**Criteria / Logic for data:**


**Title of Report in Jasper:** [Newborn Care](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FNewborn_care&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Total Live Birth||
|Grade according to WHO growth chart of birth weight - Severely underweight||
|Grade according to WHO growth chart of birth weight - Moderatelt underweight||
|Grade according to WHO growth chart of birth weight - Normal||
|Newborn with ≥2500gm birth weight||
|Newborn with 2001gm -2499gm birth weight||
|Newborn with ≤1500gm birth weight||

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FLinelist_for_Newborn_care&PARAM_DYNAMIC_WHERE=and+%22PHC%22+%3D+%27Mohnakavchali%27+and+lt_or_eq_1_point_5_gm+%3E+0&_eventId_drillReport=&_flowExecutionKey=e188s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status

## 8. KMC Care

**Criteria / Logic for data:**

**Title of Report in Jasper:** [KMC Care](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FKMC_Care&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|KMC given - Numbers||
|KMC given - Proportion||
|Left Without KMC - Number||
|Left Without KMC - Proportion||
|Number of children with LBW||

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FLinelist_for_KMC_Care&PARAM_MANDATORY_START_DATE=2021-09-14T00%3A00%3A00&PARAM_MANDATORY_DATE_END=2021-11-12T00%3A00%3A00&PARAM_DYNAMIC_WHERE=and+%22PHC%22+%3D+%27Mohnakavchali%27+and+kmc_given+%3D+%27No%27&_eventId_drillReport=&_flowExecutionKey=e191s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status

## 9. Child Growth Monitoring

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Child Growth Monitoring](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FChild_growth_monitoring&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Children at 0-6 months	- Current||
|Children at 0-6 months	- Normal||
|Children at 0-6 months	- Moderately underweight||
|Children at 0-6 months	- Underweight||
|Children at 7 months - Current||
|Children at 7 months - Normal||
|Children at 7 months - SAM||
|Children at 7 months - MAM||

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FLinelist_for_child_growth_monitoring&PARAM_DYNAMIC_WHERE=and+%22PHC%22+%3D+%27Mohnakavchali%27+and+%22Age+in+months%22+between+6+and+6.5&_eventId_drillReport=&_flowExecutionKey=e194s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status

## 10. Child Growth Monitoring (7 months to 5 years)

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Child Growth Monitoring (7 months to 5 years)](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FChild_growth_monitoring_7_month_to_5_year_&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Total children 7 months to 5 years||
|Latest grade - Normal||
|Latest grade - SAM||
|Latest grade - MAM||
|Removed from SAM||
|Added to SAM||
|CMTC referred child - State Hospital||
|CMTC referred child - SRH||
|CMTC referred child - CHC Pindval||
|CMTC referred child - CHC KAPRADA||
|CMTC referred child - PHC hospital||
|CMTC referred child - Private Hospital||
|CMTC referred child - CHC NANAPONDHA||
|CMTC referred child - Total||

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FLinelist_for_child_grwoth_monitoring_7_month_to_5_years&PARAM_DYNAMIC_WHERE=and+%22PHC%22+%3D+%27Mohnakavchali%27+and+%22Place+of+referral%22+like+%27%25State+hospital%25%27++and+visit_number%3D1+&_eventId_drillReport=&_flowExecutionKey=e197s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status

## 11. Child and Maternal Death

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Child and Maternal Death](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FChild_and_Maternal_Death&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Neonatal Death||
|Infant Death||
|Child Death||
|Maternal Death||

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FChild___Program_Exit_Linelist&PARAM_PHC_NAME=Rohiyal+jangal&Exited=&PARAM_DYNAMIC_WHERE=and+reason_for_exit+%3D+%27Child+Death%27+and+date_part%28%27day%27%2C+date_of_death%3A%3Atimestamp+-+to_date%28%22Date+of+birth%22%2C+%27dd-mm-yyyy%27%29%3A%3Atimestamp%29+%3C%3D+365&_eventId_drillReport=&_flowExecutionKey=e200s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status

## 12. High-risk Delivery Care

**Criteria / Logic for data:**

**Title of Report in Jasper:** [High-risk Delivery Care](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FHigh_Risk_Delivery_Care&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Height <145 cm	||
|Age < 18 Yrs.||
|BMI <16||
|MUAC <18.5||
|Hb <7gm % DURING ANC||
|Gravida > 4||
|APH||
|Sickle Cell disease||
|Twins||
|Placenta Previa||
|LSCS||
|High BP||

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FDelivery_care_of_High_risk_Pregnancy_Linelist&PARAM_DYNAMIC_WHERE=+%22PHC%22%3D+%27Mohnakavchali%27+and+danger_sign+like+%27%25APH%25%27&_eventId_drillReport=&_flowExecutionKey=e203s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status

## 13. Expectant Mothers with Number of Risks

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Expectant Mothers with Number of Risks](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FExpectant_Mothers_with_no_of_risk&standAlone=true) 

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Only one risk||
|2-3 risks present||
|More than 3 risks present||

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FLinelist_for_Expectant_Mothers&PARAM_DYNAMIC_WHERE=+%22PHC%22%3D+%27Mohnakavchali%27+and+total_no_of_risks+%3E+3&_eventId_drillReport=&_flowExecutionKey=e206s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status

## 14. Growth Monitoring(nutritional status)

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Growth Monitoring(nutritional status)](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FGrowth_Monitoring_nutritional_status&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Total no. of Children||
|SAM||
|MAM||
|Normal||
|SAM to MAM||
|MAM to Normal||
|MAM to SAM||
|Normal to MAM||
|Normal to SAM||
|SAM since last 6 Months||

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FGrowth_Monitoring_nutritional_status__Linelist&PARAM_DYNAMIC_WHERE=+phc+%3D+%27Mohnakavchali%27+and+normal_visit_two+%3D+%27Yes%27+and+%28nutritional_status+%3D+%27MAM%27+and+visit_number+%3D+1%29&_eventId_drillReport=&_flowExecutionKey=e209s2&reportLocale=en_GB)

**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status

## 15. Child - Morbidity Status Within 0-59 Days

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Child - Morbidity Status Within 0-59 Days](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FChild___Morbidity_Status_Within_0_59_Days&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|||
|||
|||
|||
|||

Line List for this Report

**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status

## 16. Child - Not visited within 60 days of birth

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Child - Not visited within 60 days of birth](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FChild_PNC___Not_Visited_Within_60_Days_of_Birth&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|Total Birth||
|Total Unvisited Within 60 Days||

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FChild_PNC_Linelist&PARAM_DATE_START=2021-09-17T11%3A17%3A18&PARAM_DATE_END=2021-11-15T11%3A17%3A18&PARAM_PHC_NAME=Rohiyal+jangal&Exited=&PARAM_DYNAMIC_WHERE=&_eventId_drillReport=&_flowExecutionKey=e215s2&reportLocale=en_GB)
**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status

## 17. Task generated and task completed

**Criteria / Logic for data:**

**Title of Report in Jasper:** [Task generated and task completed](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&_flowId=viewReportFlow&ParentFolderUri=%2FJNPCT%2FReports%2FAggregates&reportUnit=%2FJNPCT%2FReports%2FAggregates%2FTask_generated_and_task_completed&standAlone=true)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|--|
|PHC|Name of PHCs in the program area|
|ANC - Task generated||
|ANC - Task Completed||
|PNC - Task generated||
|PNC - Task Completed||
|SAM CHILDRENS(7 months - 5 years) - Task generated||
|SAM CHILDRENS(7 months - 5 years) - Task Completed||
|MAM CHILDRENS(7 months - 5 years) - Task generated||
|MAM CHILDRENS(7 months - 5 years) - Task Completed||
|NORMAL CHILDRENS(7 months - 5 years) - Task generated||
|NORMAL CHILDRENS(7 months - 5 years) - Task Completed||
|No Status - Task generated||
|No Status - Task Completed||
|Severely  Malnurished Children - Task generated||
|Severely  Malnurished Children - Task completed||
|Moderate Children - Task generated||
|Moderate Children - Task completed||
|Normal Grade Children - Task generated||
|Normal Grade Children - Task completed||
|No Status - Task generated||
|No Status - Task Completed||

[Line List for this Report](https://reporting-jasper.avniproject.org/jasperserver/flow.html?_flowId=viewReportFlow&reportUnit=%2FJNPCT%2FReports%2FLinelists%2FTask_generated_child_grade&PARAM_DYNAMIC_WHERE=phc++%3D+%27Mohnakavchali%27+and+f_previous_status+%3D+%27Severely+Underweight%27&_eventId_drillReport=&_flowExecutionKey=e216s2&reportLocale=en_GB)
**Filters:**

Start date and End Date - 

PHC 

Subcenter

Village

Exit Status