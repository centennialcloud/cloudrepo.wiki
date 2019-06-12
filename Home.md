# Documentation

### Requirements:  

                   VM Image    – Lin Ubuntu 16.04
                               – Lin Ubuntu 18.04

                   VM Size     – 1CPU (Small)
                               – 1CPU (Medium)
                               – 1CPU (Large)

                   VM Disk     – 10GB (Small)
                               – 20GB (Medium)
                               – 40GB (Large)

### Tools:

                0S              –     Linux
                Platform        –     Terraform
                Cloud Provider  –     Azure
                Terminal        –     Bash, Powershell
                
                
#### Azure account needed for implementation

#### Get Started:
 1.Open VS Code, create a directory say "cloudrepo", Create a files say az-variables.tf,    main.tf and script.sh.
 
 2.Created terraform file main.tf will accomadate resource group, virtual machine, virtual network with a subnet and disk storage.
 
 3.Created script.sh will help to setup a linux environment and to insatll node, dotnet, brew and git packages, and then to attach disk and to mount it.
 
 4.Created az-variables.tf can be used to define variables and assign values to them, output.tf is used to output the  public ipaddress of the virtual machine.

 ### az-variables.tf:
   
```
  variable "vm-size" {
  type = "map"

  default = {
    "B1" = "Standard_B1s"
    "B2" = "Standard_B2s"
    "B3" = "Standard_B4ms"
  }
}

variable "vm-size-str" {
  type    = "string"
  default = "B1"
}

variable "vm-image" {
  type = "map"

  default = {
    "16" = "16.04-LTS"
    "18" = "18.04-LTS"
  }
}

variable "vm-image-str" {
  type    = "string"
  default = "16"
}

variable "disk-size" {
  type = "map"

  default = {
    "small"  = "10"
    "medium" = "20"
    "large"  = "40"
  }
}

variable "disk-size-str" {
  type    = "string"
  default = "small"
}

# Resource group name - Change later
variable "resource-group-name" {
  type    = "string"
  default = "myresourcegroup"
}

variable "location-name" {
  type    = "string"
  default = "southcentralus"
}

variable "admin-username" {
  type    = "string"
  default = "testadmin"
}

variable "admin-password" {
  type    = "string"
  default = "Password1234!"
}
```

### main.tf:
```
provider "azurerm" {
  version = "=1.28.0"
}

resource "azurerm_resource_group" "main" {
  name     = "${var.resource-group-name}"
  location = "${var.location-name}"
}

# Create VNet
resource "azurerm_virtual_network" "main" {
  name                = "${var.vm-name}-vnet"
  address_space       = ["10.0.0.0/24"]
  location            = "${azurerm_resource_group.main.location}"
  resource_group_name = "${azurerm_resource_group.main.name}"
}

#Create Subnet
resource "azurerm_subnet" "internal" {
  name                 = "internal"
  resource_group_name  = "${azurerm_resource_group.main.name}"
  virtual_network_name = "${azurerm_virtual_network.main.name}"
  address_prefix       = "10.0.0.0/24"
}

# Create NIC
resource "azurerm_network_interface" "main" {
  name                = "${var.vm-name}-nic"
  location            = "${azurerm_resource_group.main.location}"
  resource_group_name = "${azurerm_resource_group.main.name}"

  ip_configuration {
    name                          = "testconfiguration1"
    subnet_id                     = "${azurerm_subnet.internal.id}"
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = "${azurerm_public_ip.main.id}"
  }
}

resource "azurerm_public_ip" "main" {
  name                = "acceptanceTestPublicIp1"
  location            = "${azurerm_resource_group.main.location}"
  resource_group_name = "${azurerm_resource_group.main.name}"
  allocation_method   = "Static"
}

# Create virtual machine
resource "azurerm_virtual_machine" "main" {
  name                  = "${var.vm-name}"
  location              = "${azurerm_resource_group.main.location}"
  resource_group_name   = "${azurerm_resource_group.main.name}"
  network_interface_ids = ["${azurerm_network_interface.main.id}"]
  vm_size               = "${var.vm-size[var.vm-size-str]}"

  storage_image_reference {
    publisher = "Canonical"
    offer     = "UbuntuServer"
    sku       = "${var.vm-image[var.vm-image-str]}"
    version   = "latest"
  }

  os_profile {
    computer_name  = "hostname"
    admin_username = "${var.admin-username}"
    admin_password = "${var.admin-password}"
  }

  os_profile_linux_config {
    disable_password_authentication = false
  }

  storage_os_disk {
    name              = "${var.vm-name}-os-disk"
    caching           = "ReadWrite"
    create_option     = "FromImage"
    managed_disk_type = "Standard_LRS"
  }

  storage_data_disk {
    name              = "${var.vm-name}-disk"
    caching           = "ReadWrite"
    managed_disk_type = "Standard_LRS"
    create_option     = "Empty"
    lun               = "10"
    caching           = "ReadWrite"
    disk_size_gb      = "${var.disk-size[var.disk-size-str]}"
  }

  provisioner "file" {
    connection {
      type     = "ssh"
      user     = "${var.admin-username}"
      password = "${var.admin-password}"
    }

    source      = "./scripts/ubuntu${var.vm-image-str}.sh"
    destination = "script.sh"
  }

  provisioner "remote-exec" {
    connection {
      type     = "ssh"
      user     = "${var.admin-username}"
      password = "${var.admin-password}"
    }

    inline = [
      "chmod 777 ./script.sh",
      "./script.sh",
    ]
  }
}
```
### Script file:
 Note: The following script provide 16.04 version of Ubuntu image, for 18.04 version add 18.04 in place of 16.04 with additional line of code "sudo add-apt-repository universe" after "sudo dpkg -i packages-microsoft-prod.deb" in the following script and create a new script.
