**Pentest process**


![[Pasted image 20261020110523.png]]

| **Stage**                     | **Description**                                                                                                                                                                                                                                                                            |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `1. Pre-Engagement`           | The first step is to create all the necessary documents in the pre-engagement phase, discuss the assessment objectives, and clarify any questions.                                                                                                                                         |
| `2. Information Gathering`    | Once the pre-engagement activities are complete, we investigate the company's existing website we have been assigned to assess. We identify the technologies in use and learn how the web application functions.                                                                           |
| `3. Vulnerability Assessment` | With this information, we can look for known vulnerabilities and investigate questionable features that may allow for unintended actions.                                                                                                                                                  |
| `4. Exploitation`             | Once we have found potential vulnerabilities, we prepare our exploit code, tools, and environment and test the webserver for these potential vulnerabilities.                                                                                                                              |
| `5. Post-Exploitation`        | Once we have successfully exploited the target, we jump into information gathering and examine the webserver from the inside. If we find sensitive information during this stage, we try to escalate our privileges (depending on the system and configurations).                          |
| `6. Lateral Movement`         | If other servers and hosts in the internal network are in scope, we then try to move through the network and access other hosts and servers using the information we have gathered.                                                                                                        |
| `7. Proof-of-Concept`         | We create a proof-of-concept that proves that these vulnerabilities exist and potentially even automate the individual steps that trigger these vulnerabilities.                                                                                                                           |
| `8. Post-Engagement`          | Finally, the documentation is completed and presented to our client as a formal report deliverable. Afterward, we may hold a report walkthrough meeting to clarify anything about our testing or results and provide any needed support to personnel tasked with remediating our findings. |

The entire **pre-engagement** process consists of three essential components:

1. Scoping questionnaire
2. Pre-engagement meeting
3. Kick-off meeting

Before any of these can be discussed in detail, a `Non-Disclosure Agreement` (`NDA`) must be signed by all parties. There are several types of NDAs:

