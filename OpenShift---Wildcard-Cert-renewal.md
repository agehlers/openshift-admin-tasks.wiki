DOCU: https://docs.openshift.com/container-platform/3.6/install_config/redeploying_certificates.html

CHECK CERTS: Ansible Playbook: certificate_expiry easy-mode.yaml

PROCESS:

1.) Request new cert via iStore order

2.) Generate key and csr via openssl with 
```
openssl req -new -newkey rsa:2048 -nodes -out pathfinder_gov_bc_ca.csr -keyout pathfinder_gov_bc_ca.key -subj "/C=CA/ST=British Columbia/L=Victoria/O=Government of the Province of British Columbia/OU=Office of the Chief Information Officer/CN=*.pathfinder.gov.bc.ca"
```
3.) Send CSR to CITZ Identity Management Solutions, Keep key file in a save place.

4.) CITZ Identity Management Solutions will send SSL Cert

5.) Send wildcard cert (pathfinder.gov.bc.ca) and key file to ESIT

6.) Update cert:

master-config.yaml 
```
namedCertificates:
  - certFile: /etc/origin/master/named_certificates/pathfinder_gov_bc_ca.crt
    keyFile: /etc/origin/master/named_certificates/pathfinder_gov_bc_ca.key
```
and restart the controller-master and controller-api services on the masters

Manually update cert on router.

