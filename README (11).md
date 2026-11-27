# $\mathord{{\color{#844FBA}\rule[0.900em]{0.049em}{0.56em}\rule[0.872em]{0.049em}{0.56em}\rule[0.844em]{0.049em}{0.56em}\rule[0.816em]{0.049em}{0.56em}\rule[0.788em]{0.049em}{0.56em}\rule[0.760em]{0.049em}{0.56em}\rule[0.732em]{0.049em}{0.56em}\rule[0.704em]{0.049em}{0.56em}\rule[0.676em]{0.049em}{0.56em}\rule[0.648em]{0.049em}{0.56em}}\kern0.05em{\color{#844FBA}\rlap{\rule[-0.045em]{0.049em}{0.56em}}\rule[0.585em]{0.049em}{0.56em}\rlap{\rule[-0.073em]{0.049em}{0.56em}}\rule[0.557em]{0.049em}{0.56em}\rlap{\rule[-0.101em]{0.049em}{0.56em}}\rule[0.529em]{0.049em}{0.56em}\rlap{\rule[-0.129em]{0.049em}{0.56em}}\rule[0.501em]{0.049em}{0.56em}\rlap{\rule[-0.157em]{0.049em}{0.56em}}\rule[0.473em]{0.049em}{0.56em}\rlap{\rule[-0.185em]{0.049em}{0.56em}}\rule[0.445em]{0.049em}{0.56em}\rlap{\rule[-0.213em]{0.049em}{0.56em}}\rule[0.417em]{0.049em}{0.56em}\rlap{\rule[-0.241em]{0.049em}{0.56em}}\rule[0.389em]{0.049em}{0.56em}\rlap{\rule[-0.269em]{0.049em}{0.56em}}\rule[0.361em]{0.049em}{0.56em}\rlap{\rule[-0.297em]{0.049em}{0.56em}}\rule[0.333em]{0.049em}{0.56em}}\kern0.05em{\color{#5C4EE5}\rule[0.300em]{0.049em}{0.56em}\rule[0.328em]{0.049em}{0.56em}\rule[0.356em]{0.049em}{0.56em}\rule[0.384em]{0.049em}{0.56em}\rule[0.412em]{0.049em}{0.56em}\rule[0.440em]{0.049em}{0.56em}\rule[0.468em]{0.049em}{0.56em}\rule[0.496em]{0.049em}{0.56em}\rule[0.524em]{0.049em}{0.56em}\rule[0.552em]{0.049em}{0.56em}}}$ Lab 04 · Deploy an Azure network with Terraform

This lab uses Terraform in Azure Cloud Shell to build a network in East US, then add a network security group (NSG) in a second deployment. The two plans illustrate how a team can review a proposed network change before applying it to an existing environment.

**Difficulty** · Intermediate  **Estimated time** · 45 minutes

## Architecture

The resource group contains the virtual network and the NSG. The subnet belongs to the virtual network. The lab leaves the NSG unassociated, so its rules have no effect on subnet traffic.

