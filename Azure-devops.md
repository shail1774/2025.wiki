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