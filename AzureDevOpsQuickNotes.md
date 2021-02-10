# Azure devops quick notes

# Introduction

## References


* https://www.azuredevopslabs.com/
* https://docs.microsoft.com/en-us/learn/browse/?products=azure-devops&resource_type=learning%20path


* Evolve your DevOps practices: https://docs.microsoft.com/en-us/learn/paths/evolve-your-devops-practices/
  * https://docs.microsoft.com/en-us/learn/modules/assess-your-development-process/5-summary
  * https://docs.microsoft.com/en-us/learn/modules/get-started-with-devops/5-summary
  * https://docs.microsoft.com/en-us/learn/modules/choose-an-agile-approach/5-summary
  * https://docs.microsoft.com/en-us/learn/modules/manage-delivery-plans/7-summary

## Vocabulary

* AD - Active directory.
* managed identities - providing an identity for the Azure resource in Azure AD and using it to obtain Azure Active Directory (Azure AD) tokens.
  * https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview
  * https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/how-managed-identities-work-vm
* Managed identity types - 
  * System-assigned: an identity is created in Azure AD that is tied to the lifecycle of that service instance. So when the resource is deleted, Azure automatically deletes the identity for you.
  * User-assigned:  the identity is managed separately from the resources that use it.
* Service Point - 

# Installation

#### Installing az on Ubuntu

See: https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-apt

#### Installing az on Windows 10
See: https://docs.microsoft.com/en-us/cli/azure/install-azure-cli
 Choose the second method, so that it becomes part of the repos and are auto updated with apt update/upgrade

1. Download installer from: https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli
2. run the azure-cli-*.msi installer
3. Accept license terms and click 'Install'
4. click 'Yes' to allow app to make changes to system.
5. click 'Finished' when done
  * The installation take 5-8 minutes?

# Artifacts

* https://docs.microsoft.com/en-us/cli/azure/ext/azure-devops/artifacts/universal?view=azure-cli-latest#ext-azure-devops-az-artifacts-universal-publish

1. az login
2. az artifacts universal publish --organization "https://dev.azure.com/ORG/" --feed "FEED_NAME" --name "ARTIFACT_NAME" --path . --version "1.2.3" --description "A DESCRIPTION"


# Azure pipelines

* https://docs.microsoft.com/en-us/learn/modules/implement-code-workflow/4-create-pull-request

```
trigger:
  branches:
    include:
    - '*'     # build all branches
  paths:
    exclude:
    - docs/*  # exclude the docs folder
```

* A continuous integration (CI) build is a build that runs when you push a change to a branch.
* A pull request (PR) build is a build that runs when you open a pull request or when you push additional changes to an existing pull request.

## Pools

### Referencing pools

#### Referencing pool by image

#### Referencing pool by name

```
pool:
      name: integration-stage
```

#### Create a self-hosted pool

1. login to https://dev.azure.com/YOUR_ORG
2. Click your project
3. Click on 'Setting' gear at the bottom left
4. Click on Agent pools, under Pipelines, in the left panel
5. Click 'Add pool'
  * Pool to link: New
  * Pool type: self-hosted


## rest of pipeline

### Stage, jobs etc

* https://docs.microsoft.com/en-us/azure/devops/pipelines/process/phases?view=azure-devops&tabs=yaml

Hierarchy:

* stages:
  * stage:
    * jobs:
      * job | deployment :
        * steps:
          * bash | checkout | powershell | pwsh | script | task | templateReference :

Full job syntax:

