# Airline Digital Fraud & Loyalty Investigation Lab

**Created by Ahmed Yusuf**

## Project Overview

I built this project to gain hands-on experience in airline digital fraud investigations. I wanted to understand how fraud analysts identify suspicious account activity, investigate unauthorized mileage redemptions, and distinguish fraud from normal customer behavior.

Using Splunk Enterprise, I imported a simulated airline loyalty dataset containing 36 events across five customer accounts. I investigated each case, reviewed the available evidence, classified the activity, and documented my recommended actions.

This is an independent learning project. All customer accounts, transactions and verification records are simulated. No United Airlines systems or real customer data were used.

## Tools and Skills

- Splunk Enterprise and Search Processing Language (SPL)
- Log analysis and event correlation
- Account takeover investigation
- Loyalty mileage redemption analysis
- Customer verification and fraud risk assessment
- Dashboard development and investigation reporting

## How I Investigated the Cases

I started by reviewing each customer's normal login location, device and account history. I then looked for changes in behavior, such as failed login attempts, unfamiliar devices, password resets, email changes and unusual mileage redemptions. I compared the passenger information and customer verification records before making a decision.

I also learned that a suspicious event does not always mean fraud. Customers travel, use different locations and book flights for other people. Reviewing the full account history helped me avoid incorrectly classifying legitimate activity as fraud.

## Investigation Results

| Case | Classification | Risk | Miles at risk | Recommended status |
| --- | --- | --- | ---: | --- |
| CASE-001 | Confirmed fraud | High | 85,000 | Remediation recommended |
| CASE-002 | False positive | Low | 0 | Close |
| CASE-003 | Suspected fraud | High | 65,000 | Pending verification |
| CASE-004 | False positive | Low | 0 | Close |
| CASE-005 | False positive | Low | 0 | Close |

### CASE-001: Account Takeover

I identified two failed logins followed by a successful login from an unfamiliar device in New York. The account email was changed, and 85,000 miles were redeemed for another passenger. The simulated customer verification record confirmed that the owner did not authorize the changes or booking. I classified the case as confirmed fraud and recommended securing the account, requesting booking cancellation and initiating mileage recovery.

### CASE-002: Normal Customer Activity

The login location, device and passenger information matched the account owner's established activity. The latest redemption was 18,000 miles. I found no significant signs of unauthorized access and recommended closing the case.

### CASE-003: Suspected Account Takeover

I found failed login attempts, a successful login from an unfamiliar device in Miami, a password reset and a redemption of 65,000 miles for another passenger. The owner had not yet been reached. I classified the case as suspected fraud and recommended further verification, temporary restrictions where appropriate and escalation.

### CASE-004: Verified Customer Travel

The customer logged in from Seattle instead of their usual location in Denver. However, the device was familiar, MFA was approved, and the simulated verification record confirmed the travel and booking. I classified the 22,000-mile redemption as legitimate activity.

### CASE-005: Established Passenger History

The customer redeemed 25,000 miles for another passenger. I reviewed the passenger history and found that the same passenger had been used on two previous bookings. The login location and device also matched normal activity. Based on the available evidence, I recommended closing the case as a false positive. Direct customer confirmation was not recorded.

## Splunk Dashboard

I built an interactive dashboard with seven panels:

1. Fraud Investigation Summary
2. Fraud Investigation Cases
3. Customer Login Activity
4. Customer Account Changes & Security Activity
5. Mileage Redemption Activity
6. Customer Verification & Account Review
7. Case Investigation Timeline

I added a Case ID dropdown that filters the six investigation panels. The summary panel remains independent so I can review all case outcomes at once.

### Final Fraud Investigation Summary

![Final fraud investigation summary](screeshotss/09_Final_Color_Coded_Summary.png)

### Filtered Investigation Timeline

![Filtered investigation timeline](screeshotss/08_Dashboard_Filtered_Timeline.png)
## Example SPL Search

This search allowed me to reconstruct the events of a single case in chronological order.

```spl
index=airline_fraud case_id="CASE-001"
| sort 0 _time
| table _time event_type home_city login_city device_id result origin destination passenger_id miles balance_after details
```

## Project Evidence

- [Simulated dataset](dataset/airline_fraud_events.csv)
- [Dataset ingestion](screenshots/01_Dataset_36_Events.png)
- [CASE-001 evidence](screenshots/02_Case_001_Confirmed_Fraud.png)
- [CASE-002 evidence](screenshots/03_Case_002_False_Positive.png)
- [CASE-003 evidence](screenshots/04_Case_003_Suspected_Fraud.png)
- [CASE-004 evidence](screenshots/05_Case_004_Verified_Travel.png)
- [CASE-005 evidence](screenshots/06_Case_005_Established_Passenger.png)
- [Case ID dropdown](screenshots/07_Case_ID_Dropdown.png)
- [One-page investigation report (PDF)](investigation-reports/Airline_Fraud_One_Page_Report.pdf)

## What I Learned

This project taught me how to review account activity, connect different events and make decisions based on evidence rather than assumptions. Across the five cases, I identified 85,000 miles in confirmed simulated fraud and another 65,000 miles in potential fraud exposure.

I learned the importance of customer verification, documenting findings and knowing when to escalate a case instead of closing it too early. I also gained experience using Splunk to organize investigation data and present my findings clearly.

## Project Limitations

The dashboard summary reflects manual decisions for these five cases, not an automated fraud detection system. The dataset contains a minor historical balance inconsistency, so mileage exposure is based on the relevant redemption amounts. All response actions are recommendations; no real accounts were restricted, bookings cancelled or miles recovered.
