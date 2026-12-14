# Ansible + OpenSCAP Linux Hardening

A learning lab: harden an Ubuntu server with Ansible, then verify a setting with OpenSCAP.

## What it does
- Removes Telnet, NFS server and rpcbind
- Sets safe permissions on /etc/passwd
- Enables the UFW firewall and allows SSH
- Disables SSH password login
- Checks the SSH password setting with a custom OpenSCAP rule

## Files
| File | Purpose |
|---|---|
| inventory.ini | Machines Ansible manages |
| harden_system.yml | Hardening playbook |
| lab-rules.xml | XCCDF rule and profile |
| lab-oval.xml | OVAL test |

## Run
Warning: this disables SSH password login. Make sure key login works first.

    ansible-playbook -i inventory.ini harden_system.yml
    sudo oscap xccdf eval --profile xccdf_com.example_profile_lab --report report.html lab-rules.xml

## Limitations
This is a practice rule set, not a full CIS benchmark.

## Author
[Farhad Ali Zahid on LinkedIn](https://www.linkedin.com/in/farhad-ali-zahid-99a846446)