* - job: string  # name of the job, A-Z, a-z, 0-9, and underscore
  * displayName: string  # friendly name to display in the UI
  * dependsOn: string | [ string ]
  * condition: string
  * strategy:
    * parallel: # parallel strategy
    * matrix: # matrix strategy
    * maxParallel: number # maximum number simultaneous matrix legs to run
  * continueOnError: boolean  # 'true' if future jobs should run even if this job fails; defaults to 'false'
  * pool: pool # see pool schema
  * workspace:
    * clean: outputs | resources | all # what to clean up before the job runs
  * container: containerReference # container to run this job inside
  * timeoutInMinutes: number # how long to run the job before automatically cancelling
  * cancelTimeoutInMinutes: number # how much time to give 'run always even if cancelled tasks' before killing them
  * variables: { string: string } | [ variable | variableReference ] 
  * steps: [ script | bash | pwsh | powershell | checkout | task | templateReference ]
  * services: { string: string | container } # container resources to run as a service container

* Each agent can run only one job at a time. To run multiple jobs in parallel you must configure multiple agents. You also need sufficient parallel jobs.


### Variables in Azure pipelines

* https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch
* https://docs.microsoft.com/en-us/azure/devops/pipelines/scripts/logging-commands?view=azure-devops&tabs=bash
* https://medium.com/microsoftazure/how-to-pass-variables-in-azure-pipelines-yaml-tasks-5c81c5d31763
* https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch#share-variables-across-pipelines

### Log investigation in Azure pipelines

* https://docs.microsoft.com/en-us/rest/api/azure/devops/release/releases/get%20task%20log?view=azure-devops-rest-5.1
* https://stackoverflow.com/questions/60004185/easily-catch-error-from-maven-install-task-in-build-pipeline-in-azure-devops
* https://stackoverflow.com/questions/60210743/using-azure-build-pipeline-log-within-build

## Creating tasks
https://github.com/microsoft/azure-pipelines-tasks/issues/3822

#### Installing an Azure agent on an Ubuntu machine

See: Create a self-hosted pool

* https://docs.microsoft.com/en-us/learn/modules/host-build-agent/4-create-build-agent
* https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/v2-linux?view=azure-devops
* https://docs.microsoft.com/en-us/azure/devops/server/admin/websitesettings?view=azure-devops-2020

1. Create PAT
   1. See: https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/prepare-permissions?view=azure-devops
      * and/or 'Create a personal access token' in https://docs.microsoft.com/en-us/learn/modules/host-build-agent/4-create-build-agent
   2. login to https://dev.azure.com/YOUR_ORG
   3. Click on the 'User Setting' icon in the top right corner
   4. Click 'Personal Access Token'
   5. Click 'New Token' and fill out
      * Name: SOME_NAME
      * Click: 'Show all scopes' at the bottom of the PAT window.
      * Agent Pools: Read & manage
      * Build: Read & execute
      * Click 'Create' button at the bottom.
2. cd ~/Downloads
3. wget https://vstsagentpackage.azureedge.net/agent/2.173.0/vsts-agent-linux-x64-2.173.0.tar.gz
4. mkdir ~/myagent
5. cd ~/myagent
6. tar zxvf ~/Downloads/vsts-agent-linux-x64-*.tar.gz
7. export AZP_URL="https://dev.azure.com/YOUR_ORG"
8. ./config.sh --unattended --agent "$(hostname)" --url "$AZP_URL" --auth PAT --token "PAT_TOKEN" --pool "POOL_NAME" --replace --acceptTeeEula
9. sudo ./svc.sh install
10. sudo ./svc.sh start
11. go to the agent pool and ensure the agent is now marked as 'online'

walinuxagent, didn't get it to work
See:
* https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/v2-linux?view=azure-devops
* https://docs.microsoft.com/en-us/azure/virtual-machines/extensions/agent-linux#installation
* https://github.com/Azure/WALinuxAgent

1. sudo apt install puppet
2. systemctl status walinuxagent



# Azure access from python scripts

The python scripts seems to be wrappers for the REST API into Azure.

## references