```mermaid
flowchart TD
    TF(["Terraform · Azure Cloud Shell"])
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

## 1. Prepare Cloud Shell

Open **Cloud Shell** in the Azure portal and select **Bash**. Use a subscription where you can create a resource group and networking resources. Choose persistent storage if you plan to resume the lab in another session. Check the active subscription and confirm the example resource group name is available.

```bash
az account show --query '{subscription:name, id:id}' --output table
az group exists --name rg-lab04-tf-ricky
```

If the second command returns `true`, choose a fresh group name and substitute it throughout the lab. Keep this resource group dedicated to the lab so cleanup is predictable.

```bash
mkdir -p ~/terraform-lab
cd ~/terraform-lab
code main.tf
```

## 2. Define the network

Paste the following into `main.tf` and save it. The VNet reads its location and resource group name from the resource group block. The subnet references the VNet by name. Terraform uses those references to create the resources in dependency order.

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

## $\mathord{{\color{#844FBA}\rule[0.900em]{0.049em}{0.56em}\rule[0.872em]{0.049em}{0.56em}\rule[0.844em]{0.049em}{0.56em}\rule[0.816em]{0.049em}{0.56em}\rule[0.788em]{0.049em}{0.56em}\rule[0.760em]{0.049em}{0.56em}\rule[0.732em]{0.049em}{0.56em}\rule[0.704em]{0.049em}{0.56em}\rule[0.676em]{0.049em}{0.56em}\rule[0.648em]{0.049em}{0.56em}}\kern0.05em{\color{#844FBA}\rlap{\rule[-0.045em]{0.049em}{0.56em}}\rule[0.585em]{0.049em}{0.56em}\rlap{\rule[-0.073em]{0.049em}{0.56em}}\rule[0.557em]{0.049em}{0.56em}\rlap{\rule[-0.101em]{0.049em}{0.56em}}\rule[0.529em]{0.049em}{0.56em}\rlap{\rule[-0.129em]{0.049em}{0.56em}}\rule[0.501em]{0.049em}{0.56em}\rlap{\rule[-0.157em]{0.049em}{0.56em}}\rule[0.473em]{0.049em}{0.56em}\rlap{\rule[-0.185em]{0.049em}{0.56em}}\rule[0.445em]{0.049em}{0.56em}\rlap{\rule[-0.213em]{0.049em}{0.56em}}\rule[0.417em]{0.049em}{0.56em}\rlap{\rule[-0.241em]{0.049em}{0.56em}}\rule[0.389em]{0.049em}{0.56em}\rlap{\rule[-0.269em]{0.049em}{0.56em}}\rule[0.361em]{0.049em}{0.56em}\rlap{\rule[-0.297em]{0.049em}{0.56em}}\rule[0.333em]{0.049em}{0.56em}}\kern0.05em{\color{#5C4EE5}\rule[0.300em]{0.049em}{0.56em}\rule[0.328em]{0.049em}{0.56em}\rule[0.356em]{0.049em}{0.56em}\rule[0.384em]{0.049em}{0.56em}\rule[0.412em]{0.049em}{0.56em}\rule[0.440em]{0.049em}{0.56em}\rule[0.468em]{0.049em}{0.56em}\rule[0.496em]{0.049em}{0.56em}\rule[0.524em]{0.049em}{0.56em}\rule[0.552em]{0.049em}{0.56em}}}$ 3. Preview, deploy, and verify

Run these commands from the directory containing `main.tf`.

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

For a fresh deployment, expect **3 to add, 0 to change, 0 to destroy**. Run `terraform apply`, review the displayed plan again, and type `yes` to proceed.

In the Azure portal, open **Resource groups → rg-lab04-tf-ricky → vnet-terraform → Subnets**. Confirm that `snet-backend` has the prefix `10.0.1.0/24`. The resource group overview lists the VNet. Its **Subnets** page shows the child subnet.

## 4. Add the network security group

Append this block to the same `main.tf` and save the file. It creates an NSG with Azure's default rules.

```hcl
resource "azurerm_network_security_group" "nsg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

Run `terraform plan`. With the original deployment intact, expect **1 to add, 0 to change, 0 to destroy**. The new entry should be `azurerm_network_security_group.nsg`. Run `terraform apply`, review the plan, and confirm with `yes`.

Refresh the resource group overview to find `nsg-web` alongside `vnet-terraform`. Run `terraform state list` to see all four Terraform resource addresses. A final `terraform plan` should report **No changes**.

## 5. Clean up

From the same project directory, run `terraform destroy`. Review the four resources in the destruction plan and confirm with `yes`. Verify that Azure has removed the group.

```bash
az group exists --name rg-lab04-tf-ricky
```

Expected result after cleanup is `false`.

## State and version control

Terraform records Azure resource IDs in `terraform.tfstate` so it can match configuration blocks to existing resources on later runs. Keep that state available through cleanup. When publishing the configuration to GitHub, commit `main.tf` and `.terraform.lock.hcl`. Add the following entries to `.gitignore` to keep local state, backups, and downloaded provider files out of the repository.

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
