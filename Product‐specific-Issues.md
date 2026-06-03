# Product-specific issues

> [!NOTE]
> This section is for the core team only!

When product-specific issues are reported upstream, you must create a corresponding tracking ticket in the [JBTM issue tracker](https://issues.redhat.com/projects/JBTM).
Please fill out as many relevant fields as possible, specifically:

- *Affects Version/s*: The version where you found the issue.
- *Fix Version/s*: Leave this field blank, the engineer who fixes the issue will set the correct version when the PR is merged.
- *Component/s*: The components relevant to the problem.

Don't forget to indicate which version of Narayana, Java and Maven you are using.

Additionally, for more involved items of work, if you are able to estimate the work required to fix the issue or RFE please provide, as best you can, details using the following fields:

- *Original and Remaining Estimate* for estimating resources
- *Estimated Difficulty* for estimating complexity

When the GitHub Pull Request has passed all relevant CI checks and has been approved by a reviewer the code can be merged.
Once merged the issue must be updated in the issue tracker:

1. Press the `Pull Request Closed` button (the status will automatically be set to `Done`).
1. If the `Fix Version/s` is not set to `<major_version+1>.next`, set the `Fix Version/s` field to `<version>.next`.
   Note that this step is vital since the release process only includes issues in the `Done` state and with the correct `<version>.next` field, otherwise your fix will not be included in the next release.
   Note that if you merge to a branch other than main please ensure that it is a maintenance release (or, in some cases, a topic branch).
   The release coordinator will update this `Fix Version` field to correspond with the actual version being released.
   The release coordinator will also move the status of the issue to `Closed` once it's included in a release.
1. Sanity check that the other fields have been filled in correctly (although these are normally set when the issue is created):
1. Please provide meaningful release notes so that potential users can see, at a glance, what new things can be expected from the release that contains the fix.