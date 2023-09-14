* Cryptography: "lock and key" mechanism that protects data through disguise

* Cryptographers: Folks who create digitals locks and keys

* Plain text: Something you can read

* Ciphertext: Disguised and scrambled

* Encrypt: The process of disguising

* Cipher: Method which disguises text

* Decrypt: Removes disguise

* Algorithm: Step-by-step procedure for calculations

* Key: A piece of information that determines the functional output of a cryptographic algorithm or cipher

* Hash function: An algorithm that takes an arbitrary black of data and returns a fixed-size bit string (not reversible)

* Message digest: Result of a hash function

* CIA plus NR: Confidentiality(using cryptography to keep data private), integrity(crypto to ensure that data has not been altered), authentication(verify that user is who they claim to be), non-repudiation(ensure that user performed activity)

* Two types of encryption: in transit and at rest

* Two methods of encryptions: symmetric(secret) and asymmetric(public)

* Symmetric: One secret key applied to a message to change the content in a particular way. Can be as simple as shifting each letter by a number of places in the alphabet. If sender and recipient know the secret key, they can encrypt and decrypt messages

* Asymmetric: Public key. Key pairs one being private(key that only the key owner knows) and public(one key made available to anyone). Any message  encrypted by a public key can only be decrypted by the matching private key. Any message encrypted by the private key can only be decrypted by the matching public key.

* Asymmetric is more secure than symmetric. It is slower and requires more processing.

* Data in transit: uses asymmetric to start communication and then ends up sharing a symmetric key to use going forward during session. Common uses TLS(transport layer security) and SSG(secure shell)

* A common issue with asymmetric keys is that they are stored in a directory where they are looked up

* Digital certificates: Identifies a user or a server. Contains information like organization name, organization that issued the certificate, subject's e-mail address and country, and subject's public key

* Digital certificate is vouching for public key