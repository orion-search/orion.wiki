For reference, here are some tutorials aiding with the setting up of our environment.

# Back-end infrastructure

## Amazon EC2
* [Issuing an SSL Certificate with `certbot` on Amazon Linux AMI](https://community.letsencrypt.org/t/help-with-certbot-on-the-new-amazon-linux-2/49399/7): The following comment details the edits that need to be made on the `certbot-auto` script, for it to run correctly on Amazon Linux (a derivative of CentOS 7).  
  
  Then, follow [these commands](https://certbot.eff.org/lets-encrypt/centosrhel8-nginx) to setup the cron job for the certificate renewal.

