# Openchs ihmp wiki page

# Reports
**1.** [Census Report for IHMP](https://github.com/OpenCHS/ihmp/wiki#census-report-for-ihmp)

**2.** [List of Post natal Mothers](https://github.com/OpenCHS/ihmp/wiki#list-of-post-natal-mothers)

**3.** [List of the women who missed monthly periods](https://github.com/OpenCHS/ihmp/wiki#list-of-the-women-who-missed-monthly-periods)

**4.** [List of Women with RTI Symptoms](https://github.com/OpenCHS/ihmp/wiki#list-of-women-with-rti-symptoms)

**5.** [List of the women and their FP Status](https://github.com/OpenCHS/ihmp/wiki#list-of-the-women-and-their-fp-status)

**6.** [List of Pregnant Women](https://github.com/OpenCHS/ihmp/wiki/Home/#list-of-pregnant-women)

**7.** [List of Neo-natal Children](https://github.com/OpenCHS/ihmp/wiki/Home/#list-of-neo-natal-children)

## Census Report for IHMP
**Purpose of the report:** This report is used to have a broad understanding of how the program is improving the KPIs of that area or currently what is the status of various health parameters in that area.

**Title of Report in Metabase**: [Census Report for IHMP](https://reporting.openchs.org/question/304)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Indicator | Various indicators that need to be tracked for a given population in a given time range|
|Actual | Actual Number of the given indicator in the area in a given date range|
|Expected|Expected Number for that indicator in the area in a given date range (Mainly that is calculated based on the population)|
|% Covered Actual Vs Expected| Percentage Coverage for each indicator in that area. % is calculated as ((Actual/Expected)*100)|

**Filters:** PHC, Subcenter, Village, Name of ASHA, Filter between two dates 
                    (By default It will show the total Numbers irrespective of the time and area)

**Logic for data:** The report Calculate all the indicator individually and then all the indicators are put together. Voided Individuals will not be calculated.


 ## List of Post-natal Mothers
**Purpose of the report:** This list shows all the post-natal mothers in that area in the selected date range.

**Title of the report in the Metabase:** [List of Post-natal mothers](https://reporting.openchs.org/question/309)

**Logic for data:** List of women with the delivery form filled and delivery date <= 48 days. Exited women will also show in this reort if the visit is done during selected date range.

**Columns (along with logic for columns except for the basic ones):**

|Column|Description|
|:--------|-----|
|PHC | Name of the PHC|
|Subcenter | Name of the Subcenter|
|Village | Name of the Village|
|ASHA | Name of the Asha|
|Name of Women | Name of the Woman |
|House number | Household number of Woman|
|date of delivery | Date of delivery that is captured in the delivery form of pregnancy program|
|Where delivered | Place of delivery that is captured in the delivery form of pregnancy program|
|No of home visits done by ANM | Number of visits that ANM has given to that women during the PNC. This Number will come from the recent PNC encounter.|
|No of Visits by ASHA| Number of PNC encounters done by ASHA|
|Any postnatal complication | from recent mother PNC form (If any question has identified any complication from Danger sign Section)|
|Taken treatment for complication | If there is any complication to the mother during PNC period then whether she has taken any treatment for that. The Value (Yes/No) will come in this column.|

**Filters:** PHC, Subcenter, Village, ASHA, Filter between two dates (Until unless user will apply the date filters, data will not be shown)

 # List of the women who missed monthly periods
**Purpose of the report:** This report should have the list of all the women who have missed their periods in the given date range. 

**Title of the Report in Metabase:** [List of the women who missed monthly periods](https://reporting.openchs.org/question/307)

**Logic for data:** If the answer of question `Whether missed monthly periods` of *Monthly needs assessment* Form = YES. (We will consider the latest Monthly visit during the date range selected). Exited women will also show in this reort if the visit is done during selected date range.

**Columns (along with logic for columns except the basic ones)**: 

|Column|Description|
|:--------|-----|
|PHC | Name of the PHC|
|Subcenter | Name of the Subcenter|
|Village | Name of the Village|
|ASHA | Name of the Asha|
|Name of Women | Name of the Woman|
|House number | Household number of the Woman|
|Remarks|Empty column (User can put any remark in this column)|

**Filters:** PHC, Subcenter, Village, ASHA. filter between two dates on need assessment encounter date (Until unless user will apply the date filters, data will not be shown)


 # List of Women with RTI Symptoms
**Purpose of the report:** Show the list of Women with any kind of RTI symptoms.

**Title of the Report in Metabase:** [List of Women with RTI Symptoms](https://reporting.openchs.org/question/308)

**Logic for the data:** If the woman has reported any RTI symptom during the monthly need assessment form (monthly visit), then the woman will show in the list. (We will consider the latest Monthly visit during the date range selected). Exited women will also show in this reort if the visit is done during selected date range.

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|-----|
|PHC | Name of the PHC|
|Subcenter | Name of the Subcenter|
|Village | Name of the Village|
|ASHA | Name of the Asha|
|Name of Women | Name of the Women from Individual reg form|
|House number | Household number of Woman|
|RTI symptom reported | Symptoms of RTI reported by ASHA|
|Taken treatment for RTI | Whether any treatment taken (Yes/NO)|
|Cured | Whether the symptoms are cured by the treatment (Yes/No)|
|Remarks | Empty column (User can put any remark in this column)|

**Filters:** PHC, Subcenter, Village, ASHA, Filter between two dates(Until unless user will apply the date filters, data will not be shown)


 # List of the women and their FP Status
**Purpose of the report:** To get the list of all the women eligible for Family Planing

**Title of the report in the Metabase:** [List of Women and their Family Planning status.](https://reporting.openchs.org/question/311)

**Logic for data:**  List of all the women with family planning information. (from recent visit of monthly need assessment form). Exited women will also show in this reort if the visit is done during selected date range.

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|-----|
|PHC | Name of the PHC|
|Subcenter | Name of the Subcenter|
|Village | Name of the Village|
|ASHA | Name of the Asha|
|Name of Women | Name of the Women |
|House number | Household number of Woman|
|Current Status | User/Non-User/Desire to use (from monthly need assessment form – recent visit)|
|Family Method used by woman | from monthly need assessment form – recent visit (In case current status  – User)
|FP method desire to use | from monthly need assessment form – recent visit (In case current status  – Desire to Use) (Answer to question ‘What FP method would she like to use?’)|
|Duration of Use (Months) | From how many months the woman is using the particular family planning method. form – recent visit (In case current status  – User)|
|No of Children - Girl | Number of girl child of the woman (from Enrolment form of EC)|
|No of Children - Boy | Number of boy child of the woman (from Enrolment form of EC)|
|date of last pregnancy outcome | When the last pregnancy ended for the woman. (from Enrolment form of EC)|
|Remarks | Empty column (User can put any remark in this column)|

**Filters:** PHC, Subcenter, Village, Slum, ASHA, filter between two dates (Until unless user will apply the date filters, data will not be shown)

 # List of Pregnant Women
**Purpose of the report**: To get the list of all the pregnant women currently enrolled in the program.

**Title of the report in Metabase**: [List of Pregnant Women.](https://reporting.openchs.org/question/312)

**Logic for data:** All the women enrolled in the pregnancy program and pregnancy outcome encounter (Delivery/Abortion) is not done. Exited women will also show in this reort if the visit is done during selected date range.

**Columns (along with logic for columns except the basic ones)** :

|Column|Description|
|:--------|-----|
|PHC | Name of the PHC|
|Subcenter | Name of the Subcenter|
|Village | Name of the Village|
|ASHA | Name of the Asha|
|Name of pregnant woman | Name of the Women |
|House number | Household number of Mother|
|Month of gestation | Month of pregnancy (Calculate month of gestation from LMP from enrollment form of Pregnancy program)|
|EDD | Estimated Date of Delivery (from enrolment program)|
|Number of ANC done| Count of the question `Whether antenatal examination done= YES` from the section Antenatal examination from all previous ‘ASHA ANC’ form.|
|TT1 taken | Get this value when this is capture from ASHA VHND or ASHA ANC.|
|Number of IFA consumed | SUM of all the IFA consumed from IFA consumed section of all previous “ASHA ANC” form.|
|Any antenatal complication| From latest ASHA ANC form Pregnancy complication if question `Pregnancy complications` is other than NONE|
|Taken treatment for complication| from latest ASHA ANC form Pregnancy complication answer of question `Whether antenatal examination done`|
|Remarks | Empty column (User can put any remark in this column)|

**Filters:** PHC, Subcenter, Village, Slum, ASHA, filter between two dates (Until unless user will apply the date filters, data will not be shown)


# List of Neo-natal Children
**Purpose of the report**: List of currently neonatal children in the system and user should be able to filter by LBW children.

**Title of the report in Metabase**: [List of Neo-natal Children](https://reporting.openchs.org/question/376)

**Logic for data:** All the children enrolled in the child program and age <= 28 days.

**Columns (along with logic for columns except the basic ones)** :

|Column|Description|
|:--------|-----|
|PHC | Name of the PHC|
|Subcenter | Name of the Subcenter|
|Village | Name of the Village|
|ASHA | Name of the Asha|
|Name of Neonates | Name of individuals from the registration form|
|Name of mother | Name of mother of that child if the mother is added as relative|
|House number | House number from registration form|
|Date of birth | DOB from Registration form|
|Birth weight | Birth weight from the birth form|
|Any neonatal complication | From recent Neonatal form|
|Taken Treatment for complication | From recent Neonatal form|
|Whether using thermal bags/blanket |  From Neonatal form. if question “What did you do to keep your baby warm within the first 7 days of birth?” is selected the option THERMAL BAG.|
|Child suffering from Diarrhoea | From recent Neonatal form|
|taken treatment for diarrohea | From the recent neonatal form (Answer of question 15.)|
|Remarks | Empty column|

**Filters:** PHC, Subcenter, Village, ASHA. filter between two dates (Until unless user will apply the date filters, data will not be shown), Low weight Birth (filter options, All, YES, NO) 