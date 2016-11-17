# Installation & Configuration

Main steps:

1. Install kozinaki driver via pip
2. Change common settings in nova.conf
3. Add specific settings to nova.conf for one or all cloud providers

## Installing the driver

Install driver via pip:
```
$ pip install git+https://github.com/compunova/kozinaki.git#egg=kozinaki
```

## Configuration

### Common

In /etc/nova/nova.conf:
```
# Add kozinaki section
[kozinaki]
prefix=os
bridge=br818
bridge_interface=eth0.818
network_name=test
proxy_url=False
enabled_providers=AZURE

# Changes in Default section
[DEFAULT]
compute_driver=kozinaki.driver.KozinakiDriver
```

### AWS support

#### AWS console configuration:

1. Create new user in Services -> IAM -> USERS -> CREATE NEW USERs and get his access (access_key) and secret access key (secret_key)
2. Add permissions to new user Permissions -> Attach Policy:
    * AdministratorAccess
    * AmazonEC2FullAccess

#### In nova.conf

```
[kozinaki_AWS]
aws_access_key_id=<access_key>
aws_secret_access_key=<secret_key>
# Set default ec2-region as per region in http://docs.aws.amazon.com/general/latest/gr/rande.html#ec2_region
region=<region>
```

### Azure support

#### Azure portal configuration

1. Create new app in Azure portal `App reg`:
    * Name: OpenStackClient
    * Type: Web or API
    * url: https://any_url.com

2. Go to the newly created app's Settings -> Keys blade and get access key

3. Add permissions to new app:
    * Windows Azure Active Directory
    * Windows Azure Service Management API

4. Get the app tenant ID Azure Active Directory -> App registrations -> Endpoints -> OAuth 2.0 Authorization Endpoint (ID `c03fbc0f-ed1c-48d8-9c97-e6090ef58180` in url):

    https://login.windows.net/c03fbc0f-ed1c-48d8-9c97-e6090ef58180/oauth2/authorize

5. Upload certificate to Azure

    * Go to the Cassic portal at https://manage.windowsazure.com/
    * Left menu -> Settings
    * Select Upload in Management Certificates

#### In nova.conf

```
[kozinaki_AZURE]
subscription_id=<subscription_id>
key_file=<path_to_key_file>

# Azure app conf
app_client_id=<app_client_id>
app_secret=<app_secret>
app_tenant=<app_tenant>

# New VM default params
username=userlogin
password=pa$$w0rd
resource_group_name=openstack-virtual-machines
storage_account_name=quietbird2295
location=westeurope
os_disk_name=openstack-sample-osdisk
vnet_name=openstack-sample-vnet
subnet_name=openstack-sample-subnet
ip_config_name=openstack-sample-ip-config
nic_name=openstack-sample-nic
```