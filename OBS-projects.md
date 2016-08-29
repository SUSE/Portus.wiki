We are using [OBS](https://build.opensuse.org) to build the RPMs for the different distributions. The containers team at SUSE usually works in the [Virtualization:containers](https://build.opensuse.org/project/show/Virtualization:containers) project, but for Portus we decided to work on three different subprojects:

- [Virtualization:containers:Portus](https://build.opensuse.org/project/show/Virtualization:containers:Portus), which contains an RPM with the latest commit on the `master` branch.
- [Virtualization:containers:Portus:2.0](https://build.opensuse.org/project/show/Virtualization:containers:Portus:2.0), containing the latest stable release (2.0).
- [Virtualization:containers:Portus:2.0-git](https://build.opensuse.org/project/show/Virtualization:containers:Portus:2.0-git), containing the latest commit on the stable branch (v2.0).

Note that the RPMs produced by these three different projects are the ones that will also be used in the [official Docker images](https://hub.docker.com/r/opensuse/portus/). You can find more information about these pages [here](https://github.com/openSUSE/docker-containers/tree/master/derived_images/portus).