```
#!/bin/bash

## script automates the process of setting up a new virutal machine

## update apt
echo "updating apt"
wget -q https://packages.microsoft.com/config/ubuntu/16.04/packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt update
sudo apt upgrade -y
sudo apt install -y build-essential curl file git apt-transport-https
sudo apt install -y dotnet-sdk-2.2
echo "apt update completed"

## Mount Disk
echo "mounting disk"
sudo mkfs -t ext4 /dev/sdc
sudo mkdir /media/diskholder
sudo mount /dev/sdc /media/diskholder/
echo "disk mounted"

## set up brew - installation instructions from https://docs.brew.sh/Homebrew-on-Linux
echo "brew install started"
echo "" | sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"
test -d ~/.linuxbrew && eval $(~/.linuxbrew/bin/brew shellenv)
test -d /home/linuxbrew/.linuxbrew && eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)
test -r ~/.bash_profile && echo "eval \$($(brew --prefix)/bin/brew shellenv)" >>~/.bash_profile
echo "eval \$($(brew --prefix)/bin/brew shellenv)" >>~/.profile
echo "brew install complete"

## install tools
echo "tooling started"
brew install gcc git node
echo "tooling complete"

## exit script
echo "installation complete"
```
### output.tf
```
output "public_ip_address" {
  description = "The actual ip address allocated for the resource."
  value       = "${azurerm_public_ip.main.ip_address}"
}
```
5.Once you have all the files do terraform init and terraform plan, this will help you to initialize the terraform and look for any errors.

6.If you notice no errors and files to add do terraform apply, this should create resource group with VM and disk. Check the files by using ssh username@ipaddress in to virtual machine. You can able to see versions of packages and disk got mounted.

7.To host a web application based on node and dotnet create a file to create app service on azure, to do so create appservice.tf, az-variables.tf and output.tf.

Note: The below script used to set up application environment in linux, the windows environment doesn't support application runtime like node and dotnet.

### appservice.tf
```
provider "azurerm" {
  version = "=1.28.0"
}

resource "azurerm_resource_group" "main" {
  name     = "${var.resource-group-name}"
  location = "${var.location-name}"
}
resource "azurerm_app_service_plan" "main" {
  name                = "${var.asp-name}"
  location            = "${azurerm_resource_group.main.location}"
  resource_group_name = "${azurerm_resource_group.main.name}"
  kind                = "Linux"
  reserved            = true

  sku {
    tier = "Standard"
    size = "S1"
  }
}

resource "azurerm_app_service" "main" {
  name                = "${var.as-name}"
  location            = "${azurerm_resource_group.main.location}"
  resource_group_name = "${azurerm_resource_group.main.name}"
  app_service_plan_id = "${azurerm_app_service_plan.main.id}"

  site_config {
    linux_fx_version         = "${var.application-setting[var.application-setting-str]}"
    remote_debugging_enabled = true
    remote_debugging_version = "VS2015"
  }

}

```
### az-variables.tf

