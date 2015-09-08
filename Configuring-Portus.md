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

## Override specific configuration options

Besides the `config-local.yml` file, specific configuration options can be tweaked through environment variables. These environment variables follow a naming convention. Let's imagine the following configuration:

```yaml
feature:
  enabled: true
  value: "val"
```

In this case, the environment variables that can be used are `PORTUS_FEATURE_ENABLED` and `PORTUS_FEATURE_VALUE`. Therefore, the name of the environment variables always start with `PORTUS` and then they follow the name of the keys.

## List of configuration options

To do

### Gravatar support

To do

### LDAP support

To do

### Creating the first admin user

As explained [here](https://github.com/SUSE/Portus/wiki/Teams,-Namespaces-and-users#adding-more-admin-users), an admin user can upgrade users to be administrators. But, how do we create the very first admin user? When you first install Portus, you don't have any user in the database. If this is the case, when you go to the "Sign up" page, you will find the following situation:

![Creating the Admin](https://github.com/SUSE/Portus/blob/master/doc/creating-admin.png)

That is, the "Sign up" form is telling you that the user to be created will be an admin. Therefore, in order to create the first admin user, you just have to proceed as usual and fill the "Sign up" form for this user. After doing this, the "Sign up" form will not be able to create administrators, but only regular users.