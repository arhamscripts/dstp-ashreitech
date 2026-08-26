# Client-Side Exposure of AshreiTech DSTP Applicant Result Data — Security & Privacy Analysis

## Overview

This repository documents a security and data-privacy analysis of applicant result data exposed through the publicly accessible client-side resources of the **AshreiTech DSTP** training program website.

During a review of the website's results implementation, applicant/result records were found to be embedded in resources delivered to the browser through the website's JavaScript.

The important security observation is not that the data was merely visible on a results page. Rather, the underlying applicant dataset was accessible from the **client-side resources themselves**, meaning that a visitor could retrieve and inspect the data without privileged backend access.

This repository focuses on the **security, privacy, and architectural implications** of that exposure.

> **Important:** This repository does not publish applicant names, CNIC numbers, application identifiers, or other personally identifiable information. The analysis presented here is aggregated and privacy-preserving.

---

## Scope

The analysis focuses on:

* Client-side data exposure
* Data confidentiality
* Personally identifiable information (PII)
* Frontend/backend security boundaries
* Applicant-result data
* Selection statistics
* Course and location distributions
* Test-score patterns
* Data minimization
* Secure web application architecture

The purpose is to demonstrate why sensitive applicant information should not be unnecessarily delivered to an unauthenticated browser.

---

# Security Observation

The website's result implementation exposed applicant information through publicly delivered client-side resources.

In a conventional web application, the browser receives JavaScript, HTML, CSS, images, and API responses required to render the interface.

Anything delivered to the browser should generally be considered **accessible to the user**.

Therefore:

```text
Server
   ↓
Public JavaScript / Client Resources
   ↓
Browser
   ↓
User can inspect the delivered data
```

If sensitive applicant records are embedded in those resources, the data is no longer protected by the server-side security boundary.

---

# Why Client-Side Exposure Matters

Client-side JavaScript should be treated as **publicly accessible code**.

A user can inspect:

* JavaScript bundles
* Network requests
* API responses
* Source maps
* Embedded JSON
* Static assets
* Browser storage
* Runtime application state

Consequently:

> **Sensitive information should not be sent to the client unless the client is authorized to receive it.**

Obfuscating the JavaScript does not provide meaningful confidentiality.

Likewise, hiding a dataset from the visible UI does not protect it if the dataset has already been delivered to the browser.

---

# Data Categories Observed

The exposed records contained fields associated with applicant and selection information, including categories such as:

* Applicant name
* CNIC
* Gender
* Course
* Training location
* Test score
* Interview score
* Selection status
* Application/reference information

Some of these fields constitute **personally identifiable information**, with CNIC being particularly sensitive.

This makes the issue more significant than simply exposing public course statistics.

---

# What Makes This a Confidentiality Concern?

Consider the difference between these two approaches.

### Safer public result

```text
Application ID: AF/2026/XXXXX
Name: Muhammad A.
Status: Selected
```

Only the minimum information necessary to communicate the result is displayed.

### Riskier implementation

```json
{
  "student_name": "...",
  "cnic": "...",
  "gender": "...",
  "course_title": "...",
  "score": "...",
  "interview_score": "...",
  "training_location": "...",
  "status": "..."
}
```

If the entire dataset is delivered to every browser, the application effectively provides every visitor with access to the complete dataset.

The visible UI may only display a small portion of it, but the browser still possesses the underlying information.

---

# Core Security Principle

A fundamental web-security principle is:

> **If sensitive data is sent to the client, assume the client can access it.**

Frontend visibility is not an access-control mechanism.

For example, the following does **not** provide confidentiality:

```javascript
const applicants = [
    {
        name: "...",
        cnic: "...",
        status: "Selected"
    }
];
```

Even if the application only displays one applicant at a time, the complete array is already present in the browser.

---

# Recommended Architecture

A more secure architecture would separate public result information from sensitive applicant information.

### Recommended flow

