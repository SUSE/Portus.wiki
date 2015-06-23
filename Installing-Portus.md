## The Appliance

Explain what we do in the appliance

## Portus over https, Distribution with tls enabled

To do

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

To do