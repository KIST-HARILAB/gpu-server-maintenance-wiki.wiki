## Extract certificate

```bash
echo | openssl s_client -connect google.com:443 -servername google.com -showcerts
```

Grab the last entry (corresponds to the root CA) with the format `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` and paste it to a new file (e.g. cert.pem)

## Install certificate

[How do you add a certificate authority (CA) to Ubuntu? - Super User](https://superuser.com/questions/437330/how-do-you-add-a-certificate-authority-ca-to-ubuntu)

### For CLI commands (e.g. apt, wget, curl)

Copy your certificate in PEM format (the format that has `----BEGIN CERTIFICATE----` in it) into `/usr/local/share/ca-certificates` and name it with a `.crt` file extension.

Then run `sudo update-ca-certificates`. The certificate should show up under `/etc/ssl/certs`.

### For browsers

Browsers usually have their own sets of trusted CAs. Follow the instructions in the above reference link.

## Remove certificate

To remove a certificate that you added to your system's trusted CA certificates, follow these steps:

1. **Delete the Certificate**: First, you need to remove the certificate file you added. Use the following command:
    `sudo rm /usr/local/share/ca-certificates/your-certificate.crt`
    Replace `your-certificate.crt` with the actual filename you used.

2. **Update CA Certificates**: After deleting the certificate file, you need to update the CA certificates again to apply the changes:
    `sudo update-ca-certificates --fresh`
    The `--fresh` option removes all existing certificates and reprocesses the ones still present in the directory.

After completing these steps, the certificate will be removed from your system's trusted CA certificates.

## Environment path

If an error still occurs while running a program using a library like _wandb_, add the following lines to the _~/.bashrc_ file.

```
export SSL_CERT_DIR="/etc/ssl/certs"
export REQUESTS_CA_BUNDLE="/etc/ssl/certs/ca-certificates.crt"
```