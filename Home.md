Welcome to the microk8s-ibmcloud-vpc wiki!

Here you will find instructions for running this code locally, or in a non-IBM Cloud Shell environment. 

## Pre-requisites

- Recent version of [Terraform]() installed. This guide was tested on `terraform 1.5.3`.
- IBM Cloud API Key. If you do not have a key, you can follow [this guide](https://cloud.ibm.com/docs/account?topic=account-userapikey&interface=ui#create_user_key) to create one. 
- A recent version of [Ansible] installed. This guide was tested on `ansible 2.15.2`. 
- `(Optional)` - [tfswitch] installed. The `tfswitch` utility allows you to run multiple versions of Terraform on the same system. If you do not have a particular version of terraform installed, tfswitch will download the version you select from an interactive menu.

![tfswitch terraform selection](https://dsc.cloud/quickshare/tfswitch-cloudshell.gif) 

***

## Getting Started

With the pre-req sorted, it is time to deploy the cluster.

1. Clone this repo and `cd` into the `microk8s-ibmcloud-vpc` directory.

    ```bash
    git clone https://github.com/cloud-design-dev/microk8s-ibmcloud-vpc.git
    cd microk8s-ibmcloud-vpc
    ```

1. Copy the `tfvars-example` to `terraform.tfvars` file and update the values as needed. See [here](./INFO.md) for full list of variables.

    ```bash
    cp tfvars-example terraform.tfvars
    ```

1. Initialize Terraform:

    ```bash
    terraform init -upgrade
    ```

1. Run a Terraform plan:

    ```bash
    terraform plan -out "$(terraform workspace show).tfplan" 
    ```

1. Run Terraform apply:

    ```bash
    terraform apply "$(terraform workspace show).tfplan"
    ```
```