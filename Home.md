![](http://suse.github.io/Portus/assets/images/logo.png)

[Main site](http://suse.github.io/Portus) | [Issues](https://github.com/SUSE/Portus/issues)

# Topics covered by this wiki

## Installation

* [From packages](https://github.com/SUSE/Portus/wiki/Installation-from-packages)
* [Ready to be used appliance](https://github.com/SUSE/Portus/wiki/Ready-to-be-used-appliance)

## Development/playground environments

These deployment strategies are **not meant for production**.

* [Docker containers](https://github.com/SUSE/Portus/wiki/Docker-Compose-Environment) using Docker compose
* [Vagrant](https://github.com/SUSE/Portus/wiki/Vagrant-environment)
* [Bare metal](https://github.com/SUSE/Portus/wiki/Bare-metal-development-environment)

Other documents related with developing Portus:
* [How we test portus](https://github.com/SUSE/Portus/wiki/How-we-test-Portus)
* [Contribution guidelines](https://github.com/SUSE/Portus/blob/master/CONTRIBUTING.md)

## Deployment

**Must read document:** [how to configure Portus](https://github.com/SUSE/Portus/wiki/Configuring-Portus).

SUSE officially supports Portus deployments on SUSE Linux Enterprise made with Apache and [Phusion passenger](https://www.phusionpassenger.com/).
However there are alternatives deployment scenarios:
  * [NGinx](https://github.com/SUSE/Portus/wiki/An-NGinx-setup)
  * [Portus and Registry on the same FQDN](https://github.com/SUSE/Portus/wiki/Portus-and-Docker-registry-on-the-same-FQDN-using-sub-URI): how to have both the services on the same fully qualified domain name without having to put them on "strange" ports.

## The theory behind Portus

These documents illustrate several technical aspects of Portus. It's recommended to read them to have a better understanding of Portus and the Docker registry.

  * [How authentication works](https://github.com/SUSE/Portus/wiki/Authentication)
  * [Synchronizing the Registry and Portus](https://github.com/SUSE/Portus/wiki/Synchronizing-the-Registry-and-Portus)
  * [Teams, namespaces and users](https://github.com/SUSE/Portus/wiki/Teams,-Namespaces-and-users)
  * [Auditing and search features](https://github.com/SUSE/Portus/wiki/Additional-Features)
  * [LDAP support](https://github.com/SUSE/Portus/wiki/LDAP-support)

## Release process

  * [How we create new releases](https://github.com/SUSE/Portus/wiki/How-we-create-new-releases)
