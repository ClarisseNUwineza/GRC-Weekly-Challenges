
# The smart reminders launch.

Assessment, privacy, security, third-party risk, and product governance

# Decision: Go with conditions.

# Executive Assessment

Smart reminder is a legitimate healthcare use case. Its main goals are reducing missed appointments and improving continuity of patient care. However, Northwind's proposed implementation introduces significant privacy, regulatory, contractual, and reputational risks. The biggest problem is not the predictive technology itself. It is the amount and sensitivity of information being shared with Predict AI. The absence of a business associate agreement (BAA), the vendor's 24-month data retention period, and the possibility of using patient-level predictions for purposes unrelated to patient care ( marketing).

# My recommendation

Keep the January 15 launch target, but make it conditional on resolving critical privacy and security gaps. If the conditions cannot be met, postpone the launch instead of accepting uncontrolled exposure of electronic protected health information (ePHI). Below are the details supporting my recommendation above.

# 1. The data review

Predict AI should receive only the information necessary to calculate the likelihood of a missed appointment. This is in line with data minimization.

Three items taken into consideration: Data element, the decision and the reason behind it.

Patient name: REMOVE; Not required for prediction; use a pseudonymous patient identifier if records need to be matched.

Date of birth: REDUCE; Replace with an age band or age in years if predictive analysis demonstrates a genuine need.

Mobile number: REMOVE PredictAI does not send SMS messages; TextFlow already handles communications.

Appointment date and time: KEEP; Relevant to identifying scheduling patterns and predicting attendance. Consider reducing precision if exact time is unnecessary.

Clinic: REDUCE; Replace with a clinic code or relevant operational category to avoid disclosing identifiable clinic information.

Appointment type: REDUCE; Use broad appointment categories rather than specific sensitive descriptions such as HIV test results or pregnancy scans.

Free-text appointment notes: REMOVE; May contain highly sensitive clinical information, diagnoses, personal circumstances and unnecessary ePHI.

Patient identifier: ADD; Introduce a randomly generated, pseudonymous ID to match predictions to appointments without disclosing direct identifiers.

Pseudonymized data is not automatically de-identified under HIPAA. It may still be ePHI depending on how it is handled and whether re-identification is possible. Northwind must continue applying appropriate HIPAA safeguards. The data review should be documented and approved jointly by privacy, security, product, and the relevant clinical stakeholders. Northwind should also validate that each proposed variable improves prediction rather than assuming thatmore data produces a better model. HIPAA's minimum-necessary requirements and contractual restrictions should inform this assessment.

# 2. Top five risks

Below are the top five risks, their likelihood (L), impact (I), score (S), and rating (R)

PredictAI may expose or misuse patient ePHI due to the absence of a BAA and its 24-month data retention practices, resulting in HIPAA violations, regulatory penalties and reputational damage. L:4, I:5; S:20 and R: Critical

Sensitive patient information may be exposed through SMS notifications because the proposed message identifies the clinic and reveals the nature of the patient's medical appointment. L:4, I: 4; S: 16; R: High

Unauthorised access or disclosure of sensitive patient information may occur through PredictAI employees or subcontractors because access controls and international support arrangements have not been sufficiently verified. L:3, I:5; S: 15R: High

Northwind may breach clinic agreements and damage patient trust if PredictAI retains information for unrelated model training or Marketing repurposes patient-level predictions for commercial profiling. L:3, I: 5; S: 15; R: High

Inaccurate or biased predictions may result in inappropriate patient targeting or missed reminders because model accuracy, false-positive rates and performance across patient populations have not been validated. L:3, I: 4; S: 12R: High

The most critical exposure is the PredictAI relationship. PredictAI receives, processes and retains ePHI on Northwind's behalf, making it a business associate subcontractor under HIPAA. A BAA is therefore required before the data is disclosed. The absence of one is a launch blocker, not simply an outstanding administrative task. The SOC 2 Type I report is useful evidence of control design at a point in time, but it does not demonstrate that controls operated effectively over a period. Northwind needs additional evidence before relying on PredictAI's security assurances.

# 3. Launch conditions
I separated the requirements into non-negotiable launch blockers and improvements that can be completed after launch.

# A. The following must be true before 15 January 2027

1. Execute a BAA with PredictAI. It must cover permitted uses, safeguards, breach notification, subcontractors, incident cooperation and return or destruction of ePHI. Evidence of completion: Signed BAA reviewed by Legal and Privacy.

