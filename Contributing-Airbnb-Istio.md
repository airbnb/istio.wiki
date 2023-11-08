# Contributing Airbnb Istio Guidance

* Must be +2 approved by two AirMesh team members
* Must have a clear change description on
* Why is the change?
* What does the change do?
* How was the change verified?
* Must have unit tests
* Must have an e2e test setup to gain enough coverage in either:
  * meshctl(standalone cluster)
  * mesh-e2e
* Reusable test setup in test mesh(manifests scripts)
* Must have a rollout strategy README filed out:
* How to enable the change, what situation will the change take effect
* What functionality area are affected by this change
* Dataplane or controlplane, security? observability? network?
* How to verify if the rollout is working as expected
* How to rollback if the change is not doing well
* Add a feature flag to easily disable whenever possible
