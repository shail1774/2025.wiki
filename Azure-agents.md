Azure agents# Azure DevOps pipeline agents are configurable components that execute pipeline jobs, with numerous parameters and options available for both Microsoft-hosted and self-hosted agents.

Common Agent Configuration Parameters
pool: Specifies the agent pool (for example, Microsoft-hosted like ubuntu-latest, windows-latest or a custom self-hosted pool).

text
pool:
  vmImage: 'ubuntu-latest'
or

text
pool: MySelfHostedPool
demands: Set requirements that an agent must satisfy (such as specific software, environment variables, or capabilities).

text
pool:
  name: MyPool
  demands:
    - npm
    - Agent.Version -gt 2.115.0
agent specification: Define which type or specific agent to run the job (by name, capabilities, etc.).

Agent Pools and Capabilities
Specify agent pools in the pipeline (pool:).

Configure user-defined capabilities and system capabilities for self-hosted agents via the Azure DevOps UI (Agent Pools > Agents > Capabilities tab).

You can filter jobs to only run on agents with specific capabilities.

Runtime/Template Parameters
Azure DevOps allows runtime parameters (in YAML) to control agent pool selection or other options:

text
parameters:
- name: agentPool
  type: string
  default: 'Default'

jobs:
- job: build
  pool: ${{ parameters.agentPool }}
  steps:
    - script: echo Building on ${{ parameters.agentPool }} agent
This lets users specify or change the agent pool when queuing the pipeline.

CLI and Environment Variables
You can configure and query agents using the Azure DevOps CLI (az pipelines agent list, az pipelines pool list) and set agent-specific options during registration.

Agent-specific environment variables are available as predefined pipeline variables, useful for scripting and conditional steps