---
name: iDesignRES expanded reviewer checklist
about: Detailed checklist for the reviewer certifying a given version of a model or modelling framework (D1.3, Section 5.3).
title: "iDesignRES certification review: "
labels: certification
assignees: ''
---

# iDesignRES certification

The following reports the certification status of a given version of a model/modelling framework.

<!--
Fill in the version and the commit hash that is reviewed.
Tick a question once it is satisfied, and tick the main item once all of its questions are satisfied.
Use the comments of this issue to discuss required improvements with the developers.
-->

## Model information

| Field      | Value |
|------------|-------|
| Version    |       |
| Commit     |       |

## Expanded checklist for reviewer

- [ ] **1.2 Documentation**
  - [ ] 1.2.1 Is the code documented sufficiently (for a person skilled in the art to use the model)?
  - [ ] 1.2.2 Does it contain a quick-start guide for the installation procedure?
  - [ ] 1.2.3 Does it contain an example with a detailed description of the input data?
  - [ ] 1.2.4 Does it contain a verbose and mathematical description of the approach?
  - [ ] 1.2.5 Does it contain links to the data used?
  - [ ] 1.2.6 Does it contain a description of the methodology used with reference to existing literature?

- [ ] **1.3 Coding standards**
  - [ ] 1.3.1 Is the code structured and understandable?
  - [ ] 1.3.2 Are docstrings included (at least) for the exported functions?
  - [ ] 1.3.3 Does the code follow an internal coding style?

- [ ] **1.4 Robustness of code**
  - [ ] 1.4.1 Is the code able to cope with errors during execution?
  - [ ] 1.4.2 Does the model provide automatic input data checks to avoid infeasible input?

- [ ] **1.5 Automated testing**
  - [ ] 1.5.1 Does the model include automated testing in the Continuous Integration (CI)?
  - [ ] 1.5.2 Do the tests include a minimum viable case?
  - [ ] 1.5.3 Do the tests check for expected behaviour?
  - [ ] 1.5.4 Do the tests utilize weird input to understand if the program crashes?
  - [ ] 1.5.5 Is the code coverage sufficient?

- [ ] **1.6 Versioning and compatibility**
  - [ ] 1.6.1 Does the model have versioning (ideally following SemVer)?
  - [ ] 1.6.2 Does the model include compatibility requirements for all dependencies?

- [ ] **1.7 Input data processing**
  - [ ] 1.7.1 Does the model document the input data processing (if any)?
  - [ ] 1.7.2 Does it describe the source data (e.g., the units used)?
  - [ ] 1.7.3 Does it use the primary source data?

- [ ] **2.1 Stress testing**
  - [ ] 2.1.1 Is the component implemented and stress tested in a minimum viable case?
  - [ ] 2.1.2 If the module is sampled, is a sampling function provided for the system assembly tool?

- [ ] **2.2 Check for deviating model results**
  - [ ] 2.2.1 Does the model provide examples that check for deviating model results?
  - [ ] 2.2.2 If the module is sampled, is it in compliance with the system assembly tool?
