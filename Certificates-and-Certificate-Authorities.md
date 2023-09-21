* A digital certificate provides confidentiality which contains the public key for encryption. It also contains authentication which is signed by the Trusted Certificate Authority

* Certificate Authority(CA): service that creates and issues certificates

* CA provides a private/public key pair

* Client has a copy of the CA public key in Trusted CA List

* Server has it's Certificate Signed by CA's Private Key

* Client knows that Server Certificate is valid by checking the signature with CA Pub Key

* CA goes back and forth between web whether happy or not

* Process: client hello, server key,

* Certificate Revocation List (CRL): The Certificate Authority (CA) publishes a list with the certificates it has revoked. Clients check that website to verify that the cert is still valid. Must parse the full list (can be 1000’s) to see if the certificate is revoked. Clear text so can be edited

* Online Certificate Status Protocol (OCSP) Clients poll a web service for the specific (single) certificate. More efficient than CRL

* PKI: Public Key Infrastructure