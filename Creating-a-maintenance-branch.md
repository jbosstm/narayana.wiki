The new Narayana [releases](../wiki/Narayana-Release-Process) are issued from the [`master`](https://github.com/jbosstm/narayana/tree/master/) branch.

But Narayana provides some maintenance branches as well (e.g. [`5.9`](https://github.com/jbosstm/narayana/tree/5.9)). This wiki documents steps which are needed to be done for newly created maintenance branch.

## Changes in release scripts

* only `narayana` repository should be released. Remove all other repositories from the release plan (e.g. `quickstart`, `performance`, ...). See the PR at https://github.com/jbosstm/narayana/commit/bac79b25ec013f6d19e476323bdbe3ccf0ca5418
* change the `pre-release.sh` script (https://github.com/jbosstm/narayana/blob/5.10.5.Final/scripts/pre-release-vars.sh#L1) for the `BRANCH` contains the name of the maintenance branch which is created
* remove generating of the web pages for the maintenance branch. The `ant` command should avoid the `web` target. See how the script may be adjusted here https://github.com/jbosstm/narayana/commit/a155fa429ab8db18f555048be65bd73b9dfca6fa