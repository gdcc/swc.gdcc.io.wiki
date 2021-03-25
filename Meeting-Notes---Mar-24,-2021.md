# Meeting Notes - Mar 24, 2021

## Agenda

* Core team, regular meetings, Slack channel
* [Project HERMES is now official](https://groups.google.com/g/dataverse-community/c/U_dwx-XXb7s/m/yJ9P8HxuBgAJ) ([some slides](http://talks.bertuch.name/hermes-20210326))
* [PR for guidelines on research code](https://github.com/IQSS/dataverse/pull/7717)
* Development topics: codemeta and git integration
* Adding software licenses: a license review, and how to
* Alternative for "replication data" label
* Updating the website, add subgroup paragraphs

## Resources

* [Software management Plan (and checklist) by the Software Sustainability Institute](https://www.software.ac.uk/software-management-plans)
* [DDI SDTL - Structured Data Transformation Language](https://ddialliance.org/products/sdtl/1.0)
* [RDA FAIR for Research Software WG](https://www.rd-alliance.org/groups/fair-research-software-fair4rs-wg)
* [RDA/FORCE11 Software Source Code Identification WG](https://www.rd-alliance.org/groups/rdaforce11-software-source-code-identification-wg)
* [Software Metadata Extraction Framework: A command line interface for automatically extracting relevant information from readme files.](https://github.com/KnowledgeCaptureAndDiscovery/somef)

## Attendees

Genevieve, Ana, Dorothea, Oliver, Slava, Danny, Tom, Julian

## Minutes

* Core SWC team (attendees)
* Regular meeting - once every two weeks. Create a new poll.
* Oliver ([slides](https://github.com/gdcc/swc.wgs.gdcc.io/wiki/))
    * Goal: Automated software depositing
    * Integration with Invenio and Dataverse
    * CI/CD to push releases to Dataverse
    * Will use likely Python (potentially pyDataverse)
    * Possible implementation: [XSLT](https://www.w3.org/TR/xslt/)
* Git integration (DV pulls repository based on a link)
    * GUI text field to import git repo - create an issue?
    * [K8S + Dataverse](https://k8s-docs.gdcc.io), [EOSC Synergy v5.3 branch](https://github.com/EOSC-synergy/dataverse-kubernetes/tree/5.3)
* Codemeta
    * Agree on metadata block (define fields) - need to agree/discuss
    * codemeta PR potentially as part of Hermes
* Licenses (create selection) - need to discuss
    * Option 1: licenses for software (5-7 licenses to choose from)
    * Option 2: use existing resources ([SPDX](https://github.com/spdx/license-list-data)) for licenses 
* Reproducible vs reusable vs transparent data, [talk](https://www.youtube.com/watch?v=bnbCIcfkyVw)
  
