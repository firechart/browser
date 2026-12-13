# ssl

The certificate of https in the container (`nginx/tls.conf`): `cert.crt`, the certificate in PEM followed by the intermediate certificates
of its chain, and `cert.key`, its private key. Never commit them: `.gitignore` keeps them out.
