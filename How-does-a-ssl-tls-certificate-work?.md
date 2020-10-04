# Certificate Authority 

- It is 3rd party organization with 3 main objectives:
    - Issuing certificates.
    - Confirming the identity of the certificate owner.
    - Providing proof that certificate is valid.
- A CA needs to be trusted to be accepted into a root store.
- A root store is basically a database of trusted CAs.

# Kinds of certificate to buy

- Domain validated
    - The certificate just verifies the domain name, and nothing else. You probably need this one.
- Organization validated
    - The certificate requires the validation and manual verification of the organization behind the certificate.
- Extended validated
    - The certificate requires an exhaustive verification of the business.

# How do certificates actually get validated ?

- When a CA issues the root certificate, they sign the certificate with their root certificate pre-installed in the root store.
- This certificate is most of the times it is an intermediary certificate signed with a root certificate.
- If the root certificate is compromised, it's easier to revoke an intermediate certificate, since the root certificates are installed on each device. 

## Validation process (commonly known as chain of trust)

- Your browser connects to a site via HTTPS and downloads the certificate.
- The certificate is not the root certificate.
- Your browser downloads the certificate that was used to sign the certificate on the site.
- But this certificate is still not the root certificate. 
- Your browser once more looks up the certificate that signed this intermediate certificate and it finally gets the root certificate.
- If the last certificate is not the root certificate, and there are no more certificates to download, the chain is untrusted.

> Source: https://howhttps.works/certificate-authorities/