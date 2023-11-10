# Contributing to Istio in Airbnb
This is the guidance for contributing to Istio in Airbnb. We want to ensure the contributions to the Istio repository not only meet the requisite technical requirements but also uphold the highest standards of quality in Airbnb.

## Writing Code
Here are the steps involved to write codes in this forked Istio repository:

### Set yourself up for development
We use Gerrit to internally review the commits made in this repository before creating PRs against the public repository.

* Set up Gerrit (see [Preparation](https://git.musta.ch/airbnb/airmesh/blob/production/CODE-REVIEW.md#preparation)).
* Clone this repository `git clone git@github.com:airbnb/istio.git`, make sure this is the origin repository by running `git remote -v`.
* Set upstream repository by `git remote add upstream git@github.com:istio/istio.git`.
* Run `git fetch --all` to fetch all commits from both the origin and the upstream.

### Setup Branches
Don't commit anything to `master` branch, instead, use feature branches (as described below). 
[Repo admins](https://gerrit.musta.ch/admin/groups/5,members) will periodically synchronize upstream master with Github and Gerrit master.

#### Feature Branch
For development purpose, we will use the feature branch:
- The branch should be named as `air-<your ldap name>-<something>`, e.g. air-edie-yang-inline-headers.
- Each commit in the feature branch should be reviewed in Gerrit before pushing PRs against the Istio upstream repository.
- Each commit in the feature branch should be cherry-picked into the unreleased release branch after review.
- Don't back-port commit into a release branch that has been released.
- [TODO] if merge into upstream:
- [TODO] if not get merged into upstream:

To create and develop on the feature branch, you may follow these steps:
1. run `git checkout master` or `git checkout <release branch>` to rebase on a clean branch.
2. run `git checkout -b air-<your ldap name>-<something>` to create your feature branch.
3. run `git push origin air-<your ldap name>-<something>` to push the branch to Github.
4. run `git push -o skip-validation gerrit HEAD:refs/heads/air-<your ldap name>-<something>` to push the branch to Gerrit.
5. Write your codes and run `git review mail -b air-<your ldap name>-<something>` to get review in Gerrit.
6. When the CL in Gerrit is merged, it will automatically get merged into the same branch in Github. In case it doesn't, there might be some issues in the Gerrit box, please start a thread in the team channel to check the logs in the Gerrit box and fix it.

#### Release Branch
For release purpose, we will use the release branch:
1. The branch should be named as `air-release-<Istio version>-airbnb<minor version>`, e.g. air-release-1.17.4-airbnb1.
2. The release owner will create a release branch for each scheduled Istio release.
3. Developers should cherry-pick their reviewed commits on the feature branch into this branch in order to get them released in Airbnb.

To create and develop on the release branch, you may follow these steps:
1. run `git checkout <Istio version>` to rebase on the Istio version to be released on.
2. run `git checkout -b air-release-<Istio version>-airbnb<minor version>` to create your feature branch.
3. run `git push origin air-release-<Istio version>-airbnb<minor version>` to push the branch to Github.
4. run `git push -o skip-validation gerrit HEAD:refs/heads/air-release-<Istio version>-airbnb<minor version>` to push the branch to Gerrit.
5. run `git cherry-pick <commit>` to cherry-pick the commit into the release branch if any.
5. run `git review mail -b air-air-release-<Istio version>-airbnb<minor version>` to get review in Gerrit.
6. When the CL in Gerrit is merged, it will automatically get merged into the same branch in Github. In case it doesn't, there might be some issues in the Gerrit box, please start a thread in the team channel to check the logs in the Gerrit box and fix it.

## Testing
### Unit Tests
- In adherence to best practices, all code changes must be accompanied by comprehensive unit tests.
- The unit tests should be meticulously designed to cover all aspects of the code's functionality and to rigorously validate its correctness.

### End-to-End (e2e) Test
To ensure comprehensive test coverage, it is essential to establish an end-to-end (e2e) test environment that accounts for the unique scale and shape of Airbnb. E2E test should be designed and added during development whenever possible and also post-development if there is regression caught later. You may choose one of the following options for making e2e testing:
  - [meshctl](https://git.musta.ch/airbnb/airmesh/tree/production/airmesh/meshctl)(standalone cluster)
  - [mesh-e2e](https://git.musta.ch/airbnb/airmesh/tree/production/airmesh/mesh-e2e)
  - A repeatable manual test within the test mesh, please provide a runbook/gist for it.

## Change Description
When submitting a code change, provide a concise and clear description that articulates the purpose, significance, and intended outcomes of the change.
- Elaborate on the reasons why the change is necessary and the specific goals it aims to achieve.
- Outline the verification process undertaken to ensure that the change aligns with its intended purpose and meets the quality standards.
- Explicitly specify the functional areas impacted by the change, such as dataplane, control plane, security, observability, or network.

Here is a CL description template:
```
[CL title]istio: some change

[What does this change do]...

[Why is the change]...

[What areas are impacted by this change]...(control plane, data plane...)

[How to test]...

[Rollout strategy]...(link to the design doc)
```
## Change Rollout Strategy
To ensure the change is rolled out safely, it's essential to provide a rollout strategy.
  - Provide detailed instructions on how to enable the change.
  - Clearly define the specific conditions or scenarios in which the change will come into effect.
  - Explain the methodology for verifying the expected behavior and performance of the rollout.
  - Outline the necessary steps for rolling back the change if it does not perform as intended.
  - As a recommended practice, introduce a feature flag for your change whenever feasible to be able to disable the change without a rollback.

## Change Approval
- All code changes must undergo a rigorous review process and receive approval from at least two Service Mesh team members. 
- A +2 vote is required for merging the changes.