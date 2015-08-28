> Are you looking for a quick way to play with Portus? Checkout [this page](https://github.com/SUSE/Portus/wiki/The-development-environment#docker).

## The Appliance

### Import/Download

In order to make it easier to test Portus, we have created an appliance which you can start in an [openStack](https://www.openstack.org/) cloud or locally with the virtualization solution that you like.

In order to start it in an [openStack](https://www.openstack.org/) cloud, you can import the [1.0.1 image](http://download.opensuse.org/repositories/Virtualization:/containers:/Portus:/Release:/1.0.1/images/PortusAppliance.x86_64.qcow2).

If you want to start this appliance locally, download the [1.0.1 image appliance](http://download.opensuse.org/repositories/Virtualization:/containers:/Portus:/Release:/1.0.1/images/PortusAppliance.x86_64.qcow2), which is on a qcow2 format. You can use this format with [qemu-kvm](http://wiki.qemu.org/KVM) or you can convert this format to any that you need by using [qemu-img convert](http://linux.die.net/man/1/qemu-img).

If you want to play with the development image, you can get it from [here](http://download.opensuse.org/repositories/Virtualization:/containers:/Portus/images/PortusAppliance.x86_64.qcow2). Feel free to contribute to the appliance by [branching it](https://build.opensuse.org/package/branch_dialog/Virtualization:containers:Portus/PortusAppliance) on the [openSUSE Build Service](http://build.opensuse.org).

### Firstboot

This appliance has a firstboot configuration for root password and hostname. This will appear on your console, so make sure to look into that. 

Until you have finished the first boot configuration, no network will be available, thus you won't be able to ssh into your appliance.

Make sure that the hostname you choose is resolvable (if it is a test hostname, add it to your /etc/hosts).

![hostname configuration](https://github.com/SUSE/Portus/blob/master/doc/portus1stboot.png)

![root password setup](https://github.com/SUSE/Portus/blob/master/doc/portus1stboot_2.png)

### Connect                
                     
You can connect now to your appliance on http://_hostname_ (being _hostname_ the one you've configured in firstboot) and follow the instructions you'll find there.                                                             

If you want to connect with ssh, you can only do that with a keypair, which, if you are running it in an openstack cloud, you would have configured when launching the instance. If you are not running it on a cloud, you most probably won't have had your ssh keypair injected, and you can only connect by using the console with the password you had set up at firstboot.

## Portus over https, Distribution with tls enabled

For security reasons you should use an encrypted channel. This means securing portus over https and docker distribution with tls.

Ideally you would have a key, a certificate and a certificate authority. If you don't, you can create your own by running:

```bash
gensslcert -C "$HOSTNAME" -o "SUSE Linux GmbH" -u "SUSE Portus example" -n "$HOSTNAME" -e kontakt-de@novell.com -c DE -l Nuremberg -s Bayern
```

This will create a self signed certificate, which, even though is not useful for authenticating, it is for encrypting.

### Portus over https

#### Apache with SSL

First of all you need to configure `apache2` to use HTTPS. Adapt the `/etc/apache2/vhosts/ssl.template` file to your host configuration. Make sure you have your key at `/etc/apache2/ssl.key/` and the server certificate and the ca certificate at `/etc/apache2/ssl.crt/`.

Then you have to enable SSL on your apache2 configuration. In order to do that, make sure that the `/etc/apache2/listen.conf` file is set to listen to the 443 port and enable the module with `a2enmod ssl`.

#### Comunication between Portus and registry with SSL

Once you have apache2 SSL configuration enabled, you need to make sure that the user running apache2 can access the key. This is needed in order to use the same certificate for Portus.

After that, edit the `config/secrets.yml` file and set the path to the key at the `encryption_private_key_path` variable. With this, Portus can now encrypt the messages.

The next step is to make the registry be able to verify those messages. In order to do that, edit the `/etc/registry/config.yml` file to use the `rootcertbundle`, and also to use HTTPS Something like:

```yaml
auth:
  token:
    realm: https://__HOSTNAME__/v2/token
    service: __HOSTNAME__:5000
    issuer: __HOSTNAME__
    rootcertbundle: /etc/registry/ssl.crt/portus.crt
```

And finally, add the `CA.crt` to the system by copying the `/etc/apache2/ssl.crt/$HOSTNAME-ca.crt` into `/etc/pki/trust/anchors/_ and running _update-ca-certificates` (assuming you are running on SUSE).

### Distribution with TLS for communicating with Docker client

The second part of securing your installation is to set up distribution to use TLS for communicating with the Docker client. In order to do that, edit the `/etc/registry/config.yml` file and add something like:

```yaml
http:
  addr: :5000
  tls:
    certificate: /etc/registry/ssl.crt/portus.crt
    key: /srv/Portus/config/server.key
```

This sets the Registry to use TLS over HTTP on port 5000. Make sure the cert and key files are those set up for apache2 (for simplicity we use only one certificate).

The last and final step is to add the `CA.crt` file to the clients machine. Just like we did in the previous section, and if you are running the client on a different machine, import the `CA.crt` to the system by copying the `/etc/apache2/ssl.crt/$HOSTNAME-ca.crt` into `/etc/pki/trust/anchors/` and running `update-ca-certificates` (assuming you are running on SUSE).

It may seem a little tedious but it is the way to make sure your installation is secured. If you don't want to do the setup, just download [the appliance](https://github.com/SUSE/Portus/wiki/Installing-Portus#the-appliance), where we have set up all of that for you.

## Creating the Registry

To do.

## The config.yml file

Before starting this application, you may want to configure some values that are evaluated during the initialization process of Portus. All these values are specified in the `config/config.yml` file. This file contains the default values for each setting. In order to change these settings, you should create the `config/config-local.yml` file and write your own values there. Note that if you have your own `config-local.yml` file, then the definitive values will be the result of a merge of both config files, where the settings of `config-local.yml` take precedence. For example, imagine the following situation:
```yml
# In config.yml
settings:
  a: true
  b: false

# In config-local.yml
settings:
  a: false
```
The result of the previous example is that both `a` and `b` are false. These are the configurable values, with their default values:

```yml
settings:
  # This value takes a boolean and decides whether Portus should fetch the
  # user's profile picture from Gravatar (https://en.gravatar.com/) or not.
  gravatar: true

# NOTE: WIP
ldap:
  enabled: false
  hostname: "ldap_hostname"
  port: 389
```

## Creating the first admin user

As explained [here](https://github.com/SUSE/Portus/wiki/Teams,-Namespaces-and-users#adding-more-admin-users), an admin user can upgrade users to be administrators. But, how do we create the very first admin user? When you first install Portus, you don't have any user in the database. If this is the case, when you go to the "Sign up" page, you will find the following situation:

![Creating the Admin](https://github.com/SUSE/Portus/blob/master/doc/creating-admin.png)

That is, the "Sign up" form is telling you that the user to be created will be an admin. Therefore, in order to create the first admin user, you just have to proceed as usual and fill the "Sign up" form for this user. After doing this, the "Sign up" form will not be able to create administrators, but only regular users.