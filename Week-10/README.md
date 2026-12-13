
# Company Name: Northwind

# Privacy Incident Management and HIPAA Breach Assessment

Assessment date: Monday, 7 December 2026
The evaluation is based on the HIPAA breach presumption, assess the four required factors, distinguish reportable breaches from exceptions, and ensure Northwind meets its contractual notification deadlines.
Recommended approach: Evidence-based breach assessment

# 1. Verdict on each incident

# Incident A:  Stolen laptop

Not reportable, subject to verification

 Reasoning: The laptop contained identifiable ePHI belonging to 2,300 Lakeside Clinic patients, so the sensitivity and volume of information create potentially severe consequences. However, full-disk encryption was enabled at the last device-management check-in, and the laptop was locked when stolen. Assuming the encryption meets applicable HHS standards and the encryption key was not compromised, the information qualifies as secured PHI under the HIPAA Breach Notification Rule. The remote wipe provides an additional safeguard, but the primary reason for treating this as non-reportable is the encryption safe harbor, subject to verification that encryption remained active and effective when the laptop was stolen.

Evidence required:

•	Device-management encryption status and last successful check-in.
•	Confirmation of encryption standard and key protection.
•	Device lock and authentication configuration.
•	Remote-wipe command and execution status.
•	Confirmation that no unencrypted copies existed elsewhere.

My conclusion is to close it as non-reportable only after documenting the encryption evidence and confirming that no other unsecured ePHI was exposed.

# Incident B: Spreadsheet sent to the wrong clinic

This requires more facts; it is presumed breach.

Reasoning: The spreadsheet contained identifiable patient information, including names, dates of birth, financial balances and procedure codes, making the information sensitive. The recipient was a manager at another Northwind customer, so although she was an authorised healthcare professional, she was not authorised to receive Lakeside Clinic's patient information. She opened the spreadsheet, meaning the information was actually accessed. Her written confirmation that she deleted it and retained no copy is mitigating evidence, but it does not automatically establish a low probability of compromise. Northwind must document the four-factor assessment before concluding that the incident is not reportable.

Evidence required:

•	Written deletion confirmation and recipient statement.
•	Confirmation that no copies, screenshots, downloads or onward disclosures occurred.
•	Recipient's confidentiality obligations.
•	Email delivery and access logs.
•	Confirmation of whether the recipient used the information for any purpose.

My conclusion is to treat it as a presumed breach pending documented risk assessment. Do not assume deletion alone removes the reporting obligation.

# Incident C: The ex-partner

This is a reportable breach

Reasoning: The support engineer accessed identifiable patient information, including address, telephone number and appointment history, without an identifiable support ticket or legitimate business requirement. The fact that the patient was his former partner creates a significant concern about personal motivation and deliberate misuse of access privileges. The record was opened six times over three weeks, demonstrating repeated access rather than an isolated accidental action. The workforce-member exception is unlikely to apply because the access appears to have been intentional and outside authorised job duties, and there is currently no evidence establishing a low probability of compromise.

My conclusion: Treat as a reportable breach, subject to Legal's final determination. Immediately preserve evidence, suspend inappropriate access, investigate the engineer's activity and notify the affected clinic.

# Incident D: Public report links

Reportable breach for 412 patients; further assessment required for remaining exposure

Reasoning: The new sharing feature exposed patient reports through publicly accessible links without authentication, creating an impermissible disclosure risk. The four links accessed from unknown external IP addresses covered 412 patients across two clinics, and two were accessed by search engine crawlers, creating a possibility that patient information was indexed, cached or made discoverable. The 13 links with no recorded external access provide mitigating evidence, but Northwind must verify the completeness of access logs and investigate whether search engines retained copies. Disabling the feature limits further exposure but does not reverse information already accessed.

My conclusion is to:

•	Treat the 412 patients associated with the four externally accessed links as a reportable breach, unless a documented four-factor assessment establishes a low probability of compromise.

•	Assess the remaining 728 patients separately. If reliable logs establish that none of the 13 links was accessed externally and there is no other evidence of acquisition, those patients may be classified as non-reportable.

•	Investigate crawler indexing and cached content, revoke existing links and preserve all relevant evidence.

Evidence required:

•	Complete application and web-server access logs.

•	IP addresses, timestamps and user-agent information.

•	Search engine indexing and caching records.

•	Copies of the affected reports and patient lists.

•	Evidence that all previously generated links have been invalidated.

•	Confirmation of whether any reports were downloaded or redistributed.

# 2. Who tells whom, and by when?

Northwind is the business associate, so its primary notification obligation is to inform the affected clinic. The clinic, as the covered entity, is responsible for notifying affected patients and making the applicable regulatory notifications.
The contractual five-business-day deadline is more restrictive than HIPAA's general 60-day outer limit for business associate notification. Northwind should follow the contractual deadline rather than wait for the HIPAA maximum.

# Notification timeline 

Incident	Northwind's obligation	Discovery date	Contractual deadline

A. A stolen laptop: No breach notification if encryption safe harbor is verified; document the incident and assessment.	3 Dec	Not applicable

B. The wrong clinic	Notify Lakeside Clinic of the suspected breach while completing the risk assessment.	4 Dec	11 Dec 2026

C. The ex-partner	Notify the affected clinic of the reportable breach.	7 Dec	14 Dec 2026

D. The public links	Notify both affected clinics of the reportable breach involving 412 patients.	5 Dec	11 Dec 2026

Deadlines calculated by excluding the discovery day and counting the next business day as day one.

# Who is responsible for subsequent notifications?

