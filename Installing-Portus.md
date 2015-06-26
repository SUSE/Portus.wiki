## The Appliance

### Import/Download

In order to make it easier to test Portus, we have created an appliance which you can start in an [openStack](https://www.openstack.org/) cloud or locally with the virtualization solution that you like.

In order to start it in an [openStack](https://www.openstack.org/) cloud, you can import the [1.0.0 image](http://download.opensuse.org/repositories/Virtualization:/containers:/Portus:/Release:/1.0.0/images/PortusAppliance.x86_64.qcow2).

If you want to start this appliance locally, download the [1.0.0 image appliance](http://download.opensuse.org/repositories/Virtualization:/containers:/Portus:/Release:/1.0.0/images/PortusAppliance.x86_64.qcow2). It is on qcow2 format. You can use this format with [qemu-kvm](http://wiki.qemu.org/KVM) or you can convert this format to any that you need by using [qemu-img convert](http://linux.die.net/man/1/qemu-img).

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

To do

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
The result of the previous example is that both `a` and `b` are false.

Right now, we only have one configurable value: `gravatar`. This value takes a boolean and decides whether Portus should fetch the user's profile picture from [Gravatar](https://en.gravatar.com/) or not. It defaults to true.

## Creating the first admin user

As explained [here](https://github.com/SUSE/Portus/wiki/Teams,-Namespaces-and-users#adding-more-admin-users), an admin user can upgrade users to be administrators. But, how do we create the very first admin user? When you first install Portus, you don't have any user in the database. If this is the case, when you go to the "Sign up" page, you will find the following situation:

![Creating the Admin](https://github.com/SUSE/Portus/blob/master/doc/creating-admin.png)

That is, the "Sign up" form is telling you that the user to be created will be an admin. Therefore, in order to create the first admin user, you just have to proceed as usual and fill the "Sign up" form for this user. After doing this, the "Sign up" form will not be able to create administrators, but only regular users.