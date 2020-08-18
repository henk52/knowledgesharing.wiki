# Azure devops quick notes

# ?

## Artifacts

* https://docs.microsoft.com/en-us/cli/azure/ext/azure-devops/artifacts/universal?view=azure-cli-latest#ext-azure-devops-az-artifacts-universal-publish

1. az login
2. az artifacts universal publish --organization "https://dev.azure.com/ORG/" --feed "FEED_NAME" --name "ARTIFACT_NAME" --path . --version "1.2.3"


#### Installing an Azure agent on an Ubuntu machine

* https://docs.microsoft.com/en-us/learn/modules/host-build-agent/4-create-build-agent
* https://docs.microsoft.com/en-us/learn/modules/host-build-agent/
* https://docs.microsoft.com/en-us/azure/devops/server/admin/websitesettings?view=azure-devops-2020

1. Create PAT
   1. See: https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/prepare-permissions?view=azure-devops
   2. login to https://dev.azure.com/
   3. d

walinuxagent, didn't get it to work
See:
* https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/v2-linux?view=azure-devops
* https://docs.microsoft.com/en-us/azure/virtual-machines/extensions/agent-linux#installation
* https://github.com/Azure/WALinuxAgent

1. sudo apt install puppet
2. systemctl status walinuxagent
