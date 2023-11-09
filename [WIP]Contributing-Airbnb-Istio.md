# Contributing Istio in Airbnb
This is the guidance for contributing Istio in Airbnb. We want to ensure the contributions to the Istio repository not only meet the requisite technical requirements but also uphold the highest standards of quality in Airbnb.

## Writing Codes
Here are the steps involved to write codes in this forked Istio repository:

### Set yourself up for development
We use gerrit to internally review the commits made in this repository before creating PRs against the public repository.

* Set up Gerrit (see [Preparation](https://git.musta.ch/airbnb/airmesh/blob/production/CODE-REVIEW.md#preparation))
* Clone this repository `git clone git@github.com:airbnb/istio.git`, make sure this is the origin repository.
* Set upstream repository by `git remote add upstream git@github.com:istio/istio.git`
* Run `git fetch --all` to fetch all commits from both the origin and the upstream.

### Setup Branches
Don't commit anything to `master` branch. Repo admins will periodically synchronize upstream master with GHE and gerrit master.

#### Feature Branch
For development purpose, we will use the feature branch:
1. The branch should be named as `air-<your ldap name>-<something>`, e.g. air-edie-inline-headers.
2. Each commit in the feature branch should be reviewed in gerrit before pushing PRs against the Istio upstream repository.
3. Each commit in the feature branch should be cherry-picked into the latest release branch after review.
4. Don't back-port commit into a release branch that has been released.


#### Release Branch
For release purpose, we will use the release branch:
1. The branch should be named as `air-release-<istio version>-airbnb<minor version>`, e.g. air-release-1.17.4-airbnb1.
2. The release owner will create a release branch for each scheduled Istio release.
3. Developers should cherry-pick their reviewed commits on the feature branch into this branch in order to get them released in Airbnb.


### Approval Process:
- All code changes must undergo a rigorous review process and receive approval from at least two Service Mesh team members. 
- A +2 vote is required for merging the changes.

### Change Description:
- When submitting a code change, it is imperative to provide a concise and clear description that articulates the purpose, significance, and intended outcomes of the change.
- Elaborate on the reasons why the change is necessary and the specific goals it aims to achieve.
- Outline the thorough verification process undertaken to ensure that the change aligns with its intended purpose and meets the quality standards.

## Testing
### Unit Tests:
- In adherence to best practices, all code changes must be accompanied by comprehensive unit tests.
- The unit tests should be meticulously designed to cover all aspects of the code's functionality and to rigorously validate its correctness.

### End-to-End (e2e) Test Setup:
To ensure comprehensive test coverage, it is essential to establish an end-to-end (e2e) test environment. You may choose one of the following options for conducting e2e testing:
  - [meshctl](https://git.musta.ch/airbnb/airmesh/tree/production/airmesh/meshctl)(standalone cluster)
  - [mesh-e2e](https://git.musta.ch/airbnb/airmesh/tree/production/airmesh/mesh-e2e)
  - A repeatable manual test within the test mesh, please provide a runbook/gist for it.

## Rollout Strategy

  - Provide detailed instructions on how to enable the change.
  - Clearly define the specific conditions or scenarios in which the change will come into effect.
  - Explicitly specify the functional areas impacted by the change, such as dataplane, control plane, security, observability, or network.
  - Explain the methodology for verifying the expected behavior and performance of the rollout.
  - Outline the necessary steps for rolling back the change if it does not perform as intended.

## Best Practice
- As a recommended practice, integrate a feature flag whenever feasible to facilitate the easy disabling or rollback of the new feature, if needed.

