Crypto-currencies must be particularly secure and resilient. To accomplish this, code should be simple, well-documented, and well-organized. To ensure that this condition is met during development of this project, we will enforce some rules during development.
* All new code must have corresponding unit tests. We will choose a reasonable coverage value shortly after beginning development and enforce this on pull requests.
* All public methods/types must have documentation. See [Effective Go](https://golang.org/doc/effective_go.html#commentary).
* All new code must be written on a separate branch and must be reviewed by at least one other team member before being merged. 

## Branch Naming Convention
Branch names must be of the form `<issue number>-<issue title>`.
For example, issue 1 is development on the Cumulus Peer, so it's branch name is `1-cumulus-peer`.