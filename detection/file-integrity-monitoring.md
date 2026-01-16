# File Integrity Monitoring Detection

## Detection Scenario
- Create, modify, or delete a file in the monitored directory
- Wazuh agent detects the change
- Event forwarded to Wazuh Manager
- Alert generated and logged

## Alert Type
- File added
- File modified
- File deleted
