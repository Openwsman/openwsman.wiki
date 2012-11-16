# Using https/SSL with openwsmand

In order to have openwsmand accept secure connections, one has to

1. Enable <tt>ssl_port</tt> in <tt>openwsman.conf</tt>. The officially assigned port number is 5986.
2. Provide a server certificate and enter it into <tt>openwsman.conf</tt>. Point <tt>ssl_cert_file</tt> to the public part and <tt>ssl_key_file</tt> to the private part.
3. Run <tt>openwsmand</tt> with the <tt>-S</tt> option

## Creating a self-signed certificate

Openwsman provides a <tt>owsmangencert.sh</tt> script in <tt>/etc/openwsman</tt>.

>    # /etc/openwsman/owsmangencert.sh

it will not overwrite an existing certificate. Run it as

>   # /etc/openwsman/owsmangencert.sh --force

to allow overwriting an existing certificate.

Be sure to enter a correct 2 letter country code. E.g. 'UK' is wrong, use 'GB' instead.