```text
                 ┌────────────────────┐
                 │      Database      │
                 │                    │
                 │ Applicant PII      │
                 │ Scores             │
                 │ Interview Data     │
                 │ Selection Status   │
                 └─────────┬──────────┘
                           │
                           ▼
                 ┌────────────────────┐
                 │ Backend / API      │
                 │                    │
                 │ Authentication     │
                 │ Authorization      │
                 │ Validation         │
                 │ Data Filtering     │
                 └─────────┬──────────┘
                           │
                           ▼
                 ┌────────────────────┐
                 │     Frontend       │
                 │                    │
                 │ Minimum required   │
                 │ result information │
                 └────────────────────┘
```

The backend should determine what information a particular user is authorized to receive.

---

# Recommended Security Controls

## 1. Data Minimization

Only return information required by the frontend.

Do not send unnecessary fields such as:

* CNIC
* Internal database IDs
* Private contact information
* Internal administrative fields
* Unnecessary scoring metadata

if they are not required by the public interface.

---

## 2. Server-Side Authorization

Sensitive records should be protected by server-side authorization.

Do not rely on:

```text
Hidden UI elements
JavaScript conditions
Frontend routing
Obfuscated variables
Client-side filtering
```

These mechanisms do not constitute access control.

---

## 3. API-Level Filtering

If an API is used, return only the fields required for the current operation.

For example:

```json
{
    "application_id": "AF/2026/XXXXX",
    "status": "Selected"
}
```

rather than returning the entire applicant object.

---

## 4. Mask Sensitive Identifiers

If an identifier must be displayed, consider masking it.

Example:

```text
42101-*******-7
```

instead of exposing the complete identifier.

---

## 5. Avoid Hardcoded Sensitive Data

Sensitive applicant records should not be embedded directly inside:

* JavaScript bundles
* Static JSON assets
* HTML source
* Public configuration files
* Public source maps

---

## 6. Review Production Builds

Before deployment, developers should inspect production bundles for accidentally exposed:

* PII
* API keys
* secrets
* credentials
* internal URLs
* database information
* private datasets
* debugging information

A production build should never be assumed to be private merely because users interact with it through a polished UI.

---

# Aggregate Dataset Analysis

The exposed result data was analyzed separately after removing personally identifiable information.

The resulting analysis contains only aggregate statistics.

## Dataset Summary

| Metric             |          Value |
| ------------------ | -------------: |
| Total Applicants   |      **1,146** |
| Selected           |        **800** |
| Waiting            |        **346** |
| Selection Rate     |     **69.81%** |
| Average Test Score | **27.11 / 30** |
| Median Test Score  |    **27 / 30** |
| Highest Score      |    **30 / 30** |
| Lowest Score       |    **10 / 30** |

---

# Course Distribution

| Course                         | Applicants | Selected | Selection Rate |
| ------------------------------ | ---------: | -------: | -------------: |
| Digital Marketing & E-Commerce |        272 |      160 |         58.82% |
| Cyber Security                 |        253 |      160 |         63.24% |
| Python for AI                  |        241 |      160 |         66.39% |
| Web & Mobile Development       |        205 |      160 |         78.05% |
| Oracle Financial / SCM         |        175 |      160 |         91.43% |
| **Total**                      |  **1,146** |  **800** |     **69.81%** |

### Observation

The data shows approximately **160 selected applicants per major course**.

This suggests that predefined course capacity may have influenced the selection process.

However, because the dataset does not contain an explicit seat-capacity or selection-policy field, this remains an **inference rather than a confirmed rule**.

---

# Location Distribution

| Location  | Applicants | Selected | Waiting | Selection Rate |
| --------- | ---------: | -------: | ------: | -------------: |
| Karachi   |        660 |      450 |     210 |         68.18% |
| Hyderabad |        245 |      175 |      70 |         71.43% |
| Sukkur    |        241 |      175 |      66 |         72.61% |

Karachi represents the largest applicant pool, accounting for approximately **58% of all applicants**.

The different selection rates across locations indicate that applicant competition was not uniform geographically.

---

# Test Score Analysis

The test consisted of 30 questions.

