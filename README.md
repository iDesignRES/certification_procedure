# Certification procedure

This repository provides the certification procedure for models developed in the Horizon Europe project [iDesignRES](https://idesignres.eu/).
The procedure is described in deliverable [D1.3 *Certification procedures for multi-physics component modules*](iDesignRES_Deliverable1_3.pdf).
It is designed for iDesignRES models, but it can also be used by other projects and after the end of iDesignRES.

The repository turns the forms in the annex of D1.3 into issue templates for GitHub and GitLab.
The certification of a model can then be carried out and documented in the model's own repository.

## Content

| File | Content |
| ---- | ------- |
| [`iDesignRES_Deliverable1_3.pdf`](iDesignRES_Deliverable1_3.pdf) | Deliverable D1.3 with the full description and motivation of each requirement. |
| [`certification_form.docx`](certification_form.docx) | Word version of the certification form (D1.3, Section 5.2) and the expanded checklist (D1.3, Section 5.3), for example for a signed record. |
| [`issue_templates/github/`](issue_templates/github/) | Issue templates for GitHub, including the YAML header GitHub requires. |
| [`issue_templates/gitlab/`](issue_templates/gitlab/) | The same issue templates for GitLab, without YAML header and with a quick action that sets the label. |

Each folder contains two templates:

- **`certification_form.md`**: the summary certification form.
  It records the certified version and commit, and one checkbox and comment per checklist item.
- **`expanded_reviewer_checklist.md`**: the detailed checklist for the reviewer.
  It breaks each checklist item into the individual questions of D1.3, Section 5.3.

Item 1.1 *Publication platform* is not part of the templates, as using them on GitHub or GitLab already implies it.

## The certification procedure

The certification follows two steps, and a model is only certified if both are satisfied:

1. **Quality**: verification of the platform, documentation, coding standards, robustness of the code, automated testing, versioning and compatibility, and input data processing (items 1.1 to 1.7).
2. **Identification of unexpected or deviating model results**: stress testing in a minimum viable case and examples that check for deviating model results (items 2.1 and 2.2).

### What this implies for model developers

A model has to satisfy the following requirements to be certified.
The details are given in Section 2 of D1.3.

| Item | Requirement |
| ---- | ----------- |
| 1.1 Publication platform | Code and required input data are openly accessible without registration and under an open-source license, on a platform with version control, issue tracking and code review (*e.g.*, GitHub or GitLab). All text on the platform, including issues, merge requests and commits, is written in English. |
| 1.2 Documentation | A person skilled in the art can use the model. The documentation contains a quick-start guide for the installation, an example with a detailed description of the input data, a verbose and mathematical description of the approach, links to the data used, and a description of the methodology with references to the literature. The documentation is under version control. |
| 1.3 Coding standards | The code is structured and understandable, has docstrings at least for the exported functions, and follows a coding style (*e.g.*, Blue style for Julia or PEP 8 for Python). |
| 1.4 Robustness of code | The code copes with errors during execution, gives meaningful error messages, and checks input data automatically to avoid infeasible input. |
| 1.5 Automated testing | Tests run in the Continuous Integration (CI) and include a minimum viable case, tests of the expected behaviour, and tests with unusual input. The code coverage is sufficient, with at least 80 % as a rule of thumb. |
| 1.6 Versioning and compatibility | The model is versioned, ideally following [SemVer](https://semver.org/), and specifies compatibility requirements for all dependencies. |
| 1.7 Input data processing | The processing of input data is documented, including the source data and its units, and uses the primary source. |
| 2.1 Stress testing | The component is stress tested in a minimum viable case. A model that is sampled by the system assembly tool provides a compliant sampling function. |
| 2.2 Check for deviating model results | Examples cover all features of the model and allow users to vary the parameters to check for deviating results. A model that is sampled complies with the system assembly tool. |

Following these requirements from the start of development, for example by documenting the code as it is written, makes the certification easier.

### Who certifies

- The certification is carried out by an independent reviewer, that is not the developer of the model, in cooperation with the developers.
- Within iDesignRES, SINTEF Energy Research performed the quality step.
  The identification step is performed by the developers and documented for the later certification.
- A first review usually points out the improvements required for certification.
  Once these are completed, a final review decides whether the model is certified.

### Validity

- A certification applies to a specific version of a model.
  The templates therefore record both the version and the commit.
- The certification should be repeated for major changes, that is an increase of the MAJOR version in SemVer, or of the left-most non-zero number for versions below 1.0.0.
- A repeated certification can be done within the developing institution, but not by the person who developed the change.

## Using the issue templates

### Installation

Copy the templates into the repository of the model that is certified:

- **GitHub**: copy the files from [`issue_templates/github/`](issue_templates/github/) into `.github/ISSUE_TEMPLATE/` on the default branch.
  The templates then appear when opening a new issue.
- **GitLab**: copy the files from [`issue_templates/gitlab/`](issue_templates/gitlab/) into `.gitlab/issue_templates/` on the default branch.
  The templates then appear in the *Description* dropdown when creating a new issue.

Both versions add the label `certification` to the issue.
Create this label in the model repository first, as neither platform applies a label that does not exist.

### Workflow

1. Open an issue with the **iDesignRES expanded reviewer checklist** for the version to be certified, and fill in the version and commit.
2. The reviewer goes through the questions and ticks the satisfied ones.
   Required improvements are discussed in the issue and implemented in pull or merge requests that reference it.
3. Once all items are satisfied, open an issue with the **iDesignRES certification form** for the same version and commit, and tick the items with a short comment each.
   This issue is the record of the certification.
4. Optionally, fill in and sign the [Word form](certification_form.docx) as a formal record outside the repository.
