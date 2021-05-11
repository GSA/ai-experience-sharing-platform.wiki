# Annually

* Ensure users for each Organization are valid - AIS team sends a list of existing, active users in the system for an Organization to the Organization Manager. The Organization Manager is responsible for notifying the AIS of invalid accounts. Sometimes, separation lists are available, and a separation list communicates staff that are no longer valid.
* Review and updates the information security architecture [at least annually] to reflect updates in the enterprise architecture. [AIS LATO PL-8 Part b](https://docs.google.com/document/d/11A2qgMz6qn11dd_NIR0tPoDkF0AYSJDD/edit#) (login required 🔐)
* Review and update AIS' [Privacy Impact Assessment]() TODO in coordination with GSA's Privacy Office. Ensure any new form fields that collect PII have been considered (login required 🔐)
* The AI Platform PMO reviews the list of auditable application events at least annually during the SSP review process.   If the log 
criteria needs to change, the PMO will communicate that information to the development vendor to implement any modifications.
* Update the contingency plan and PMO have completed contingency training.
* Test backups

# Quarterly

*  Operating system and web application vulnerability assessment results are provided to the ISSO monthly, and are tracked by the TP ISSO in the TP POA&M, which is submitted at least quarterly to the GSA OCISO. [RA-5 Part e](https://docs.google.com/document/d/11A2qgMz6qn11dd_NIR0tPoDkF0AYSJDD/edit#) 🔒 
* The AI Platform PMO reviews the content on the public pages on a quarterly basis and removes information that is incorrect or outdated (such as a broken link). If any information is discovered that has been inappropriately posted, the AI Platform PMO will immediately remove the information.

# Monthly

* Review all system warnings and notifications, including, but not limited to: Cloud.gov, New Relic.
  * [Record review results](https://docs.google.com/spreadsheets/d/1hNQaHrlarZOhh9n1uafvMFnJr5I1mH4Cy7fGGwgarMw/edit#gid=0). (login required 🔐)
* [ ] Review Google Analytics web traffic and usage

# Weekly

* [ ] Update Data Portfolio [program statistics]() reports
* [ ] Review New Relic reports
* [ ] Review CodeQL reports
* [ ] Respond to ISSO-initiated ongoing Nessus and NetSparker scans in the [AIS Scan Review Log](https://drive.google.com/drive/folders/14fJPTfqNOU39aXsz_uCUggfyqtoiVcpA) 🔒 

# Daily

# Event Based
* [ ] PMO member leaves - Rotate secrets 
* [ ] New developer joins - Subscribe to ai-experience-sharing-platform github repo's notifications.
* [ ] New developer joins - Edit monitoring repo to receive downtime alerts. https://github.com/GSA/ai-experience-sharing-upptime/blob/master/.upptimerc.yml
* [ ] Dependabot alert - Review alert, create a story to track, fix alert within 14 days.
