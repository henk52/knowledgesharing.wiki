# Azure devops quick notes

# ?

## Artifacts

* https://docs.microsoft.com/en-us/cli/azure/ext/azure-devops/artifacts/universal?view=azure-cli-latest#ext-azure-devops-az-artifacts-universal-publish

1. az login
2. az artifacts universal publish --organization "https://dev.azure.com/ORG/" --feed "FEED_NAME" --name "ARTIFACT_NAME" --path . --version "1.2.3"


#### Installing an Azure agent on an Ubuntu machine

* https://docs.microsoft.com/en-us/learn/modules/host-build-agent/4-create-build-agent
* https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/v2-linux?view=azure-devops
* https://docs.microsoft.com/en-us/azure/devops/server/admin/websitesettings?view=azure-devops-2020

1. Create PAT
   1. See: https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/prepare-permissions?view=azure-devops
      * and/or 'Create a personal access token' in https://docs.microsoft.com/en-us/learn/modules/host-build-agent/4-create-build-agent
   2. login to https://dev.azure.com/YOUR_ORG
   3. Click on the 'User Setting' icon in the top right corner
   4. Click 'Personal Access Token'
      * Click: 'Show all scopes' at the bottom of the PAT window.
      * Name: build-agent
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
