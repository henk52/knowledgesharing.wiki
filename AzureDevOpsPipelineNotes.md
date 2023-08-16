# Azure DevOps Pipeline Notes

## Introduction

### Purpose

Notes on how to use the Azure DevOps pipeline

### References

* [](https://docs.microsoft.com/en-us/learn/modules/implement-code-workflow/4-create-pull-request)

## Pipeline

```yaml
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

### Pipeline resources

* [About pipeline resources](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/about-resources?view=azure-devops&tabs=yaml)

#### Pipeline resources: git Repositories

```yaml
resources:
  repositories:
  - repository: PIPELINE_REFERENCE_NAME
    type: git
    name: GIT_REPO_NAME
    ref: BRANCH_REFERENCE
```

* BRANCH_REFERENCE:
  * Default: 'refs/heads/master'
  * -xxx
* GIT_REPO_NAME: Name of the repository in git
* PIPELINE_REFERENCE_NAME: Name used for referencing the repository in the pipeline.

#### Pipeline resources: trigger on repository updates

* [Resources: repositories](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/resources?view=azure-devops&tabs=schema#resources-repositories)

## Pools

### Referencing pools

#### Referencing pool by image

#### Referencing pool by name

```text
pool:
      name: integration-stage
```

#### Create a self-hosted pool

* login to [](https://dev.azure.com/YOUR_ORG)
* Click your project
* Click on 'Setting' gear at the bottom left
* Click on Agent pools, under Pipelines, in the left panel
* Click 'Add pool'
  * Pool to link: New
  * Pool type: self-hosted

## rest of pipeline

### Stage, jobs etc

* [](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/phases?view=azure-devops&tabs=yaml)

Hierarchy:

* stages:
  * stage:
    * jobs:
      * job | deployment :
        * steps:
          * bash | checkout | powershell | pwsh | script | task | templateReference :

Full job syntax:

* `- job: string  # name of the job, A-Z, a-z, 0-9, and underscore`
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

* [](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch)
* [](https://docs.microsoft.com/en-us/azure/devops/pipelines/scripts/logging-commands?view=azure-devops&tabs=bash)
* [](https://medium.com/microsoftazure/how-to-pass-variables-in-azure-pipelines-yaml-tasks-5c81c5d31763)
* [](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch#share-variables-across-pipelines)

* When you define the same variable in multiple places with the same name, the most locally scoped variable wins.
  * So, a variable defined at the job level can override a variable set at the stage level.
  * See: [Define variables](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch)
* Variables are different from runtime parameters, which are typed and available during template parsing.
* When you define a variable, you can use different syntaxes:
  * macro
  * template expression
  * runtime
  * and what syntax you use will determine where in the pipeline your variable will render.
* You can use a variable group to make variables available across multiple pipelines.
* You can use templates to define variables that are used in multiple pipelines in one file.
* Variables are only expanded for stages, jobs, and steps.
  * You cannot, for example, use macro syntax inside a resource or trigger.

* User-defined variables
* System variables
* Environment variables
  * The name is upper-cased, and the '.' is replaced with the '_'

* naming restrictions
  * User-defined variables can consist of
    * letters
    * numbers
    * .
    * _
  * Don't use variable prefixes that are reserved by the system.
    * These are:
      * endpoint
      * input
      * secret
      * securefile
    * Any variable that begins with one of these strings (regardless of capitalization) will not be available to your tasks and scripts.

* Azure Pipelines supports three different ways to reference variables: [Define variables](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables?view=azure-devops&tabs=yaml%2Cbatch)
  * macro - `$(var)` get processed during runtime before a task runs.
    * Variables with macro syntax get processed before a task executes during runtime.
      * Runtime happens after template expansion.
    * When the system encounters a macro expression, it replaces the expression with the contents of the variable.
      * If there's no variable by that name, then the macro expression is left unchanged.
        * It seems like this happens os $(ENV_VAR) can refer to an OS or Environment variable?
    * Macro variables are only expanded when they are used for a value, not as a keyword.
      * Values appear on the right side of a pipeline definition.
        * The following is valid: key: $(value).
        * The following isn't valid: $(key): value.
      * Macro variables are not expanded when used to display a job name inline.
        * Instead, you must use the displayName property.
  * template expression - `${{ variables.var }}` get processed at compile time, before runtime starts.
    * You can use template expression syntax to expand both template parameters and template variables (${{ variables.var }}).
      * Template variables are processed at compile time, and are replaced before runtime starts.
    * Template expressions are designed for reusing parts of YAML as templates.
    * unlike macro and runtime expressions, can appear as either keys (left side) or values (right side).
      * The following is valid: ${{ variables.key }} : ${{ variables.value }}.
  * runtime expression - `$[variables.var]` get processed during runtime but; designed for use with conditions and expressions.
    * The runtime expression must take up the entire right side of a key-value pair.
      * For example,
        * key: $[variables.value] is valid but key:
        * $[variables.value] foo is not.
    * Runtime expression variables are only expanded when they are used for a value, not as a keyword.
    * Values appear on the right side of a pipeline definition.
      * The following is valid:
        * key: $[variables.value].
      * The following isn't valid:
        * $[variables.key]: value.

* What to use when:
  * Use macro syntax if you are providing input for a task.
  * Choose a runtime expression if you are working with conditions and expressions.
    * The exception to this is if you have a pipeline where it will cause a problem for your empty variable to print out.
      * For example, if you have conditional logic that relies on a variable having a specific value or no value.
      * In that case, you should use a runtime expression.
  * If you are defining a variable in a template, use a template expression.

* Variable scopes
  * In the YAML file, you can set a variable at various scopes:
    * At the root level, to make it available to all jobs in the pipeline.
    * At the stage level, to make it available only to a specific stage.
    * At the job level, to make it available only to a specific job.
    * When a variable is defined at the top of a YAML, it will be available to all jobs and stages in the pipeline and is a global variable. Global variables defined in a YAML are not visible in the pipeline settings UI.

#### Specifying variables in a pipeline

```text
variables:
# a regular variable
- name: myvariable
  value: myvalue
# a variable group
- group: myvariablegroup
# a reference to a variable template
- template: myvariabletemplate.yml
```

* The group is defined in the 'Library' entry of the 'Pipelines' icon in dev.azure.com, for your project.

#### Use output variables from tasks

Some tasks define output variables, which you can consume in downstream steps, jobs, and stages. In YAML, you can access variables across jobs and stages by using [dependencies](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/expressions?view=azure-devops#dependencies).

#### How to provide a default for pipeline pipeline run-time variable

```yaml
trigger:
  - none

variables:
  - group: DEV_LIB_GRP_NAME
  - name: one
    value: initialValue 
  - name: a
    value: $[counter(format('{0:yyyyMMdd}', pipeline.startTime), 100)]
  - name: coalesceLiteral
    value: $[coalesce(variables.emptyString, '', 'literal value')]
  - name: testFunctionType
    value: $[coalesce(variables.VAR_FUNCTION_TYPE,'-persistent')]

steps:
  - script: |
      echo ${{ variables.one }} # outputs initialValue
      echo $(one)
    displayName: First variable pass
  - bash: echo '##vso[task.setvariable variable=one]secondValue'
    displayName: Set new variable value
  - script: |
      echo ${{ variables.one }} # outputs initialValue
      echo $(one) # outputs secondValue
    displayName: Second variable pass
  - script: |
      echo $(a)
    displayName: test set var
  - script: |
      echo $(coalesceLiteral)
      echo $(testFunctionType)
    displayName: coalesceLiteral
```

### Log investigation in Azure pipelines

* [](https://docs.microsoft.com/en-us/rest/api/azure/devops/release/releases/get%20task%20log?view=azure-devops-rest-5.1)
* [](https://stackoverflow.com/questions/60004185/easily-catch-error-from-maven-install-task-in-build-pipeline-in-azure-devops)
* [](https://stackoverflow.com/questions/60210743/using-azure-build-pipeline-log-within-build)

## Creating tasks

[](https://github.com/microsoft/azure-pipelines-tasks/issues/3822)

### DevOps agents

#### Installing an Azure agent on an Ubuntu machine

See: Create a self-hosted pool

* [](https://docs.microsoft.com/en-us/learn/modules/host-build-agent/4-create-build-agent)
* [](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/v2-linux?view=azure-devops)
* [](https://docs.microsoft.com/en-us/azure/devops/server/admin/websitesettings?view=azure-devops-2020)

1. Create PAT
   1. See: [](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/prepare-permissions?view=azure-devops)
      * and/or 'Create a personal access token' in [](https://docs.microsoft.com/en-us/learn/modules/host-build-agent/4-create-build-agent)
   2. login to [](https://dev.azure.com/YOUR_ORG)
   3. Click on the 'User Setting' icon in the top right corner
   4. Click 'Personal Access Token'
   5. Click 'New Token' and fill out
      * Name: SOME_NAME
      * Click: 'Show all scopes' at the bottom of the PAT window.
      * Agent Pools: Read & manage
      * Build: Read & execute
      * Click 'Create' button at the bottom.
2. cd ~/Downloads
3. `wget https://vstsagentpackage.azureedge.net/agent/2.173.0/vsts-agent-linux-x64-2.173.0.tar.gz`
4. mkdir ~/myagent
5. cd ~/myagent
6. tar zxvf ~/Downloads/vsts-agent-linux-x64-*.tar.gz
7. `export AZP_URL="https://dev.azure.com/YOUR_ORG"`
8. ./config.sh --unattended --agent "$(hostname)" --url "$AZP_URL" --auth PAT --token "PAT_TOKEN" --pool "POOL_NAME" --replace --acceptTeeEula
9. sudo ./svc.sh install
10. sudo ./svc.sh start
11. go to the agent pool and ensure the agent is now marked as 'online'

walinuxagent, didn't get it to work
See:

* [](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/v2-linux?view=azure-devops)
* [](https://docs.microsoft.com/en-us/azure/virtual-machines/extensions/agent-linux#installation)
* [](https://github.com/Azure/WALinuxAgent)

1. sudo apt install puppet
2. systemctl status walinuxagent

## Azure access from python scripts

The python scripts seems to be wrappers for the REST API into Azure.

### references

* Documentation of the modules: [](https://azure.github.io/azure-sdk-for-python/)
* Source code?: [](https://github.com/Azure/azure-sdk-for-python)
* [](https://azuresdkdocs.blob.core.windows.net/$web/python/azure-identity/1.5.0/index.html)
* [](https://pypi.org/project/azure-keyvault-secrets/)
* [](https://github.com/Azure/azure-sdk-for-python/blob/master/sdk/keyvault/azure-keyvault-secrets/samples/list_operations.py)
* [](https://azuresdkdocs.blob.core.windows.net/$web/python/azure-keyvault-secrets/latest/azure.keyvault.secrets.html)
* [](https://pypi.org/project/azure-keyvault-secrets/)

### Vocabulary

* UAI - User Assigned Identifier

## Aszure keyvault access from python

See:

* [](https://docs.microsoft.com/en-us/azure/key-vault/secrets/quick-create-python?tabs=cmd)
* [](https://docs.microsoft.com/en-us/powershell/azure/create-azure-service-principal-azureps?view=azps-5.4.0)

### Access keyvault using credentials, not safe for use with scripts

1. pip install azure-identity
2. pip install azure-keyvault-secrets
3. sudo apt install python3-gi python3-gi-cairo gir1.2-secret-1

#### Creating a service principal

See: [](https://docs.microsoft.com/en-us/cli/azure/ad/sp?view=azure-cli-latest#az_ad_sp_create_for_rbac)

The output includes credentials that you must protect. Be sure that you do not include these credentials in your code or check the credentials into your source control.

az ad sp create-for-rbac --skip-assignment -n APP_NAME

```text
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

```bash
sudo pip install azure-keyvault-secrets azure-identity

export AZURE_CLIENT_ID="APPLICATION_ID"
export AZURE_CLIENT_SECRET="SECRET"
export AZURE_TENANT_ID="TENANT_ID"
export AZURE_KEY_VAULT_NAME="KEY_VAULT_NAME"

az keyvault set-policy --name ${AZURE_KEY_VAULT_NAME} --spn ${AZURE_CLIENT_ID} --secret-permissions get
```

### Accessing the keyvault from a script, using tokens

* Follow:  [](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/how-to-manage-ua-identity-portal)
* Add the access policy to the UAI
  * 1. access the portal.azure.com
  * 2. go to the keyvault
  * 3. Click: Add policy
  * 4. for 'secret' allow get and list
  * 5. Click principal
  * 6. look up 'YOUR_AUI_USER_NAME'
  * 7. Click 'Select'
  * 8. REMEMBER to 'save'
* az vm identity assign -g MY_RESOURCE_GROUP -n VM_NAME --identities UAI_ID
  * See: [](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/qs-configure-cli-windows-vm#user-assigned-managed-identity)
* Verify that you can get a token: `curl -XGET 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/' -H Metadata:true`
  * See: [](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/how-to-use-vm-token)
* Installing the modules on the VM
  * Please note it seems that on Ubuntu 18.04 'python' defaults to python2 and on 20.04 'python' defaults to python3.
  * 1. sudo apt install
  * 2. sudo pip install azure-keyvault-secrets azure-identity

```python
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