* Documentation of the modules: https://azure.github.io/azure-sdk-for-python/
* Source code?: https://github.com/Azure/azure-sdk-for-python
* https://azuresdkdocs.blob.core.windows.net/$web/python/azure-identity/1.5.0/index.html
* https://pypi.org/project/azure-keyvault-secrets/
* https://github.com/Azure/azure-sdk-for-python/blob/master/sdk/keyvault/azure-keyvault-secrets/samples/list_operations.py
* https://azuresdkdocs.blob.core.windows.net/$web/python/azure-keyvault-secrets/latest/azure.keyvault.secrets.html
* https://pypi.org/project/azure-keyvault-secrets/

## Vocabulary

* UAI - User Assigned Identifier

## Aszure keyvault access from python
See: 

* https://docs.microsoft.com/en-us/azure/key-vault/secrets/quick-create-python?tabs=cmd
* https://docs.microsoft.com/en-us/powershell/azure/create-azure-service-principal-azureps?view=azps-5.4.0

### Access keyvault using credentials, not safe for use with scripts

1. pip install azure-identity
2. pip install azure-keyvault-secrets
3. sudo apt install python3-gi python3-gi-cairo gir1.2-secret-1

#### Creating a service principal

See: https://docs.microsoft.com/en-us/cli/azure/ad/sp?view=azure-cli-latest#az_ad_sp_create_for_rbac


The output includes credentials that you must protect. Be sure that you do not include these credentials in your code or check the credentials into your source control. 

az ad sp create-for-rbac --skip-assignment -n APP_NAME
```
Changing "APP_NAME" to a valid URI of "http://APP_NAME", which is the required format used for service principal names
{
  "appId": "APPLICATION_ID",
  "displayName": "APP_NAME",
  "name": "http://APP_NAME",
  "password": "SECRET",
  "tenant": "TENANT_ID"
}
```

Web interface:

1. go to keyvault
2. click: Access control (IAM)
3. Click '+ Add'
4. Select Add Roleassignement
5. Select role
6. Input the name in 'Select' entry line
7. click save

```
sudo pip install azure-keyvault-secrets azure-identity

export AZURE_CLIENT_ID="APPLICATION_ID"
export AZURE_CLIENT_SECRET="SECRET"
export AZURE_TENANT_ID="TENANT_ID"
export AZURE_KEY_VAULT_NAME="KEY_VAULT_NAME"

az keyvault set-policy --name ${AZURE_KEY_VAULT_NAME} --spn ${AZURE_CLIENT_ID} --secret-permissions get
```

### Accessing the keyvault from a script, using tokens

1. Follow:  https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/how-to-manage-ua-identity-portal
2. Add the access policy to the UAI
  * 1. access the portal.azure.com
  * 2. go to the keyvault
  * 3. Click: Add policy
  * 4. for 'secret' allow get and list
  * 5. Click principal
  * 6. look up 'YOUR_AUI_USER_NAME'
  * 7. Click 'Select'
  * 8. REMEMBER to 'save'
3. az vm identity assign -g MY_RESOURCE_GROUP -n perftst-permanent-staging-catapult-vm-1 --identities uai_japta_kv
  * See: https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/qs-configure-cli-windows-vm#user-assigned-managed-identity
4. Verify that you can get a token: curl -XGET 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/' -H Metadata:true
  * See: https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/how-to-use-vm-token
5. Installing the modules on the VM
  * Please note it seems that on Ubuntu 18.04 'python' defaults to python2 and on 20.04 'python' defaults to python3.
  * 1. sudo apt install 
  * 2. sudo pip install azure-keyvault-secrets azure-identity

```
import os
import cmd
from azure.keyvault.secrets import SecretClient
from azure.identity import ManagedIdentityCredential


keyVaultName = os.environ["KEY_VAULT_NAME"]

# The 'Application ID' of the UAI
clientId = os.environ["AZURE_APP_ID"]

KVUri = "https://" + keyVaultName + ".vault.azure.net"

# See: https://azuresdkdocs.blob.core.windows.net/$web/python/azure-identity/1.4.0/azure.identity.html#azure.identity.ManagedIdentityCredential
credential = ManagedIdentityCredential(client_id = clientId)

# https://docs.microsoft.com/en-us/dotnet/api/azure.security.keyvault.secrets.secretclient?view=azure-dotnet
client = SecretClient(vault_url=KVUri, credential=credential)

secretName = "MY_SECRET_TO_RETRIEVE"

retrieved_secret = client.get_secret(secretName)
print("Your secret is '"+retrieved_secret.value+"'.")

print(" done.")
```
## Troubleshooting keyvault access with python