| **Type**           | **Description**                                                                                                                                                                                         |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Unilateral NDA`   | This type of NDA obligates only one party to maintain confidentiality and allows the other party to share the information received with third parties.                                                  |
| `Bilateral NDA`    | In this type, both parties are obligated to keep the resulting and acquired information confidential. This is the most common type of NDA that protects the work of penetration testers.                |
| `Multilateral NDA` | Multilateral NDA is a commitment to confidentiality by more than two parties. If we conduct a penetration test for a cooperative network, all parties responsible and involved must sign this document. |
t is essential to know `who in the company is permitted`

|   |   |   |
|---|---|---|
|Chief Executive Officer (CEO)|Chief Technical Officer (CTO)|Chief Information Security Officer (CISO)|
|Chief Security Officer (CSO)|Chief Risk Officer (CRO)|Chief Information Officer (CIO)|
|VP of Internal Audit|Audit Manager|VP or Director of IT/Information Security|

| **Document**                                                         | **Timing for Creation**                             |
| -------------------------------------------------------------------- | --------------------------------------------------- |
| `1. Non-Disclosure Agreement` (`NDA`)                                | `After` Initial Contact                             |
| `2. Scoping Questionnaire`                                           | `Before` the Pre-Engagement Meeting                 |
| `3. Scoping Document`                                                | `During` the Pre-Engagement Meeting                 |
| `4. Penetration Testing Proposal` (`Contract/Scope of Work` (`SoW`)) | `During` the Pre-engagement Meeting                 |
| `5. Rules of Engagement` (`RoE`)                                     | `Before` the Kick-Off Meeting                       |
| `6. Contractors Agreement` (Physical Assessments)                    | `Before` the Kick-Off Meeting                       |
| `7. Reports`                                                         | `During` and `after` the conducted Penetration Test |
Note: Our client may provide a separate scoping document listing in-scope IP addresses/ranges/URLs and any necessary credentials but this information should also be documented as an appendix in the RoE document.

**Important Note:**

These documents should be reviewed and adapted by a lawyer after they have been prepared.

## Scoping Questionnaire

After initial contact is made with the client, we typically send them a `Scoping Questionnaire` to better understand the services they are seeking. This scoping questionnaire should clearly explain our services and may typically ask them to choose one or more from the following list:

|                                                                                                                                                   |     |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| How many expected live hosts?                                                                                                                     |     |
| How many IPs/CIDR ranges in scope?                                                                                                                |     |
| How many Domains/Subdomains are in scope?                                                                                                         |     |
| How many wireless SSIDs in scope?                                                                                                                 |     |
| How many web/mobile applications? If testing is authenticated, how many roles (standard user, admin, etc.)?                                       |     |
| For a phishing assessment, how many users will be targeted? Will the client provide a list, or we will be required to gather this list via OSINT? |     |
| If the client is requesting a Physical Assessment, how many locations? If multiple sites are in-scope, are they geographically dispersed?         |     |
| What is the objective of the Red Team Assessment? Are any activities (such as phishing or physical security attacks) out of scope?                |     |
| Is a separate Active Directory Security Assessment desired?                                                                                       |     |
| Will network testing be conducted from an anonymous user on the network or a standard domain user?                                                |     |
| Do we need to bypass Network Access Control (NAC)?                                                                                                |     |
Finally, we will want to ask about information disclosure and evasiveness (if applicable to the assessment type):

- Is the Penetration Test black box (no information provided), grey box (only IP address/CIDR ranges/URLs provided), white box (detailed information provided)
- Would they like us to test from a non-evasive, hybrid-evasive (start quiet and gradually become "louder" to assess at what level the client's security personnel detect our activities), or fully evasive.

[[Meeting]]

## Information gathering 

All the steps we take to exploit the vulnerabilities are based on the information we enumerate about our targets. This phase can be considered the cornerstone of any penetration test. We can obtain the necessary information relevant to us in many different ways. However, we can divide them into the following categories:

- Open-Source Intelligence (OSINT)
- Infrastructure Enumeration
- Service Enumeration
- Host Enumeration
- Pillaging 

## Vulnerability Assessment

examine and analyze the information gathered during the information gathering phase. The vulnerability assessment phase is an analytical process based on the findings.

| **Analysis Type** | **Description**                                                                                                                                                                                                                                                                                                                                                         |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Descriptive`     | Descriptive analysis is essential in any data analysis. On the one hand, it describes a data set based on individual characteristics. It helps to detect possible errors in data collection or outliers in the data set.                                                                                                                                                |
| `Diagnostic`      | Diagnostic analysis clarifies conditions' causes, effects, and interactions. Doing so provides insights that are obtained through correlations and interpretation. We must take a backward-looking view, similar to descriptive analysis, with the subtle difference that we try to find reasons for events and developments.                                           |
| `Predictive`      | By evaluating historical and current data, predictive analysis creates a predictive model for future probabilities. Based on the results of descriptive and diagnostic analyses, this method of data analysis makes it possible to identify trends, detect deviations from expected values at an early stage, and predict future occurrences as accurately as possible. |
| `Prescriptive`    | Prescriptive analytics aims to narrow down what actions to take to eliminate or prevent a future problem or trigger a specific activity or process.                                                                                                                                                                                                                     |
## Vulnerability Research and Analysis

