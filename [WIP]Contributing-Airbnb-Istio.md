# Formal Developer Coding Standard for Istio Repo

## Writing Codes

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