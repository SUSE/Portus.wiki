## Teams

- Creating / deleting

### Team roles

## Namespaces

A `namespace` is simply a collection of repositories. Namespaces are the way in which Portus is able to manage repositories in a friendly and clear way. Each namespace belongs to a team. As we have seen in the [section about teams](https://github.com/SUSE/Portus/wiki/Teams,-Namespaces-and-users#teams), teams are the responsible for setting the push and pull permissions. Therefore, namespaces don't have to deal with permissions, they are just a tool for teams to aggregate repositories. Of course, each team can have multiple namespaces.

### Kinds of namespaces

Namespaces group repositories, but we have to have in mind that there are multiple types of namespaces. This is because besides team-owned namespaces, there are two more kinds of namespaces that are a bit special: the global namespace and personal namespaces. More clearly:

| Kind | Description | Permissions |
|------|-------------|-------------|
| Global | The one that belongs to the registry. | Only admin users can push. Everyone can pull. |
| Team | The ones that belong to a team. | Defined by the [team](https://github.com/SUSE/Portus/wiki/Teams,-Namespaces-and-users#team-roles). |
| Personal | Each user has its own namespace. | Only the user and administrators can push/pull |

The global namespace gets created when installing Portus, after a registry has been created (see more about this [here](https://github.com/SUSE/Portus/wiki/Installing-Portus#creating-the-registry)). The personal namespace gets created when the user signs up.

### UI (better title :P)

asdasdasd

## Adding more admin users

Only the admin user can add more administrators to the system. In order to do it, the admin has to click the "Admin" tab, and then click "Users" in one of the top containers. Then, the admin should be seeing something similar to this:

![Adding admin users](https://github.com/SUSE/Portus/blob/master/doc/adding-admins.png)

This page contains a list of all the users registered in the system. By toggling the switch under the "Admin" label, the admin can give admin permissions to different users.