# Wazuh Manager Installation (Ubuntu)

## Step 1: Add Wazuh GPG Key
```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH \
| sudo gpg --dearmor -o /usr/share/keyrings/wazuh-archive-keyring.gpg


#Install Wazuh (All in one)
curl -sO https://packages.wazuh.com/4.12/wazuh-install.sh
sudo bash wazuh-install.sh -a -i