#### ModuleNotFoundError: No module named 'azure'
This was due to running python3 on an Ubuntu 18.04 where the default is python2 and the pip installed python2 modules

```
python3 test_kv_secret.py 
Traceback (most recent call last):
  File "test_kv_secret.py", line 4, in <module>
    from azure.identity import DefaultAzureCredential
ModuleNotFoundError: No module named 'azure'
```

#### ModuleNotFoundError: No module named 'azure.identity'
This was due to running python3 on an Ubuntu 18.04 where the default is python2 and the pip installed python2 modules

```
python3 test_kv_secret.py 
Traceback (most recent call last):
  File "test_kv_secret.py", line 4, in <module>
    from azure.identity import DefaultAzureCredential
ModuleNotFoundError: No module named 'azure.identity'
```

#### ModuleNotFoundError: No module named 'adal'
Base Python3 Azure package was not installed.


# Trouble shooting

#### Message: Unable to edit or replace deployment 'vm-template': previous deployment from  is still active

See: https://github.com/Azure/service-fabric-mesh-preview/issues/257

If you browse the resource group in the portal,  at the upper part of the main list , it will state '1 deploying,...'
Click that link and cancel the vm-template ongoing deployment.

## Troubleshooting piplines

### troublseshooting pipeline execution on ubuntu

#### sudo: no tty present and no askpass program specified

Fix: 
1. sudo visudo
  * %sudo	ALL=(ALL:ALL) NOPASSWD: ALL

#### Before you can run Azure DevOps commands, you need to run the login command(az login if using AAD/MSA identity else az devops login if using PAT token) to setup credentials.  Please see https://aka.ms/azure-devops-cli-auth for more information.

Missing: export AZURE_DEVOPS_EXT_PAT=$(System.AccessToken)
in run command.

and az devops login

#### TF400813: Resource not available for anonymous access. Client authentication required.

It seems to be due to AZURE_DEVOPS_EXT_PAT being empty.

```
Failed to update Universal Packages tooling.
 TF400813: Resource not available for anonymous access. Client authentication required.
```

#### ImportError: No module named profiles

```
Traceback (most recent call last):
  File "/home/ngcp-svc/japtalog2kibana.py", line 16, in <module>
    from azure.keyvault.secrets import SecretClient
  File "/usr/local/lib/python2.7/dist-packages/azure/keyvault/secrets/__init__.py", line 5, in <module>
    from ._models import DeletedSecret, KeyVaultSecret, SecretProperties
  File "/usr/local/lib/python2.7/dist-packages/azure/keyvault/secrets/_models.py", line 5, in <module>
    from ._shared import parse_vault_id
  File "/usr/local/lib/python2.7/dist-packages/azure/keyvault/secrets/_shared/__init__.py", line 14, in <module>
    from .client_base import KeyVaultClientBase
  File "/usr/local/lib/python2.7/dist-packages/azure/keyvault/secrets/_shared/client_base.py", line 12, in <module>
    from .._generated import KeyVaultClient as _KeyVaultClient
  File "/usr/local/lib/python2.7/dist-packages/azure/keyvault/secrets/_generated/__init__.py", line 9, in <module>
    from ._key_vault_client import KeyVaultClient
  File "/usr/local/lib/python2.7/dist-packages/azure/keyvault/secrets/_generated/_key_vault_client.py", line 15, in <module>
    from azure.profiles import KnownProfiles, ProfileDefinition
ImportError: No module named profiles
```
