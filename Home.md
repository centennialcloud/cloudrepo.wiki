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
                Engine          –     Docker
                Cloud Provider  –     Azure

#### Get Started:
 1.Open VS Code, create a directory say "cloudrepo", Create a files say az-variables.tf,    main.tf and script.sh.
 
 2.Created terraform file main.tf will accomadate resource group, virtual machine, virtual network with a subnet and disk storage.
 
 3.Created script.sh will help to setup a linux environment and to insatll node, dotnet, brew and git packages, and then to attach disk and to mount it.
 
 4.Created az-variables.tf can be used to define variables and assign values to them.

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

resource "azurerm_managed_disk" "main" {
  name                 = "diskName"                                # TODO: Convert to variable
  location             = "${azurerm_resource_group.main.location}"
  resource_group_name  = "${azurerm_resource_group.main.name}"
  storage_account_type = "Standard_LRS"
  create_option        = "Empty"
  disk_size_gb         = "${var.disk-size[var.disk-size-str]}"     # TODO: Convert to variable
}

# Create VNet
# TODO: Make VNET without hardcoding it
resource "azurerm_virtual_network" "main" {
  name                = "my-network"
  address_space       = ["10.0.0.0/24"]
  location            = "${azurerm_resource_group.main.location}"
  resource_group_name = "${azurerm_resource_group.main.name}"
}

#Create Subnet
# TODO: Make Subnet without hardcoding it
resource "azurerm_subnet" "internal" {
  name                 = "internal"
  resource_group_name  = "${azurerm_resource_group.main.name}"
  virtual_network_name = "${azurerm_virtual_network.main.name}"
  address_prefix       = "10.0.0.0/24"
}

# Create NIC
# TODO: Make NIC without hardcoding it
resource "azurerm_network_interface" "main" {
  name                = "vm-nic"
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
# TODO: Convert hardcoded items into variables
resource "azurerm_virtual_machine" "main" {
  name                  = "myVirtualMachine"                        # TODO: Convert to variable
  location              = "${azurerm_resource_group.main.location}"
  resource_group_name   = "${azurerm_resource_group.main.name}"
  network_interface_ids = ["${azurerm_network_interface.main.id}"]
  vm_size               = "${var.vm-size.[var.vm-size-str]}"        # TODO: Convert to variable

  # TODO: Convert to variable
  storage_image_reference {
    publisher = "Canonical"
    offer     = "UbuntuServer"
    sku       = "${var.vm-image[var.vm-image-str]}"
    version   = "latest"
  }

  # TODO: Convert to variable
  os_profile {
    computer_name  = "hostname"
    admin_username = "${var.admin-username}"
    admin_password = "${var.admin-password}"
  }

  os_profile_linux_config {
    disable_password_authentication = false
  }

  storage_os_disk {
    name              = "myosdisk1"
    caching           = "ReadWrite"
    create_option     = "FromImage"
    managed_disk_type = "Standard_LRS"
  }

  provisioner "file" {
    connection {
      type     = "ssh"
      user     = "${var.admin-username}"
      password = "${var.admin-password}"
    }

    source      = "script.sh"
    destination = "script.sh"
  }

  provisioner "remote-exec" {
    connection {
      type     = "ssh"
      user     = "${var.admin-username}"
      password = "${var.admin-password}"
    }

    inline = [
      "touch test.txt",
      "chmod 777 ./script.sh",
      "./script.sh",
    ]
  }
}

# Attach disk to vm
resource "azurerm_virtual_machine_data_disk_attachment" "main" {
  managed_disk_id    = "${azurerm_managed_disk.main.id}"
  virtual_machine_id = "${azurerm_virtual_machine.main.id}"
  lun                = "10"
  caching            = "ReadWrite"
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
5.Once you have all the files do terraform init and terraform plan, this will help you to initialize the terraform and look for any errors.

6.If you notice no errors and files to add do terraform apply, this should create resource group with VM and disk. Check the files by using ssh username@ipaddress in to virtual machine. You can able to see versions of packages and disk got mounted.

7.To host a web application based on node and dotnet create a file to create app service on azure, to do so create appservice.tf, az-variables.tf and output.tf.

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

10.Make files for creating storage and virtual network using terraform call it as storage.tf and network.tf






    
