# Openchs ihmp wiki page

# Reports
**1.** [Census Report for IHMP](https://github.com/OpenCHS/ihmp/wiki#census-report-for-ihmp)

**2.** [List of Post natal Mothers](https://github.com/OpenCHS/ihmp/wiki#list-of-post-natal-mothers)

**3.** [List of the women who missed monthly periods](https://github.com/OpenCHS/ihmp/wiki#list-of-the-women-who-missed-monthly-periods)

**4.** [List of Women with RTI Symptoms](https://github.com/OpenCHS/ihmp/wiki#list-of-women-with-rti-symptoms)

**5.** [List of the women and their FP Status](https://github.com/OpenCHS/ihmp/wiki#list-of-the-women-and-their-fp-status)

**6.** [List of Pregnant Women](https://github.com/OpenCHS/ihmp/wiki/Home/#list-of-pregnant-women)

**7.** [List of Neo-natal Children](https://github.com/OpenCHS/ihmp/wiki/Home/#list-of-neo-natal-children)

**8.** [Monthly Progress Report](https://github.com/OpenCHS/ihmp/wiki/Home/#monthly-progress-report)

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


# Monthly Progress Report
**Purpose of the report**: User needs this report to see the progress of the program every month. 

**Title of the report in Metabase**: [Monthly Progress Report](https://reporting.openchs.org/question/382)

**Rows (along with logic for each row except the basic ones)** :

|Sr|Report|Indicator|Actual|Expected |% covered - Actual / Expected * 100|
|:--------|-----|-------|---------|-----------------------------------|---|
|1|Home visits by ASHA worker|Number of Home visits by ASHA worker to all Eligible couples|Count all Eligible couples/women where ASHA paid home visit (Monthly need assessment form) in the reporting month|Individual registration, Age <=49 years and Gender = Female and Marital Status = Married and enrolled under EC enrollment form|
|2|Home visits by ASHA worker|Number of Home visits by ASHA worker to all sterlized Eligible couples|Count all sterlized Eligible couples/women where ASHA paid home visit (Monthly need assessment form) in the reporting month|Individual registration, Age <=49 years and Gender = Female and Marital Status = Married and enrolled under EC enrollment form and ques 'Is sterlized' = YES|
|3|Home visits by ASHA worker|Number of Home visits by ASHA worker to all non-sterlized Eligible couples|Count all non sterlized Eligible couples/women where ASHA paid home visit (Monthly need assessment form) in the reporting month|Individual registration, Age <=49 years and Gender = Female and Marital Status = Married and enrolled under EC enrollment form and ques 'Is sterlized' = NO|
|4|Home visits by ASHA worker|Number of home visits paid by ASHA worker to married adolescent girls of age <=19 years|Count all married adolescent girls where ASHA paid home visit (Monthly need assessment form) in the reporting month and Age <= 19|Individual registration, Age <=19 years and Gender = Female and Marital Status = Married and enrolled under EC enrollment form|
|5|Home visits by ASHA worker|Number of home visits paid by ASHA worker to young married women of age 20-24 years|Count all young married women of age 20-24 years where ASHA paid home visit (Monthly need assessment form) in the reporting month|Individual registration, Age = 20-24 years and Gender = Female and Marital Status = Married and enrolled under EC enrollment form|
|6|BCC activities by facilitaors|Number of group meetings for Married adolecent girls conducted in the reporting month|Count for Q2 = Yes from BCC meetings for married adolescent girls section of ASHA input form |Count for Q1 = Yes from BCC meetings for married adolescent girls section of ASHA input form |
|7|BCC activities by facilitaors|Number of married adoelscent girls attened meeting |Value of Q4 from BCC meetings for married adolescent girls section of ASHA input form |20|
|8|BCC activities by facilitaors|Number of group meetings for Young married women|Count for Q2 = Yes from BCC meetings for Young married women section of ASHA input form |Count for Q1 = Yes from BCC meetings for Young married women section of ASHA input form |
|9|BCC activities by facilitaors|Number of young married women attened meeting |Value of Q4 from BCC meetings for Young married women section of ASHA input form |20|
|10|BCC activities by facilitaors|Number of meeting with parents of unmarried girls |Count for Q2 = Yes from BCC meetings for parents of unmarried adolescnet girls of ASHA input form |Count for Q1 = Yes from BCC meetings forparents of unmarried adolescnet girls of ASHA input form |
|11|BCC activities by facilitaors|Number of parents of unmarried girls attended meeting |Value of Q4 from BCC meetings for for parents of unmarried adolescnet girls of ASHA input form |20|
|12|BCC activities by facilitaors|Number of VHSNC/SHDC/MAS meetings |Count for Q2 = Yes from meetingsVHSNC/SHDC/MAS committee of ASHA input form |Count for Q1 = Yes from meetingsVHSNC/SHDC/MAS committee of ASHA input form |
|13|BCC activities by facilitaors|Number of VHSNC/SHDC/MAS members attended meeting |Value of Q4 from meetingsVHSNC/SHDC/MAS committee of ASHA input form |NA|NA|
|14|Antenatal care|Number of eligible couples who missed monthly period in the reporting month|"Count for all women - if Q2=YES from Menstrual surviellance section of Form1 (Need Assessment form) for the reporting month Same as we are doing in line list report."|NA|NA|
|15|Antenatal care|"Number of pregnant mothers from EC"|Count for all women - if Q5=YES from Menstrual surviellance section of Form1 (Need Assessment form) for the reporting month ||
|16|Antenatal care|"Number of pregnant mothers from Pregnancy program"|Number of women enrolled in pregnancy program and delivery/abortion form is not filled in the given date range||
|17|Antenatal care|Number of pregnant mothers who undergone antenatal check up in reporting month|Count for all pregnant mothers if Q1=Yes for the reporting month from section Antenatal examination of 'ASHA ANC' form for the reporting month|"Sr No 15 Number of pregnant mothers from Pregnancy program"|
|18|Antenatal care|Number of pregnant mothers who reported any one symptom of antenatal complication |Count for all pregnant mothers if Q1=Yes for the reporting month from section Pregnancy complication of 'ASHA ANC' form for the reporting month|"Sr No 15 Number of pregnant mothers from Pregnancy program"|
|19|Antenatal care|Number of pregnant mothers who took treatment for Antenatal complications|Count for all pregnant mothers if Q2=Yes for the reporting month from section Pregnancy complication of 'ASHA ANC' form for the reporting month|Sr No 17 Number of pregnant women who reported any one symptom of ante natal complication|
|20|Intranatal care|Number of mothers delivered in the reporting month|"Count all mothers who delivered in the reporting month i.e. all mothers for them delivery form is filled in the reporting month (Pregnancy Module - Delivery form)"|NA|NA|
|21|Intranatal care|Number of mothers delivered in the hospital |"Count all mothers who delivered in the reporting month i.e. all mothers for them delivery form is filled and date of delivery falls in the reporting month and 'Place of Delivery' is other than 'Home' and 'Transit'. (Pregnancy Module - Delivery form)"|Sr No 19 - Number of mothers delivered in the reporting month|
|22|Intranatal care|Number of mothers whose pregnancy outcome was abortion |"Count all mothers for them 'Abortion form' is filled and 'date of abortion' is in the selected date range.(Pregnancy Module - Abortion form)"|NA|NA|
|23|Postnatal care|Number of postnatal mothers |Count all the women with delivery form filled and Delivery date is <=48 days |NA|NA|
|24|Postnatal care|Number of postnatal mothers who received Post natal care through ASHA worker|"Count all the women with delivery form filled and Delivery date is <=48 days and 'Mother PNC' form is filled in the given date range. (Count one woman once in the report for. eg: If a woman gets PNC visit twice in that time range then count it as 1)"|Sr. No 22 Number of postnatal mothers|
|25|Postnatal care|Number of postnatal mothers who received Post natal care through ANM|"Count number of postnatal mothers (Delivery date is <=48 days) and date of post natal form is between the date range selected and In Mother PNC form question 'How many home visits conducted by ANM within 42 days after delivery' is answered as > 0 "|Sr. No 22 Number of postnatal mothers|
|26|Postnatal care|Number of postnatal mothers with any one symptom of postnatal complication |Count if postnatal mother has any one of symptom i.e. Q1 to Q11 is Yes under 'Danger Sign' section of Mother PNC form for the reporting month |Sr. No 22 Number of postnatal mothers|
|27|Postnatal care|Number of postnatal mothers who experience any one postnatal complication took treatment|"Count Q1=Yes of 'Treatment taken for Postnatal complication' section under Mother PNC form for the reporting month (Take most recent PNC form in the given time range)"|Sr. No 25 Number of postnatal mothers with any one symptom of postnatal complication |
|28|Neonatal care|Number of neonates|"Count all neonates who are enrolled in the Child program selected date rangeFor Neonates (Age <= 28 days)"|NA|NA
|29|Neonatal care|Number of LBW neonates|Count all the neonates where answer to question - Weight of baby at the time of Birth is <=2.499 Kgs (from Birth form)|Sr. No. 28 Number of Neonates|
|30|Neonatal care|Number of neonates experience any one neonatal complication|Count neonataes if Q1 to Q13 is YES from Complaints reported for Neonates/newborn from Neonatal form |Count all neonates who are enrolled in the Neonatal form in the reporting month |
|31|Neonatal care|Number of neontaes who had complecations taken treatment|Count neonates who took treatment for danger signs i.e. q15=YES from Complaints reported for Neonates/newborn from Neonatal form |Sr No 29 Number of Neonates experience any neonatal complication|
|32|Tracking of behaviours of recently delivered mothers|Number of deliveries in the reporting month |Count all mothers who delivered in the reporting month i.e. all mothers who enrolled in Intra natal care form and date of delivery i.e. q4 is falls in the reporting month from intra-natal care form|NA|NA|
|33|Tracking of behaviours of recently delivered mothers|Number of delivered mothers registered within 12 weeks of their pregnancy for antenatal care|"Count the mothers who delivered in the reporting month and who got regsitered for Antenatal care within 12 weeks of gestation i.e. Q2 (Date of registration for antenatal care) from ASHA ANC from section general Calculate the weeks between the above registration date and LMP (from pregnancy enrolment form), if it comes <= 12 weeks count that woman in the indicator"|Sr. No - 22 - No of Post natal mother|
|34|Tracking of behaviours of recently delivered mothers|Number of delivered mothers who undergone 5 antental check ups |Count mothers who delivered in the reporting month and sum of all entries where Q1(Is antenatal examination done?)=YES is reported for their antenatal period (9 months duration) from Antenatal examination section of ASHA ANC form |Sr. No 22 - No of Post natal mother|
|35|Tracking of behaviours of recently delivered mothers|Number of delivered mothers who had taken 2 TT injection during pregnancy|Count mothers who delivered in the reporting month and who took 2 TT injections in their antenatal period i.e. coun for Q1,Q2,and Q3 for YES from vaccination section of ASHA ANC form |Sr. No 22 - No of Post natal mother|
|36|Tracking of behaviours of recently delivered mothers|Number of delivered mothers who consumed at least 100 IFA tablets during pregnancy |Count mothers who delivered in the reporting month and sum of all entries of Q1 (No of IFA tablets consumed? ) that reported for their antenatal period (9 months duration) from IFA consumption section of ASHA ANC form |Sr. No 22 - No of Post natal mother|
|37|Reproductive tract infections|Number of married adolescent girls of age <=19 years who reported any one symptom of RTIs in the reporting month|"(Need assessment form) Women aged <=19 years if - answer of Q1 of Form 1/Monthly needs assesemnet/RTI section = any one symptom i.e. Not equal to ""none"""|Sr. No 4 - Number of home visits paid by ASHA worker to married adolescent girls of age <=19 years|
|38|Reproductive tract infections|Number of young married women of age 20-24 years who reported any one symptom of RTIs in the reporting month|"(Need assessment form) Women aged 20-24 years if - answer of Q1 of Form 1/Monthly needs assesemnet/RTI section = any one symptom i.e. Not equal to ""none"""|Sr. No 5 - Number of home visits paid by ASHA worker to young married women of age 20-24 years|
|39|Reproductive tract infections|Total young married women <=24 years of age reported any one symptom of RTIs in the reporting month|Sr. No 37+ Sr No 38|Sr. No 4 + Sr. No 5|
|40|Reproductive tract infections|Young married women with RTI symptoms took treatmnet |(Need assessment form) Count all women if Q3 (Taken treatment for RTI symptoms?) of RTI section = YES where need assessment form is filled in the selected time range|"Women if - answer of Q1 (Currently having any one symptom of RTIs?) of Form 1/Monthly needs assesemnet/RTI section = any one symptom i.e. Not equal to ""none"""|
|41|Family planning|Number of married adolescent girls of age <=19 years currently using any method of family planning to delay pregnancy in the reporting month|(Need assessment form) Count all women of age <=19 years if Q1 (Whether using any family planning method currently?) = Yes where need assessment form is filled in the selected date range|Sr. No 4 - Number of home visits paid by ASHA worker to married adolescent girls of age <=19 years|
|42|Family planning|Number of young married women of age 20-24 years currently using any method of family planning to delay pregnancy in the reporting month|(Need assessment form) Count all women of age 20-24 years if Q1=Yes and need assessment form is filled in the selected time range|Sr. No 5 - Number of home visits paid by ASHA worker to young married women of age 20-24 years|
|43|Family planning|Number of young married women of age <=24 years currently using any method of family planning to delay pregnancy in the reporting month|Sr. No 41 + Sr. No 42|Sr. No 4 + Sr. No 5|
|44|Family planning|Number of young married women of age <=24 years currently using Condom to delay pregnancy in the reporting month|(Need assessment form) Count all women for Q2 (Which family planning method is she currently using for delaying conception?) =Condom for and need assessment form is filled in the selected date range|NA|NA
|45|Family planning|Number of young married women of age <=24 years currently using Oral Contraceptive pills to delay pregnancy in the reporting month|(Need assessment form) Count all women for Q2 (Which family planning method is she currently using for delaying conception?) =Oral Contraceptive pills and need assessment form is filled in the selected date range|NA|NA
|46|Family planning|Number of young married women of age <=24 years currently using Copper T to delay pregnancy in the reporting month|(Need assessment form) Count all women for Q2 ((Which family planning method is she currently using for delaying conception?)) =Copper T and need assessment form is filled in the selected date range|NA|NA
|47|Family planning|Number of young married women of age <=24 years currently using any method of family planning since last 12 months to delay pregnancy in the reporting month|(Need assessment form) Count all women who are using the FP methods since last 6 month i..e. Q3 (Since last how many month is she using the FP method?) =Yes or User for last 12 months and need assessment form is filled in the selected date range|NA|NA
|48|Family planning|Number of young married women of age <=24 years showed desire to use temorary family planning methods to delay pregnancy in the reporting month|(Need assessment form) Count all women for Q4 (Whether desire to use any FP methods in future?) =Yes And the need assessment form is filled in the selected date range.|Count all young married women of age 20-24 years where ASHA paid home visit in the reporting month|
|49|Family planning|Number of young married women of age <=24 years who showed desire to use temorary family planning methods in the last month are actually using FP methods in the reporting month |Count all women if Q1 (Whether using any family planning method currently?) =Yes this month and Q3 (Whether desire to use any FP methods in future?) =Yes in the last month - from FP section from need assessment form|Number of young married women of age <=24 years who showed desire to use temorary family planning methods in the last month (Q3 of Form 1/Monthly needs assesemnet/Family planning section i.e. if Q3=YES in previous month)|
|50|Family planning|Number of young married women who had undergone sterlization operation|Count all women who are sterlised and the Monthly visit is done by ASHA in the given time period|Count all young married women of age 20-24 years where ASHA paid home visit in the reporting month|
|51|Family planning|Number of postnatal mothres who have started use of FP methods to delay pregnancy |Count all Women who using FP method this month (Women if Q1 (Whether using any family planning method currently? from need assessment form) = users and also delivery date <= 48 days from Pregnancy module and delivery form|Sr. No 22 - No of Post natal mother|
|52|Family planning|Number of non users of temporary FP users in the privious month have started using FP methods in the reporting month|Count all Women who using FP method this month but they were not using it in the previos month (Women if Q1 (Whether using any family planning method currently? from need assessment form) in the selected time range = users this month BUT = non user in the previous month)|Count all FP non users in the previous month - (Women if Q1 of Form 1/Monthly needs assesemnet/Family planning section & answer of Q1 = non user i.e. not using any one menthod) |
|53|Family planning|Number of FP users in the privious month have stopped using FP methods in the reporting month |Count all Women who stopped using FP method this month but they were using it in the previos month (Women is Non users this month BUT was user in the previous month)|"Count all FP users in the prvious month - (Women if Q1 of Form 1/Monthly needs assesemnet/Family planning section & answer of Q1 = user i.e. using any one menthod i.e. for those who reportted option except ""Non user"") "|
|54|Vital events|Number of death occurred in the reproting month|Count death reported from Death register for the reporting month|NA|NA|
|55|Vital events|Number of death of women 15-45 occurred in the reproting month|Count from Q5 & Q6 of the death regieter i.e. if Q5>=15 & Q5<=45 & Q6=Female|NA|NA|
|56|Vital events|Number of neonatal deaths occurred in the reporting month|Count from Q5 & Q6 of the death regieter i.e. if Q5>=0 month & Q5<=1 month |NA|NA|
|57|Vital events|Number of infant death occurred in the reporting month|Count from Q5 & Q6 of the death regieter i.e. if Q5>=0 month & Q5<=11 month |NA|NA|
|58|Vital events|Number of girls marriage recorded in the reporting month|Count if Q3=Female from the marriage register for the reporting month|NA|NA|
|59|Vital events|Number of boys marriage recorded in the reporting month|Count if Q3=Male from the marriage register for the reporting month|NA|NA|

**Filters:** PHC, Subcenter, Village, ASHA. filter between two dates (Until unless user will apply the date filters, data will not be shown), Individual status.
