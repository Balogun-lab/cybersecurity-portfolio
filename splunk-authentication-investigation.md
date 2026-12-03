Objective : Use SIEM searches to identify repeated failed logins and investigate potentially suspicious authentication activity.



Lab environment and tools:
Windows 11 host running Splunk Enterprise

Windows 10 virtual machine

Windows Security event logs

CSV event data imported into Splunk



Investigation steps:
Generated and reviewed Windows authentication events.

Identified Event ID 4625 for failed logons.

Identified Event ID 4624 for successful logons.

Reviewed logon types and authentication details.

Created Splunk searches to count failed logons.

Grouped failed logons by host.

Used a threshold of five failed attempts to identify activity for investigation.

Reviewed suspicious usernames, timestamps, and source information.



Evidence or screenshots



Findings:
Observed failed logon events and successful logon events.

Practiced identifying repeated authentication failures.

Investigated activity involving test usernames such as fakeuser and windoo.

Learned that repeated failures followed by a success can be suspicious but do not automatically prove compromise.

Recognized that repeated CSV uploads may create duplicate records and affect event counts.



conclusion : Authentication monitoring can help detect suspicious login patterns. Analysts should correlate timestamps, source IPs, usernames, logon types, and successful logons before concluding that an account was compromised.



Skill demonstrated:Splunk, Windows Event IDs 4624 and 4625, authentication monitoring, SPL, alert logic, event correlation.


