# Triggers

Azure DevOps pipelines support multiple trigger types and offer flexible options to control when and how a pipeline runs. Triggers can be configured either in the pipeline YAML file or through the classic editor.

Main Trigger Types
Continuous Integration (CI) Trigger: Runs the pipeline on every push or commit to branches. Use the trigger keyword in YAML.

Pull Request (PR) Trigger: Runs the pipeline on PR creation or updates targeting specific branches. Configure with the pr keyword.

Scheduled Trigger: Runs the pipeline at specified times (cron syntax), regardless of repository changes. Use the schedules section.

Pipeline/Resource Trigger: Runs a pipeline when another pipeline completes or updates a resource (like a container or package).

Manual Trigger: Runs only when triggered manually by the user (e.g., via the UI or REST API).

Path/Branch/Tag Filters: Additional options to restrict triggers to specific files, branches, or tags.

YAML Examples
Continuous Integration (CI)
text
trigger:
  branches:
    include:
      - main
      - release/*
  paths:
    include:
      - src/*
    exclude:
      - docs/*
Pull Request (PR)
text
pr:
  branches:
    include:
      - dev
Scheduled Trigger
text
schedules:
  - cron: "0 0 * * 0"
    displayName: Weekly Sunday Run
    branches:
      include:
        - main
    always: true
Pipeline Completion
text
resources:
  pipelines:
    - pipeline: Build
      source: build-pipeline
      trigger: true
Additional Options
trigger: none disables CI triggers completely.

Resource triggers support tags, stage filters, and more to fine-tune automation.

Filters let you include/exclude specific branches, paths, tags, or even stages within a pipeline.

Azure DevOps triggers can be tailored to complex workflows and multi-stage delivery pipelines, supporting event-driven automation for both classic and YAML pipelines.

# Azure Agents

Azure agents# Azure DevOps pipeline agents are configurable components that execute pipeline jobs, with numerous parameters and options available for both Microsoft-hosted and self-hosted agents.

Common Agent Configuration Parameters pool: Specifies the agent pool (for example, Microsoft-hosted like ubuntu-latest, windows-latest or a custom self-hosted pool).

text pool: vmImage: 'ubuntu-latest' or

text pool: MySelfHostedPool 

demands: Set requirements that an agent must satisfy (such as specific software, environment variables, or capabilities).

text pool: name: MyPool 

demands: 
- npm 
- Agent.Version -gt 2.115.0 
agent specification: Define which type or specific agent to run the job (by name, capabilities, etc.).

Agent Pools and Capabilities Specify agent pools in the pipeline (pool:).

Configure user-defined capabilities and system capabilities for self-hosted agents via the Azure DevOps UI (Agent Pools > Agents > Capabilities tab).

You can filter jobs to only run on agents with specific capabilities.

Runtime/Template Parameters Azure DevOps allows runtime parameters (in YAML) to control agent pool selection or other options:

text parameters:

name: agentPool type: string default: 'Default'
jobs:

job: build pool: ${{ parameters.agentPool }} steps:
script: echo Building on ${{ parameters.agentPool }} agent This lets users specify or change the agent pool when queuing the pipeline.
CLI and Environment Variables You can configure and query agents using the Azure DevOps CLI (az pipelines agent list, az pipelines pool list) and set agent-specific options during registration.

Agent-specific environment variables are available as predefined pipeline variables, useful for scripting and conditional steps