Notification	Responsible party	Deadline
Notify affected clinic	Northwind	Within 5 business days under the clinic contracts.
Notify affected patients	Relevant clinic	Without unreasonable delay and no later than 60 calendar days after discovery of the breach.
Notify HHS	Relevant clinic	If fewer than 500 individuals are affected, within 60 days after the end of the calendar year in which the breach was discovered.
Notify prominent media	Relevant clinic	If 500 or more residents of a state or jurisdiction are affected, without unreasonable delay and no later than 60 days after discovery.
Important GRC distinction:
•	Incident B requires prompt contractual notification to Lakeside even though its final reportability remains under assessment. Patient notification depends on the final breach determination.
•	Incident C requires notification to the affected clinic and, following the reportable-breach determination, patient notification.
•	Incident D requires notification to both affected clinics and patient notification for the confirmed reportable cohort.
•	Since D involves 412 patients in total, the 500-person threshold is not reached by either clinic. The clinics should nevertheless confirm their individual counts and assess their applicable HHS reporting obligations.
Northwind should also provide the clinics with the identities of affected individuals, available contact information, the circumstances of the incident and other information needed for their notifications.

# 3. Root cause and one recommended fix for each incident

Below are the incidents, their root cause and what I recommended to  fix them:

A. A stolen laptop: 	Patient data was exported and stored locally on a support engineer's laptop instead of remaining within a controlled support environment.	Implement secure virtual desktops or controlled remote access to patient data, preventing unnecessary local storage and downloads.

B. The Wrong clinic: 	Human error in email recipient selection, combined with insufficient controls over sending sensitive patient information externally.	Implement Data Loss Prevention (DLP) controls that detect ePHI and require recipient verification before external transmission.

C. The ex-partner	Excessive or poorly monitored privileged access, with no effective requirement to associate patient-record access with an authorised support ticket.	Enforce ticket-linked, just-in-time access and automated alerts for unusual patient-record access.

D. The public links	Insecure sharing functionality allowed unauthenticated access to sensitive patient reports through publicly accessible URLs.	Require authenticated, recipient-specific access with expiring links, access logging and immediate revocation capability.

My overall observation: These incidents demonstrate four different control weaknesses: endpoint data protection, secure information transmission, identity and access governance, and secure application design. Northwind should address the underlying control failures rather than treating each incident as an isolated event.

# 4. Clinic notice for Incident D

# CONFIDENTIAL INCIDENT NOTIFICATION

Dear Privacy Officer,

Northwind Health is notifying you of a potential breach involving patient reports from your clinic.
On 5 December 2026, we identified a vulnerability in our report-sharing feature that allowed anyone with a generated link to access reports without authentication. Four links covering 412 patients across two clinics were accessed from external IP addresses, including search engine crawlers. The reports contained patient information, and we are validating the precise data elements involved and the affected individuals.
We disabled the sharing feature on Saturday, are working to invalidate previously generated links and have preserved relevant access logs for investigation.
Please assist by reviewing the affected patient list once provided, preserving relevant records and identifying any additional concerns or suspected patient impact.
For questions or further coordination, please contact the Northwind Privacy Office through our established incident-response channel.
We will provide further updates as the investigation progresses.
Regards,
Northwind Health – Privacy & GRC Team
Approximately 130 words. The clinic name and contact details should be completed before sending.

# 5. Note to the CEO

# EXECUTIVE INCIDENT BRIEFING – 7 DECEMBER 2026

Three incidents require immediate clinic notification: B (suspected breach), C (unauthorised employee access) and D (public report links affecting 412 patients). Incident A is provisionally non-reportable, subject to encryption verification. B remains subject to the final HIPAA risk assessment; C and D should be treated as reportable.
I request your approval to prioritise immediate incident response resources, authorise contractual notifications within five business days, and support the necessary investigation and remediation. Legal and the Privacy Officer will oversee final breach determinations and regulatory obligations.

# 6. Bonus – Incident C: Testing the engineer's explanation

The engineer claims: "I was only checking her address was up to date for billing."

As a GRC professional, I would not accept or reject this explanation based solely on his statement. I would assess it against independent, verifiable evidence.

Evidence that would support his explanation: 

1.	Billing request: An approved billing ticket or documented request showing that the patient's address needed verification.
	
2.	Work assignment: Evidence that the engineer was assigned the relevant billing support activity.

3.	Access logs: Audit records showing that he accessed only the address field necessary to complete the task.

4.	Timing: Evidence that the access occurred during the assigned work period and corresponded to the billing request.
	
5.	Supervisor confirmation: Independent confirmation that the activity was authorised and consistent with the engineer's responsibilities.
    
Evidence that would undermine his explanation

1.	Repeated access: Six record accesses over three weeks, rather than a single access to complete an administrative task.
2.	
3.	Absence of a ticket: No documented business justification or approved support request.
4.	
5.	Unnecessary information: Access to appointment history when only an address update was supposedly required.
6.	
7.	Personal relationship: The patient's former-partner relationship creates a potential personal-interest conflict requiring further investigation.
8.	
9.	Unusual access patterns: Access outside working hours, searches for other personal information, downloads or activity inconsistent with normal support responsibilities.

My  recommendation:  Immediately preserve audit logs, emails, support records and relevant system evidence. Suspend the engineer's access pending investigation, following appropriate HR and Legal procedures.
Conduct an independent investigation and document the findings. Do not allow the employee to alter or delete relevant evidence.
Key principle: Access to patient information must be justified by a legitimate business purpose, not simply by an employee's ability to access the system.

# 7. What I found hardest

The most challenging part was distinguishing between an impermissible disclosure and a reportable HIPAA breach, particularly where information was accessed but subsequently deleted or where public links were created but not opened. I also found the distinction between Northwind's contractual notification obligations and the clinic's responsibility for notifying patients important. It reinforced the need to base breach decisions on documented evidence, the four-factor assessment and clearly assigned accountability rather than assumptions.



