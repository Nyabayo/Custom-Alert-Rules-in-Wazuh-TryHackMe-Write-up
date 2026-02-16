# Custom Alert Rules in Wazuh TryHackMe Write-up

This repository includes a comprehensive guide for creating custom alert rules in **Wazuh** based on the TryHackMe room:  
🔗 https://tryhackme.com/room/customalertrulesinwazuh

This write‑up walks through how Wazuh processes logs using decoders and triggers alerts based on pre‑defined rules. It also covers how to simulate attacks and build custom rules to enhance detection capabilities for real‑world environments.

## Task 1: Introduction
Wazuh is an open‑source security detection tool that uses an alert rule system to detect potential security threats from various log sources. The room focuses on creating **custom alert rules tailored to an organization’s specific needs**, extending Wazuh’s out‑of‑the‑box detection capabilities.

### Learning Objectives:
- Extract data from logs using Decoders.
- Trigger alerts using Rules.
- Add new rules to extend detection.
- Simulate real‑world attacks to test rule efficacy.

## Task 2: Decoders
Wazuh uses decoders with regular expressions (regex) to process logs and extract structured data. In this task, we explored how Sysmon logs are decoded and how extracted fields like `sysmon.commandLine` and `sysmon.image` are used later in rules.

## Task 3: Rules
Rules define conditions that trigger alerts when matched. This task highlights how to understand pre‑existing Sysmon rules and how they operate in Wazuh.

### Key Concepts:
- **if_group:** Triggers a rule when a decoder group matches.
- **field name:** The field extracted from logs to evaluate conditions.
- **description:** Human‑readable text explaining the rule’s purpose.

## Task 4: Rule Order
Rule order and prerequisites like `if_sid` determine how Wazuh evaluates correlated events. This section explains how parent/child rule relationships affect alert triggering.

## Task 5: Custom Rules
Here we build custom alert rules for **auditd logs** to capture file creation events in specific directories. The task covers:
- Building a base rule with `if_sid` linkage.
- Expanding detection with additional conditions.
- Handling false positives through exclusion rules.

## Task 6: Conclusion
Custom alert rules empower SOC teams to tailor Wazuh’s detection logic to unique threats and operational needs. Through testing and iteration, you can fine‑tune alerts for both noise reduction and improved threat visibility.