```
# Resource group name - Change later
variable "resource-group-name" {
  type    = "string"
}

variable "location-name" {
  type    = "string"
  default = "southcentralus"
}

variable "asp-name" {
  type = "string"
}

variable "as-name" {
  type = "string"
}

variable "application-setting" {
  type = "map"

  default = {
    "node"   = "NODE|10.14"
    "dotnet" = "DOTNETCORE|2.2"
  }
}

variable "application-setting-str" {
  type = "string"
}
```
### output.tf
```
output "app_service_name" {
  value = "${azurerm_app_service.main.name}"
}

output "app_service_default_hostname" {
  value = "https://${azurerm_app_service.main.default_site_hostname}"
}
```
8.Once you have all the files do terraform init and terraform plan, this will help you to initialize the terraform and look for any errors.

9.If you notice no errors and files to add do terraform apply, this should create resource group with app service and wish to delete do terraform destroy.

10.Make files for creating virtual network using subnets and network security group rules, say main.tf, net-variables.tf, network.tf, networksg.tf, outputs.tf.

### main.tf
```
provider "azuread" {
  version = "~>0.3.0"
}

provider "azurerm" {
  version = "~>1.28.0"
}

provider "azurestack" {
  version = "~>0.5.0"
}

provider "random" {
  version = "~>2.1.0"
}

```
### net-variables.tf

```
variable "rg-name" {
  description = "the name of the resource group"
}

variable "location" {
  description = "The location of the resources"
}

variable "networkname" {
  description = "The name of the network"
}

variable "netword-ii" {
  description = "The Network Interface ID's which should be associated with the Virtual Machine."
}
```
### network.tf
```
resource "azurerm_resource_group" "network-rg" {
  name     = "${var.rg-name}"
  location = "${var.location}"
}

resource "azurerm_virtual_network" "main-network" {
  name                = "${var.networkname}-network"
  address_space       = ["10.0.0.0/16"]
  location            = "${var.location}"
  resource_group_name = "${azurerm_resource_group.network-rg.name}"

  subnet {
    name           = "${var.networkname}-sub"
    address_prefix = "10.0.0.0/18"
  }
}

resource "azurerm_subnet" "private" {
  name                 = "${var.networkname}-privatesub"
  resource_group_name  = "${azurerm_resource_group.network-rg.name}"
  virtual_network_name = "${azurerm_virtual_network.main-network.name}"
  address_prefix       = "10.0.1.0/22"

  delegation {
    name = "windowsdelegation"

    service_delegation {
      name    = "Microsoft.ContainerInstance/containerGroups"
      actions = ["Microsoft.Network/virtualNetworks/subnets/action"]
    }
  }
}

resource "azurerm_subnet" "public" {
  name                 = "${var.networkname}-publicsub"
  resource_group_name  = "${azurerm_resource_group.network-rg.name}"
  virtual_network_name = "${azurerm_virtual_network.main-network.name}"
  address_prefix       = "10.0.1.0/24"

  delegation {
    name = "windowsdelegation"

    service_delegation {
      name    = "Microsoft.ContainerInstance/containerGroups"
      actions = ["Microsoft.Network/virtualNetworks/subnets/action"]
    }
  }
}

resource "azurerm_subnet_network_security_group_association" "public" {
  subnet_id                 = "${azurerm_subnet.public.id}"
  network_security_group_id = "${azurerm_network_security_group.public.id}"
}

resource "azurerm_subnet_network_security_group_association" "private" {
  subnet_id                 = "${azurerm_subnet.private.id}"
  network_security_group_id = "${azurerm_network_security_group.private.id}"
}

resource "azurerm_network_interface" "main" {
  name                = "${var.netword-ii}"
  location            = "${var.location}"
  resource_group_name = "${azurerm_resource_group.network-rg.name}"

  ip_configuration {
    name                          = "configuration1"
    subnet_id                     = "${azurerm_subnet.private.id}"
    private_ip_address_allocation = "Dynamic"
  }
}
```
### networksg.tf

