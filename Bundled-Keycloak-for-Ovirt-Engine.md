# Overview

***
*This site is under construction. Please treat it as ALPHA version. Any comments & reviews are welcomed!*
***

This repository contains a set of [ovirt-engine setup plugins](https://www.ovirt.org/develop/developer-guide/engine/engine-setup.html) that allow to install and setup [Keycloak overlay](https://www.keycloak.org/docs/latest/server_installation/#installing-the-software) package as internal Single-Sign-On (SSO) provider for Ovirt Engine, thus deprecating Ovirt Engine's [AAA](https://www.ovirt.org/documentation/administration_guide/index.html#chap-Users_and_Roles). In addition, Ovirt Provider OVN  and Grafana(Monitoring Portal) are being reconfigured to use Keycloak SSO as well.

# Usage scenarios and current limitations

## Fresh (default) installation of Ovirt 4.5.1 and above.

For fresh installation internally bundled Keycloak becomes the default SSO provider. However, if system administrator decides otherwise it is possible to fall back to legacy AAA configuration by rejecting Keycloak during `engine-setup` run. 

## Reconfiguration from Ovirt 4.5.1 and above

In case when system administrator originally disabled internal Keycloak for Ovirt >= 4.5.1 and later decides to make a switch it is possible to do so. The trade off is that any existing AAA configuration will have to be migrated to Keycloak manually. 
In order to activate internal Keycloak please see the [activation procedure](#Internal-Keycloak-activation-procedure)


## Upgrade from existing Ovirt Engine installations (Ovirt <= 4.5.0)

When upgrading the existing Ovirt installations(to Ovirt >= 4.5.1), due to backward compatibility, Ovirt AAA configuration is the preferred solution. There will be no Keycloak related questions during engine-setup execution. System administrators can decide, whether to migrate manually as documented [here](https://www.ovirt.org/documentation/administration_guide/index.html#Configuring_Red_Hat_SSO), or keep using their existing setup. At current time there are no automatic migration from AAA JDBC or AAA LDAP to internally bundled Keycloak. 
In order to activate internal Keycloak please see the [activation procedure](#Internal-Keycloak-activation-procedure)

## Internal Keycloak activation procedure

In case system administrator decides to enable internally bundled Keycloak SSO there are the following steps needed:
1. Backup existing setup (full backup & restore exercise is highly recommended) 
2. Enable internally bundled Keycloak. Please note that any existing user base setup needs to be migrated manually. Please see Keycloak documentation how to setup various user backends (todo: links)
```
engine-setup --otopi-environment="OVESETUP_KEYCLOAK_CONFIG/adminPassword=str:CHANGE_ME OVESETUP_KEYCLOAK_CORE/enable=bool:True OVESETUP_KEYCLOAK_DB/newDatabase=bool:True" `
```
3. To test the setup please login to AdministratorPanel using the admin username: `admin@ovirt` and provided password. For REST API access the full username with profile must be provided: `admin@ovirt@internalsso`. In order to login to Keycloak Administration Console please use `admin` and provided password (from the above).


 