| Score | Applicants | Selected | Selection Rate |
| ----: | ---------: | -------: | -------------: |
|    10 |          1 |        0 |           0.0% |
|    11 |          3 |        1 |          33.3% |
|    12 |          1 |        1 |         100.0% |
|    17 |          2 |        1 |          50.0% |
|    20 |          6 |        3 |          50.0% |
|    21 |          9 |        1 |          11.1% |
|    22 |         15 |        5 |          33.3% |
|    23 |         30 |       19 |          63.3% |
|    24 |         33 |       24 |          72.7% |
|    25 |         89 |       52 |          58.4% |
|    26 |        160 |       76 |          47.5% |
|    27 |        226 |      124 |          54.9% |
|    28 |        293 |      221 |          75.4% |
|    29 |        173 |      168 |          97.1% |
|    30 |        105 |      104 |          99.0% |

The strongest pattern appears at the upper end of the distribution.

Applicants scoring **29–30** were selected at extremely high rates.

Applicants scoring **28** also had a substantially higher selection rate than the 26–27 range.

---

# Score Bands

| Score Band | General Observation                      |
| ---------- | ---------------------------------------- |
| 29–30      | Extremely strong selection probability   |
| 28         | Strong competitive position              |
| 27         | Competitive / highly dependent on cohort |
| 25–26      | High competition                         |
| ≤24        | Lower and less consistent selection      |

These are **observed statistical bands**, not official admission cutoffs.

---

# Interview Score Analysis

Only two interview scores were observed:

| Interview Score | Applicants | Selected | Selection Rate |
| --------------: | ---------: | -------: | -------------: |
|              70 |      1,114 |      778 |         69.84% |
|              60 |         32 |       22 |         68.75% |

The near-identical selection rates suggest that interview score had relatively little discriminatory power within the available dataset.

The test score appears to be a considerably stronger differentiating variable.

---

# Gender Distribution

| Gender | Applicants | Selected | Selection Rate |
| ------ | ---------: | -------: | -------------: |
| Male   |        798 |      553 |         69.30% |
| Female |        348 |      247 |         70.98% |

The overall selection rates are very similar.

The available data does not show a large difference in selection outcomes between the two groups.

---

# Key Findings

## Finding 1 — Client-side exposure is the primary security concern

The main issue is not that users could view a public results page.

The concern is that applicant-level information was made available through resources delivered directly to unauthenticated clients.

---

## Finding 2 — PII increases the severity of the issue

Exposing aggregate statistics such as:

```text
1,146 applicants
800 selected
```

is fundamentally different from exposing:

```text
Name
CNIC
Gender
Score
Location
Selection status
```

The latter creates a significantly greater privacy concern.

---

## Finding 3 — Frontend code should not be treated as a secure storage layer

JavaScript is executed on the user's machine.

Therefore:

```text
JavaScript ≠ Confidential Storage
```

If data must remain confidential, it should not be distributed to unauthorized clients.

---

## Finding 4 — Selection appears capacity-sensitive

The approximately 160 selected applicants per major course suggests that selection may have been constrained by course capacity.

However, the exact selection algorithm cannot be determined from the available dataset alone.

---

## Finding 5 — High test scores strongly correlate with selection

The strongest selection rates occur at:

* 29/30 → **97.1%**
* 30/30 → **99.0%**

The middle score range is substantially more competitive.

---

# Responsible Disclosure

This repository is intended as a **security and privacy awareness case study**.

The purpose is to demonstrate:

* How client-side data exposure occurs
* Why frontend resources are not confidential
* Why PII should not be unnecessarily delivered to browsers
* How data minimization can reduce exposure
* Why server-side authorization is important

It is **not intended to facilitate exploitation, harassment, or redistribution of applicant information**.

No attempt was made to compromise authentication, gain unauthorized administrative access, or modify the website.

The analysis was based on information that was publicly delivered to the client by the website.

---

# Privacy Protection

The public analysis intentionally excludes:

* Applicant names
* CNIC numbers
* Phone numbers
* Email addresses
* Application/reference numbers
* Addresses
* Individual applicant rankings
* Individual applicant results

