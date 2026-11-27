# Lab 4 — Terraform Networking with Azure

This lab uses Terraform after logging into the Azure CLI in Visual Studio Code to build a network in East US, then add a network security group (NSG) in a second deployment. The two plans illustrate the incremental model: first the virtual network and subnet, then the NSG.

## Use Case

Standardize Infrastructure without having to click through a portal. Needed in large scale environments where clicking around the portal can lead to misconfigurations.

## Architecture

The resource group contains the virtual network and the NSG. The subnet belongs to the virtual network. The lab leaves the NSG unassociated, so its rules have no effect on subnet traffic.

```mermaid
flowchart TD
    TF(["Terraform · Visual Studio Code"])
    subgraph RG["Resource group · rg-lab04-tf-ricky · East US"]
        subgraph VN["Virtual network · vnet-terraform"]
            SPACE["Address space · 10.0.0.0/16"]
            SUB["snet-backend · 10.0.1.0/24"]
            SPACE -->|contains subnet| SUB
        end
        NSG["nsg-web · unassociated NSG"]
    end
    TF -->|First apply| VN
    TF -.->|Second apply| NSG
    style TF fill:#5333A8,color:#FFFFFF,stroke:#42258C
    style RG fill:#F4F8FC,color:#193651,stroke:#6486A2
    style VN fill:#DEEFFB,color:#123E61,stroke:#287AAE
    style SPACE fill:#FFFFFF,color:#153C59,stroke:#5494BA
    style SUB fill:#FFFFFF,color:#153C59,stroke:#5494BA
    style NSG fill:#F1EAFE,color:#402077,stroke:#825AB1
```

## 1. Prepare Visual Studio Code

Open Visual Studio Code and install the Azure CLI and Terraform extensions if they are not already available. Open a terminal in Visual Studio Code. Sign in to Azure CLI and verify the subscription and resource group before writing the Terraform configuration.

```bash
az login
az account show --query '{subscription:name, id:id}' --output table
az group exists --name rg-lab04-tf-ricky
```

If the second command returns `true`, choose a fresh group name and substitute it throughout the lab. Keep this resource group dedicated to the lab so cleanup is predictable.

1. In Visual Studio Code, select **File → Open Folder** and choose or create a folder for the lab.
2. Open a new terminal with **Terminal → New Terminal**.
3. Create a Terraform file by selecting **File → New Text File**, then save it as `main.tf` in the open folder.
4. Select **File → Save All** before running Terraform commands.

## 2. Define the network

Enter the following in `main.tf` and save it. The VNet reads its location and resource group name from the resource group block. The subnet references the VNet by name. Terraform uses those references to determine resource order.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-lab04-tf-ricky"
  location = "East US"
}

resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-terraform"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}

resource "azurerm_subnet" "subnet" {
  name                 = "snet-backend"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

## 3. Initialize and apply

Run these commands from the integrated terminal in the directory containing `main.tf`.

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

For a fresh deployment, expect **3 to add, 0 to change, 0 to destroy**. Run `terraform apply`, review the displayed plan again, and type `yes` to proceed.

In the Azure portal, open **Resource groups → rg-lab04-tf-ricky → vnet-terraform → Subnets**. Confirm that `snet-backend` has the prefix `10.0.1.0/24`. The resource group overview lists the VNet and its associated resources.

## 4. Add the network security group

Append this block to the same `main.tf` and save the file in Visual Studio Code. It creates an NSG with Azure's default rules.

```hcl
resource "azurerm_network_security_group" "nsg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

Run `terraform plan`. With the original deployment intact, expect **1 to add, 0 to change, 0 to destroy**. The new entry should be `azurerm_network_security_group.nsg`. Run `terraform apply`, review the plan, and type `yes`.

Refresh the resource group overview to find `nsg-web` alongside `vnet-terraform`. Run `terraform state list` to see all four Terraform resource addresses. A final `terraform plan` should report **0 to add, 0 to change, 0 to destroy**.

## 5. Clean up

From the same project directory in the Visual Studio Code terminal, run `terraform destroy`. Review the four resources in the destruction plan and confirm with `yes`. Verify that Azure has removed the group.

```bash
az group exists --name rg-lab04-tf-ricky
```

Expected result after cleanup is `false`.

## State and version control

Terraform records Azure resource IDs in `terraform.tfstate` so it can match configuration blocks to existing resources on later runs. Keep that state available through cleanup. When publishing the project, add this `.gitignore` file to avoid accidentally committing provider binaries or Terraform state.

```gitignore
.terraform/
*.tfstate
*.tfstate.*
```

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Validation reports a syntax error | Inspect the indicated line in `main.tf`, check quotes and braces, and rerun `terraform validate`. |
| The second plan shows no changes | Confirm the NSG block was saved in the current directory. Run `terraform state list` to see whether the NSG is already managed. |
| An apply stops partway through | Read the Azure error, resolve its cause, and run `terraform plan` from the same directory to review the remaining changes before retrying. |
