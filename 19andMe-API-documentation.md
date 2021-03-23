# Home

Hello, we want to help you get started with using 19andMe API!

The 19andMe API enables programmatic access to the COVID-19 risk calculator in unique and advanced ways. Use it to estimate COVID-19 risks, get county-level underreporting factor, identify segments of the population with high vulnerability, and so much more.

## Endpoint URL
`https://api.covid19.mathematica.org/score`

## Authentication and rate limits
Email [Mathematica](Communications@mathematica-mpr.com) to get an API key.
<br><br>Rate limit: 500 requests per 15-minute window
 
## Query parameters

|Name   | Type  | Description | Potential values  | Validations|
|-------|-------|-------------|-----------------|------------|
|zip <kbd>REQUIRED</kbd> |str   |Zip code, 5 digits| 00001 - 99999| str that is five digits long, if not five digits long, zfill(5)  |   
|age <kbd>REQUIRED</kbd> |int   |Age   |0 - 122   |<ul><li>is a numeric and not missing if not, return message “Age must be an integer.”</li><li>age > = 0 if not, return error message “Age can't be negative.”</li><li>age < 123 if not, return “According to the Guinness World Records, age must be smaller than 123.”</li></ul>|
|sex <kbd>REQUIRED</kbd>  |str   |Sex assigned at birth   |"male", "female", "sex_other"   |can only be one of the three potential values   |
|symptoms <kbd>OPTIONAL</kbd>|list of strings|List of symptoms|['loss_smell_taste', 'severe_cough', 'severe_fatigue', 'loss_appetite', 'other'] <br><br>(formerly: [“is_loss_smell_taste”, “is_cough”, “is_fatigue”, “is_skip_meal”, “is_other”])| can only be one of the five potential values   |
|conditions <kbd>OPTIONAL</kbd>|list of strings|List of pre-existing conditions|['renal_disease', 'cardiovascular_disease', 'diabetes', 'hypertension',                   'smoking', 'immunocompromised', 'lung_disease', 'obesity', 'pregnancy', 'cancer', 'sickle_cell', 'other'] <br><br> (formerly: [“is_renal”, “is_cvd”, “is_diabetes”, “is_hyper”, “is_smoker”, “is_immune”, “is_lung”, “is_obesity”, “is_other”])| <ul><li>can only be one or more of the nine potential values.</li></ul>  |
|direct_contacts <kbd>REQUIRED</kbd> <br><br> (formerly 'nppl')|int|Number of people you come into close contact with in a week|0 - 100|if live_w_others is TRUE, direct_contacts >=1|
|live_w_others <kbd>REQUIRED</kbd> <br><br> (formerly 'is_roommate')|str|Do you live with other people?|"True", "False"||
|indirect_contacts <kbd>REQUIRED</kbd> <br><br> (formerly 'nppl2')|int|Number of people your housemates come into close contact with in a week|0 - 100||
|hand <kbd>REQUIRED</kbd>|str|Do you wash your hands per CDC guidance?|"True", "False"||
|ppe <kbd>REQUIRED</kbd>|str|Do you wear personal protection equipment per CDC guidance?|"True", "False"||
|vaccine <kbd>OPTIONAL</kbd>|str|Name of COVID-19 vaccine received, if any|"pfizer","moderna", "johnsonandjohnson"/"jandj"|Can only be one of the potential values (not case sensitive, spaces allowed)|
|doses <kbd>OPTIONAL</kbd>|int|Number of doses of the vaccine received|1-2 (for Pfizer and Moderna) or 1 (for JandJ||
|days_since_last_dose <kbd>OPTIONAL</kbd>|int|Number of days since most recent dose of vaccine <br><br> (If most recent dose received more than 14 days ago, enter 14)|0-14||

## Example requests
```python
{
"zip": "64034",
"age": 29,
"sex": "female",
"symptoms": [],
"direct_contacts": 1,
"live_w_others": 'True',
"indirect_contacts": 10,
"hand": 'True',
"ppe": 'True',
"conditions": ['renal_disease'],
"vaccine": "pfizer",
"doses": 1,
"days_since_last_dose": 7
}
```
## Example responses
### An example of the output for a zipcode with one associated county is:
```json
{
    "results": [
        {
            "fips": "29095",
            "latest_day": "11/16/2020",
            "underreport_factor": 1.1980451922084774,
            "county": "Jackson County, MO",
            "cumulative_cases": 42292,
            "cases_past14d": 9452,
            "est_current_sick": 11323.923156754528,
            "exposure_risk": 0.001561826954290037,
            "sympt_covid_risk": 0.7005671424739729,
            "hosp_risk": 0.026597418948693736,
            "icu_risk": 0.009841045011016682,
            "death_risk": 0.0005313617826306004,
            "vulnerability_risk": 0.03696982574234102,
            "risk_score": 93.28320484228536,
            "flu_risk_natl_avg": 0.004146874511131606,
            "risk_reduction_handwash": 0.5491409951751405,
            "risk_reduction_ppe": 0.6796597851321557,
            "name": "Jackson County, MO",
            "n_case_today": 42292,
            "moving_casecount": 9452,
            "est_unreported_sick": 11323.923156754528,
            "score": 93.28320484228536,
            "prob_flu": 0.004146874511131606,
            "risk_hand_delta": 0.5491409951751405,
            "risk_ppe_delta": 0.6796597851321557,
            "vaccine_reduction": 0
        }
    ],
    "disclaimer": "Your use of this tool is subject to these Terms of Use: https://19andme-pub-0812304701987.s3.amazonaws.com/COVID-19+Risk+Calculator+Terms+of+Use+-+042220.pdf THE INFORMATION PROVIDED BY THIS TOOL IS NOT MEDICAL ADVICE AND CANNOT BE USED TO DIAGNOSE OR TREAT ANY MEDICAL CONDITION."
}
```

### An example of the output for a zipcode with two associated counties is:
```json
{
    "results": [
        {
            "fips": "25025",
            "latest_day": "11/16/2020",
            "underreport_factor": 1.1248439052285761,
            "county": "Suffolk County, MA",
            "cumulative_cases": 34194,
            "cases_past14d": 3940,
            "est_current_sick": 4431.88498660059,
            "exposure_risk": 0.0005341826741563397,
            "sympt_covid_risk": 0.7005671424739729,
            "hosp_risk": 0.026597418948693736,
            "icu_risk": 0.009841045011016682,
            "death_risk": 0.0005313617826306004,
            "vulnerability_risk": 0.03696982574234102,
            "risk_score": 93.28002700924358,
            "flu_risk_natl_avg": 0.004146874511131606,
            "risk_reduction_handwash": 0.549706199529214,
            "risk_reduction_ppe": 0.679883719611925,
            "name": "Suffolk County, MA",
            "n_case_today": 34194,
            "moving_casecount": 3940,
            "est_unreported_sick": 4431.88498660059,
            "score": 93.28002700924358,
            "prob_flu": 0.004146874511131606,
            "risk_hand_delta": 0.549706199529214,
            "risk_ppe_delta": 0.679883719611925,
            "vaccine_reduction": 0
        },
        {
            "fips": "25021",
            "latest_day": "11/16/2020",
            "underreport_factor": 3.4442126181632813,
            "county": "Norfolk County, MA",
            "cumulative_cases": 15360,
            "cases_past14d": 1770,
            "est_current_sick": 6096.256334149008,
            "exposure_risk": 0.0008359391486111626,
            "sympt_covid_risk": 0.7005671424739729,
            "hosp_risk": 0.026597418948693736,
            "icu_risk": 0.009841045011016682,
            "death_risk": 0.0005313617826306004,
            "vulnerability_risk": 0.03696982574234102,
            "risk_score": 93.28096028976958,
            "flu_risk_natl_avg": 0.004146874511131606,
            "risk_reduction_handwash": 0.5495402334682639,
            "risk_reduction_ppe": 0.6798179961832636,
            "name": "Norfolk County, MA",
            "n_case_today": 15360,
            "moving_casecount": 1770,
            "est_unreported_sick": 6096.256334149008,
            "score": 93.28096028976958,
            "prob_flu": 0.004146874511131606,
            "risk_hand_delta": 0.5495402334682639,
            "risk_ppe_delta": 0.6798179961832636,
            "vaccine_reduction": 0
        }
    ],
    "disclaimer": "Your use of this tool is subject to these Terms of Use: https://19andme-pub-0812304701987.s3.amazonaws.com/COVID-19+Risk+Calculator+Terms+of+Use+-+042220.pdf THE INFORMATION PROVIDED BY THIS TOOL IS NOT MEDICAL ADVICE AND CANNOT BE USED TO DIAGNOSE OR TREAT ANY MEDICAL CONDITION."
}
```

## API endpoint outputs
|Name|Type|Description|
|---|---|---|
|fips|str|FIPS code that matches the zip code|
|county|str|County name|
|latest_day|date|The most recent date in the USAFacts data|
|case_past14d|int|Number of new cases in the past 14 days<br><br> (formerly 'moving_casecount')|
|cumulative_cases|int|Total confirmed cases <br><br> (formerly 'n_case_today')|
|underreport_factor|num|County-level under reporting factor|
|est_current_sick|num|Estimated total active cases, including those not officially reported <br><br> (formerly est_unreported_sick)|
|exposure_risk|num|Estimated probability of catching COVID-19 through community transmission|
|hosp_risk|num|Estimated risk of hospitalization conditioning on COVID-19 infection|
|icu_risk|num|Estimated risk of requiring an ICU conditioning on COVID-19 infection|
|death_risk|num|Estimated mortality risk conditioning on COVID-19 infection|
|vulnerability_risk|num|The sum of risk of hospitalization, risk of requiring ICU, and risk of dying|
|sympt_covid_risk|num|Estimated probability that you have symptomatic COVID-19 given the self-reported symptoms|
|risk_score|num|COVID-19 risk score, a semi-quantitative score of 1 to 100. <br><br> (formerly 'score')|
|flu_risk_natl_avg|num|Probability of an average American catching flu during the flu season|
|risk_reduction_handwash|num|Percent lower risk of being exposed to COVID-19 by following hand hygiene guidelines|
|risk_reduction_ppe|num|Percent lower risk of being exposed to COVID-19 by wearing PPE|
|vaccine_reduction|num|Percent lower risk from vaccine|
|disclaimer|str|Disclaimer|