```
resource "azurerm_network_security_group" "private" {
  name                = "${var.networkname}-privatensg"
  location            = "${var.location}"
  resource_group_name = "${azurerm_resource_group.network-rg.name}"

  security_rule {
    name                       = "Inboundsr"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "22,80,443,3389"
    destination_port_range     = "*"
    source_address_prefix      = "VirtualNetwork"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "Outboundsr"
    priority                   = 100
    direction                  = "Outbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22,80,443,3389"
    source_address_prefix      = "VirtualNetwork"
    destination_address_prefix = "*"
  }
}

resource "azurerm_network_security_group" "public" {
  name                = "${var.networkname}-publicnsg"
  location            = "${var.location}"
  resource_group_name = "${azurerm_resource_group.network-rg.name}"

  security_rule {
    name                       = "Inboundsr"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "22,80,443,3389"
    destination_port_range     = "*"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "Outboundsr"
    priority                   = 100
    direction                  = "Outbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22,80,443,3389"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}

```
### outputs.tf
```
output "id" {
  value = "${list(azurerm_virtual_network.main-network.id,azurerm_subnet.private.id,azurerm_subnet.public.id)}"
}

output "name" {
  value = "${azurerm_virtual_network.main-network.name}"
}

output "address_space" {
  value = "${azurerm_virtual_network.main-network.address_space}"
}

output "subnet" {
  value = "${azurerm_virtual_network.main-network.subnet}"
}

output "ip_configurations" {
  value = "${list(azurerm_subnet.private.ip_configurations,azurerm_subnet.public.ip_configurations)}"
}

output "address_prefix" {
  value = "${list(azurerm_subnet.private.address_prefix,azurerm_subnet.public.ip_configurations)}"
}

```
11.To create a storage resource with blob and file share use storage.tf and it uses inline output for displaying details of the file containers, say storage.tf

```
provider "azurerm" {
     version = "~>1.28.0"
}

resource "azurerm_resource_group" "main" {
  name     = "${var.resource-group-name}"
  location = "${var.location-name}"
}

resource "azurerm_storage_account" "saccount" {
    name    = "${var.storage-account-name}"
    resource_group_name = "${var.resource-group-name}"
    location = "${var.location-name}"
    account_tier = "Standard"
    account_replication_type = "LRS"
}
resource "azurerm_storage_container" "container" {
  name                  = "${var.container-name}"
  resource_group_name   = "${var.resource-group-name}"
  storage_account_name  = "${var.storage-account-name}"
  container_access_type = "private"
}

resource "azurerm_storage_share" "testshare" {
  name = "sharename"
  resource_group_name  = "${var.resource-group-name}"
  storage_account_name = "${var.storage-account-name}"
  quota = 50
}

output "storageinfo" {
  value = "${azurerm_storage_account.saccount.primary_blob_endpoint}"
}

output "containerinfo" {
  value = "${azurerm_storage_container.container.id}"
}

output "fileshareinfo" {
    value = "${azurerm_storage_share.testshare.id}"
}
```
12.For providing monitoring services to the applications or resources like health check, setup monitoring tool with terraform by monitor-group.tf, monitorgroup-vars.tf, monitorgroup.tfvars
### monitor-group.tf
```
provider "azurerm" {
    version = "=1.28.0"
}

resource "azurerm_resource_group" "test" {
  name = "${var.rg-name}"
  location = "southcentralus"
}

resource "azurerm_monitor_action_group" "test" {
  name = "CriticalActionAlert"
  resource_group_name = "${azurerm_resource_group.test.name}"
  short_name = "cloudalerts"

  email_receiver {
    name = "cloudadmin"
    email_address = "${var.email}"
    }
}
```
### monitorgroup-vars.tf 
```
variable "rg-name" {
  type = "string"
}

variable "email" {
  default = "fred.belotte@revature.com"
}

```
### monitorgroup.tfvars
```
variable "azmon" {
  type = "map"
}
```
13.Identity file walks you through with subscriptions, tenants and service principle for assigning roles and creating users using RBAC, todo so create identity.tf, variables.tf files.

### identity.tf
```
provider "azuread" {
  version         = "~>0.3.0"
  subscription_id = "${var.subscriptionid}"
  tenant_id       = "${var.tenantid}"
}

provider "azurerm" {
  version = "~>1.28.0"
}

resource "azuread_user" "test_user" {
  user_principal_name = "${var.userprincipalname}"
  display_name        = "${var.displayname}"
  password            = "SecretP@sswd99!"
}

data "azurerm_subscription" "primary" {}

resource "azurerm_role_assignment" "test" {
  scope                = "${data.azurerm_subscription.primary.id}"
  role_definition_name = "${var.role}"
  principal_id         = "${azuread_user.test_user.id}"
}
```
### variables.tf

```
variable "userprincipalname" {
  description = "user principal name"
}

variable "displayname" {
  description = "display name"
}

variable "subscriptionid" {
  description = "subscription ID"
}

variable "tenantid" {
  description = "tenant ID"
}

variable "role" {
  description = "role"
}
```
14.Once you have all the files do terraform init and terraform plan, this will help you to initialize the terraform and look for any errors.

15.If you notice no errors and files to add do terraform apply, this should create resources you need, wish to delete do terraform destroy.

16.Implementation of these steps build a infrastructure using platform independent tool terraform.

17.Containerization is implemented using docker and these containers are managed through kubernetes - this is our next step to the process.













    
