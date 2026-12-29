# Bellevue Chamber mail policy

Public mail-security resources for bellevuechamber.org, served by GitHub Pages at mta-sts.bellevuechamber.org.

- [MTA-STS policy](https://mta-sts.bellevuechamber.org/.well-known/mta-sts.txt)
- [BIMI Common Mark Certificate](https://mta-sts.bellevuechamber.org/bimi/bellevuechamber-cmc-2026.pem)
- [Issuer-approved BIMI logo](https://assets-002.noviams.com/novi-file-uploads/bellevue/bellevuechamber-approved.svg)

The CMC was issued by GlobalSign for Bellevue Chamber of Commerce and bellevuechamber.org on December 23, 2026, and expires January 24, 2028. The PEM contains the entity certificate, intermediate certificate, and root certificate in that order. It is public certificate material and contains no private key.

The certificate file was normalized to remove a UTF-8 byte-order mark before publication. Its chain was verified with OpenSSL, and the embedded logo exactly matched the issuer-approved SVG.

The MTA-STS policy is maintained separately from the BIMI certificate. Publishing the certificate does not alter the MTA-STS policy.