Only aggregate statistics are presented.

If reproducing this analysis, researchers should sanitize the original dataset before publishing it.

---

# Important Distinction

This finding should not automatically be described as:

> "The website was hacked."

No server compromise or authentication bypass is required for this type of exposure.

The more accurate description is:

> **Sensitive applicant information was exposed through publicly accessible client-side resources.**

The underlying security problem is therefore primarily related to **data exposure, data minimization, and confidentiality boundaries**.

---

# Suggested Secure Implementation

A public results system could use a model such as:

```text
User
 │
 │ Application ID / Verification
 ▼
Backend
 │
 ├── Authenticate / Validate
 │
 ├── Authorize
 │
 ├── Query applicant record
 │
 └── Return minimum required fields
 │
 ▼
Frontend
 │
 └── Display result
```

Instead of:

```text
Database
 │
 ▼
Entire applicant dataset
 │
 ▼
Public JavaScript bundle
 │
 ▼
Every visitor
```

The second architecture unnecessarily moves the confidentiality boundary from the server to the browser.

---

# Recommended Security Checklist

Before deploying an applicant/results system, verify:

* [ ] No PII is hardcoded into JavaScript
* [ ] No sensitive JSON files are publicly accessible
* [ ] API endpoints enforce authorization
* [ ] API responses contain only required fields
* [ ] CNIC and other identifiers are masked where appropriate
* [ ] Production bundles have been reviewed
* [ ] Source maps do not expose sensitive application data
* [ ] Database credentials are never exposed client-side
* [ ] Public pages do not return complete datasets
* [ ] Rate limiting is applied where appropriate
* [ ] Access logs and monitoring are enabled
* [ ] Privacy requirements are reviewed before deployment

---

# Limitations

This analysis has several limitations.

### No official selection algorithm

The dataset does not explicitly document the organization's selection formula.

Therefore, conclusions about cutoffs or seat allocation are statistical observations rather than confirmed institutional rules.

### Missing fields

Some records contain missing values, including missing attempt dates.

### Dataset snapshot

The analysis represents the dataset available at the time of observation.

The website may subsequently have changed its implementation or data.

### No legal determination

This repository does not make a legal determination regarding applicable privacy or data-protection laws.

The discussion is focused on **technical confidentiality and security principles**.

---

# Conclusion

The central lesson from this case is simple:

> **Anything delivered to an unauthenticated browser should be considered accessible to that browser.**

A frontend application cannot provide confidentiality for data that it has already delivered to the client.

For systems handling applicant information, the preferred approach is:

```text
Minimize Data
      ↓
Protect at Backend
      ↓
Authorize Access
      ↓
Return Only Required Fields
      ↓
Display in Frontend
```

Sensitive applicant information should remain behind appropriate server-side access controls, while public interfaces should expose only the minimum information necessary for their intended purpose.

The aggregate analysis also demonstrates how publicly exposed datasets can reveal broader patterns about applicant distribution, selection rates, course competition, and score thresholds—even without publishing individual applicant information.

---

## Repository Purpose

This project is intended for:

* Cybersecurity education
* Web application security awareness
* Privacy engineering
* Secure frontend/backend architecture
* Data exposure analysis
* Responsible security research

It should **not** be used to identify, profile, contact, or redistribute information about individual applicants.

---

## Disclaimer

This repository documents observations from publicly accessible client-side resources and provides an educational analysis of the resulting data exposure.

The findings represent the state of the website and dataset at the time of analysis.

Any security assessment or responsible-disclosure process should be conducted through appropriate communication channels with the relevant website owner or organization.

---

## Topics

```text
cybersecurity
web-security
data-privacy
data-confidentiality
application-security
appsec
javascript
frontend-security
secure-development
responsible-disclosure
pii
data-exposure
```

---

## License

This repository contains an educational analysis.

No personally identifiable applicant data should be included in this repository.

If derived datasets are added in the future, they should be **fully anonymized or aggregated** before publication.