2. Resolve data retention and secondary use. Remove the 24-month model-improvement retention right. Prohibit use of Northwind or clinic data for general model training or unrelated purposes unless separately authorised and legally permitted. Evidence of completion: Amended contract and documented retention/deletion schedule.

3. Implement data minimisation. Remove patient names, mobile numbers and free-text notes. Use pseudonymous identifiers and reduced appointment categories. Evidence of completion: Approved data dictionary and tested export demonstrating removed fields.

4. Complete third-party security due diligence. Assess PredictAI's access controls, encryption, vulnerability management, incident response, backup, support access and subcontractor arrangements, including India-based support. Evidence of completion: Documented vendor risk assessment and supporting security evidence.

5. Complete privacy and model validation. Confirm the permitted purpose, clinic contractual alignment, patient transparency requirements, prediction accuracy, false-positive/negative rates and potential bias. Redesign SMS messages to avoid sensitive health information. Evidence of completion: Approved privacy assessment, model validation results and tested neutral SMS template.

# B. Can follow within 90 days after launch

1. Independent assurance and ongoing monitoring. Obtain a SOC 2 Type II report or equivalent independent evidence covering an appropriate operating period, and establish periodic vendor control reviews. Evidence of completion:Independent assurance report and vendor monitoring schedule.

2. Post-launch performance and fairness monitoring. Track prediction accuracy, patient complaints, opt-outs, delivery effectiveness and performance differences across relevant patient groups. Evidence of completion: 30-, 60- and 90-day performance and risk reports. The 90-day allowance is not permission to defer essential HIPAA compliance or security safeguards. A Type II report can follow, but sufficient security evidence and risk assessment must exist before launch.

# 4. Five questions for PredictAI

These questions are designed to obtain verifiable evidence rather than accept verbal assurances.

# 1. Data retention and model training

 Can you provide your current data retention and deletion policy, including documented evidence of how customer data is deleted from production systems, backups and development environments, and demonstrate how your platform prevents customer ePHI from being used to train shared models? Evidence requested: Data lifecycle policy, deletion procedure, sample deletion certificate and relevant contractual provisions.

# 2. Security controls and access management

Can you provide your latest independent security assessment and supporting evidence demonstrating how access to customer ePHI is restricted, monitored and reviewed, including privileged access, multi-factor authentication and employee access from India? Evidence requested: SOC 2 report, access-control policy, privileged-access review records and recent penetration-test executive summary.

# 3. Subcontractors and international access

Can you provide a complete list of subcontractors and support locations that can access or process Northwind's ePHI, together with the relevant contractual safeguards and evidence of their security assessments? Evidence requested: Subprocessor register, subcontractor agreements, security assessment summaries and data-flow diagram.

# 4. Incident management and breach notification

Can you provide your documented incident response plan and evidence from a recent incident-response exercise, including escalation procedures and your contractual notification timelines for suspected or confirmed ePHI breaches? Evidence requested: Incident response plan, tabletop exercise report and sample incident notification workflow.

# 5. Predictive model accuracy and fairness

Can you provide independent model validation results demonstrating prediction accuracy, false-positive and false-negative rates, performance across relevant patient populations, and evidence that sensitive appointment information is not used unnecessarily? Evidence requested: Model validation report, performance metrics, bias assessment and model documentation.

# 5. Note to the Head of Product

# Subject: Smart Reminders – GRC Launch Assessment

Decision: GO WITH CONDITIONS

Smart Reminders offers genuine value by potentially reducing missed appointments and improving patient engagement. However, the current implementation presents material privacy, security and contractual risks.

Before launch, Northwind must execute a BAA with PredictAI, eliminate unauthorised data retention and model-training rights, minimise the information shared, complete vendor security due diligence and validate model accuracy and fairness. We must also replace the proposed SMS with a neutral message that does not reveal sensitive medical information.

I recommend retaining the 15 January target, subject to these conditions being independently verified and signed off by Privacy, Security, Legal and Product.

# 6. Bonus: What's wrong with Marketing's "unreliable patients" idea?
There are potentially a number of issues with the marketing "unreliable patients" idea, I highlighted 3 below:

Ethical concerns: Missing appointments does not necessarily mean a patient is unreliable. There may be legitimate reasons, including financial difficulties, transportation challenges, disabilities, work commitments or family responsibilities.

Misuse of patient information: Information collected to improve appointment attendance should not automatically become a commercial profiling tool.

Purpose limitation and contractual concerns: Selling patient-level reliability reports could conflict with the clinics' contractual restrictions and HIPAA requirements. A new commercial purpose would require a separate legal and privacy assessment, not an assumption that the original permission covers it.












