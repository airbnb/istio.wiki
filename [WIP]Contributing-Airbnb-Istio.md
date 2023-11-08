# Formal Developer Coding Standard for Istio Repo

## Writing Codes
### Code Review
We will review code internally using Gerrit before creating PRs against the public repository. After internal review, Gerrit will push changes to a feature branch into the GHE repo. We use these feature branches to create PRs against the public repository.

The following steps describe the process.

#### Branches for third-party repositories
The following branches will be in gerrit under public/<repo-name>:

* master: we do not commit to master except through upstream PRs. Repo admins will periodically synchronize upstream master with gerrit master.

* air-feature-<something>: we create all features on feature branches. We consider the head of a feature branch to be production-ready. Each commit on a feature branch should first be reviewed in Gerrit. Gerrit will push the reviewed commit to a Github. PRs against open source repositories use these feature branches.

* air-release-\<version\>-airbnb\<minor version\>: we create a release branch for each scheduled Istio release. Contributors should cherry-pick the commit on the feature branch into this branch in order to get released.

### Approval Process:
- All code changes must undergo a rigorous review process and receive approval from two AirMesh team members. A +2 vote is required for merging the changes into the Istio repository.

### Change Description:
- When submitting a code change, it is imperative to provide a concise and clear description that articulates the purpose, significance, and intended outcomes of the change.
- Elaborate on the reasons why the change is necessary and the specific goals it aims to achieve.
- Outline the thorough verification process undertaken to ensure that the change aligns with its intended purpose and meets the highest quality standards.

## Testing
### Unit Tests:
- In adherence to best practices, all code changes must be accompanied by comprehensive unit tests.
- The unit tests should be meticulously designed to cover all aspects of the code's functionality and to rigorously validate its correctness.

### End-to-End (e2e) Test Setup:
- To ensure comprehensive test coverage, it is essential to establish an end-to-end (e2e) test environment.
- You may choose one of the following options for conducting e2e testing:
  - meshctl (standalone cluster)
  - mesh-e2e
  - A reusable test setup within the test mesh, employing manifests scripts.

## Rollout Strategy
- The Rollout Strategy README must be diligently completed with the following information:
  - Provide detailed instructions on how to enable the change.
  - Clearly define the specific conditions or scenarios in which the change will come into effect.
  - Explicitly specify the functional areas impacted by the change, such as dataplane, control plane, security, observability, or network.
  - Explain the methodology for verifying the expected behavior and performance of the rollout.
  - Outline the necessary steps for rolling back the change if it does not perform as intended.

## Best Practice
- As a recommended practice, integrate a feature flag whenever feasible to facilitate the easy disabling or rollback of the new feature, if needed.

By adhering to and implementing these formal coding standards, you will ensure that your contributions to the Istio repository not only meet the requisite technical requirements but also uphold the highest standards of quality and professionalism.