`Information Gathering` and `Vulnerability Research` can be considered a part of descriptive analysis. This is where we identify the individual network or system components we are investigating. In `Vulnerability Research`, we look for known vulnerabilities, exploits, and security holes that have already been discovered and reported. Therefore, if we have identified a version of a service or application through information gathering and found a [Common Vulnerabilities and Exposures (CVE)](https://www.cve.org/ResourcesSupport/FAQs), it is very likely that this vulnerability is still present.


We can find vulnerability disclosures for each component using many different sources. These include, but are not limited to:

	 CVEdetails 
	 Exploit DB 
	 Vulners 
	 Packet storm security 
	 NIST 

## Assessment of Possible Attack Vectors

`Vulnerability Assessment` also includes the actual testing, which is part of `Predictive Analysis`. In doing so, we analyze historical information and combine it with the current information that we have been able to find out. Whether we have received specific evasion level requirements from our client, we test the services and applications found `locally` or `on the target system`. If we have to test covertly and avoid alerts, we should mirror the target system locally as precisely as possible. This means we use the information obtained during our information gathering phase to replicate the target system and then look for vulnerabilities in the locally deployed system.

## Exploitation 

## Prioritization of Possible Attacks

Once we have found one or two vulnerabilities during the `Vulnerability Assessment` stage that we can apply to our target network/system, we can prioritize those attacks. Which of those attacks we prioritize higher than the others depends on the following factors:

- Probability of Success
- Complexity
- Probability of Damage

First, we need to assess the `probability of successfully` executing a particular attack against the target. [CVSS Scoring](https://nvd.nist.gov/vuln-metrics/cvss) can help us here, using the [NVD calculator](https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator) better to calculate the specific attacks and their probability of success.

## Post-Exploitation 

[[Post-Exploitation]]

## Lateral Movement 

test what an attacker could do within the entire network. After all, the main goal is not only to successfully exploit a publicly available system but also to get sensitive data or find all ways that an attacker could render the network unusable. One of the most common examples is [ransomware](https://www.csoonline.com/article/3236183/what-is-ransomware-how-it-works-and-how-to-remove-it.html). If a system in the corporate network is infected with ransomware, it can spread across the entire network. It locks down all the systems using various encryption methods, making them unusable for the whole company until a decryption key is entered.

run through several phases:

1. Pivoting
2. Evasive Testing
3. Information Gathering
4. Vulnerability Assessment
5. (Privilege) Exploitation
6. Post-Exploitation

## Prove-of-concept 

`Proof of Concept` (`PoC`) or `Proof of Principle` is a project management term. In project management, it serves as proof that a project is feasible in principle. The criteria for this can lie in technical or business factors. Therefore, it is the basis for further work, in our case, the necessary steps to secure the corporate network by confirming the discovered vulnerabilities. In other words, it serves as a decision-making basis for the further course of action. At the same time, it enables risks to be identified and minimized.

## Post-Engagement 

| Activity                         | Main concept                                                                                        |
| -------------------------------- | --------------------------------------------------------------------------------------------------- |
| **1. Cleanup**                   | Remove tools, scripts, accounts, and temporary changes made during testing.                         |
| **2. Documentation & Reporting** | Document vulnerabilities, evidence, impacts, and recommendations in a report.                       |
| **3. Report Review Meeting**     | Discuss findings with the client and answer their questions.                                        |
| **4. Deliverable Acceptance**    | Incorporate client feedback and deliver the final report.                                           |
| **5. Post-Remediation Testing**  | Retest vulnerabilities to verify whether the client's fixes worked.                                 |
| **6. Close Out**                 | Secure or delete testing data as required, finalize the project, and complete administrative tasks. |

## Practice 

## Practicing Steps

Think about the skills you have gained and what interests you the most from them. From there, we can pick out a few more modules to increase our knowledge, machines to practice on, and Pro Labs or Endgames to really put ourselves to the test. The numbers below are a good starting example:

- 2x Modules
- 3x Retired Machines
- 5x Active Machines
- 1x Pro Lab / Endgame

| **Step** | **Task**                                              |
| -------- | ----------------------------------------------------- |
| 1.       | Read the module                                       |
| 2.       | Practice the exercises                                |
| 3.       | Complete the module                                   |
| 4.       | Start the module exercises from scratch               |
| 5.       | While solving the exercises again, take notes         |
| 6.       | Create technical documentation based on the notes     |
| 7.       | Create non-technical documentation based on the notes |

The order in which we can proceed to practice with the retired machines looks something like this:

| **Step** | **Task**                                                                                                              |
| -------- | --------------------------------------------------------------------------------------------------------------------- |
| 1.       | Get the user flag on your own                                                                                         |
| 2.       | Get the root flag on your own                                                                                         |
| 3.       | Write your technical documentation                                                                                    |
| 4.       | Write your non-technical documentation                                                                                |
| 5.       | Compare your notes with the official write-up (or a community write-up if you don't have a VIP subscription)          |
| 6.       | Create a list of information you have missed                                                                          |
| 7.       | Watch [Ippsec's](https://www.youtube.com/channel/UCa6eh7gCkpPo5XXUDfygQQA) walkthrough and compare it with your notes |
| 8.       | Expand your notes and documentation by adding the missed parts                                                        |