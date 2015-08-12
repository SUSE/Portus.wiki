### Webhooks

The most basic way in which Portus synchronizes the contents of the Registry with its database is by listening the [notifications](https://github.com/docker/distribution/blob/master/docs/notifications.md) sent by the Registry itself. That is, on each push Portus will get a notification from the Docker registry with all the information about the event.

This is convenient because this way the database can be updated on real time, when images and tags are actually pushed to the registry. One downside of this approach is that the database might become inconsistent over time. This can happen for example in this situation:

- The user pushes a new tag for an image.
- The Docker registry sends a notification, by in that very moment Portus was unreachable.
- Portus is reachable again, but it has missed the notification, therefore this new tag is not added to the database.

To fix this situation and others, we make use of the Catalog API that is provided by the registry itself, since the version 2.1.0 of the Docker registry. This is explained in the following section.

### The Catalog API

To do