# Threat Model v0: Thusanang Microlending

## 1. System of Interest

The system being modelled is the loan-origination process, from receiving an application and supporting documents through affordability assessment and recording the application outcome.

## 2. Assets

- **Customer identity and contact information:** Details used to identify and communicate with applicants.
- **Application and supporting records:** Application information, identity documents, employment and income records, bank statements, expenditure, existing financial obligations and credit information. Some bank-statement descriptions may also reveal Special Personal Information.
- **Affordability assessment information:** Financial information, assessment criteria and methods, calculations and application outcomes used to assess an application.
- **User identities and access credentials:** Accounts and credentials used by applicants, staff and authorised administrators.
- **Application history and reporting records:** Records showing what information was received, how an application was assessed, who made changes and what information supports regulatory reporting.
- **Loan-origination service:** The service used to receive, access and process applications and their supporting records.

## 3. Actors

- **Applicants:** Individuals submitting applications. Some may provide false information about their own income, employment or financial circumstances.
- **Impersonators and organised fraud groups:** Individuals or groups using stolen or false identities, or submitting related or duplicate applications across different locations.
- **Staff:** Employees involved in receiving, capturing or assessing applications. Mistakes, misuse of access or collusion may introduce risks.
- **Privileged administrators:** Personnel responsible for authorised administration and access management. Their accounts or privileges may be misused or compromised.
- **External attackers:** Individuals attempting to access customer information, compromise accounts, change records or disrupt services.
- **External organisations:** Operators that process information on Thusanang's instructions, and independent external parties such as credit bureaux that may have their own responsibilities when handling information. Their specific involvement and arrangements must be established.

## 4. Entry Points

- **Digital application channels:** Where applicants submit or access application information, including supporting documents.
- **Branch-assisted intake and paper-to-digital document handling:** Where staff receive, capture, scan, transfer or handle paper and digital application documents using staff devices or workstations.
- **User authentication and access:** Where applicants, staff and privileged administrators gain access to information and services.
- **Application record capture, amendment and retrieval:** Where application information and assessment records are created, changed, accessed or retrieved.
- **External information exchanges:** Where customer or application information is shared with or received from external organisations.

## 5. Three Most Material Risks

### Risk 1: Compromise or Improper Handling of Customer Information

**Potential actors:** External attackers; staff or administrators through mistakes, misuse or compromised accounts; personnel at external organisations handling customer information.

**Entry points:** Digital application channels; branch-assisted intake and paper-to-digital document handling; user authentication and access; application record capture, amendment and retrieval; external information exchanges.

**Assets affected:** Customer identity and contact information; Application and supporting records; Affordability assessment information; User identities and access credentials.

**Risk scenario:** An unauthorised person may obtain customer information through stolen credentials, access beyond their role, poor handling of paper or digital documents, or unsafe handling by an external organisation. A compromised account with access to many application records could expose information belonging to several customers. Information may also be kept longer than permitted, used for a purpose that is not allowed, or transferred to a third party in another country without the required POPIA safeguards. An Operator that delays reporting a suspected information compromise could also delay Thusanang's response.

**Potential impact:** Identity theft, financial fraud, loss of customer privacy, exposure of information that may include Special Personal Information, damage to customer trust and POPIA-related consequences, including breach-notification duties.

### Risk 2: Fraudulent Applications or Manipulation of Affordability Assessments

**Potential actors:** Applicants providing false financial information; impersonators and organised fraud groups; staff or administrators through misuse or collusion; external attackers using compromised accounts.

**Entry points:** Digital application channels; branch-assisted intake and paper-to-digital document handling; user authentication and access; application record capture, amendment and retrieval; external information exchanges.

**Assets affected:** Application and supporting records; Affordability assessment information; User identities and access credentials; Application history and reporting records.

**Risk scenario:** An applicant may provide false or altered information about income, employment or existing financial obligations to influence an affordability assessment. Impersonators or organised groups may use stolen or false identities to submit related or duplicate applications across different locations. Staff or attackers using compromised accounts may also change application information, alter affordability assessment criteria or misuse an authorised exception process. Where duties are not properly separated, the same person may be able to capture information and improperly influence its assessment. Incorrect or manipulated information received through an external exchange could also affect an assessment.

**Potential impact:** Incorrect affordability assessments, fraudulent lending, unfair outcomes for customers, financial loss and failure to meet applicable credit-assessment obligations.

### Risk 3: Incomplete, Altered or Unavailable Records Affecting Regulatory Reporting

**Potential actors or sources:** Staff mistakes or omissions; malicious or colluding users; privileged administrators; external attackers, including those carrying out ransomware or destructive attacks; external organisations and technology or service failures.

**Entry points:** Digital application channels; branch-assisted intake and paper-to-digital document handling; user authentication and access; application record capture, amendment and retrieval; external information exchanges.

**Assets affected:** Application and supporting records; Affordability assessment information; Application history and reporting records; Loan-origination service.

**Risk scenario:** Paper records may be transferred into the digital process incompletely or incorrectly, leaving missing information or conflicting records. Staff errors or deliberate interference may also result in the history showing who submitted or changed application information being altered or deleted. This is different from changing the application information itself: it may remove the evidence needed to establish what happened. Ransomware, destructive attacks, external service failures or other technology problems may also make application and assessment records unavailable when they are needed.

**Potential impact:** Incomplete or inaccurate regulatory reporting, inability to show how affordability assessments were performed, difficulty responding to regulatory requests and delays in processing applications.