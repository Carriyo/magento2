# Magento 2 module

## Rules shared by every Carriyo repository

Read [`docs/engineering-rules.md`](docs/engineering-rules.md) before you create a branch, commit, merge, change an API or call a hosted API. It holds the rules for Fibery items, branches, merges, commit subjects, secrets, changes that clients can see, and API testing. It is a copy: change it in the `Carriyo/skills` repository, never here.

**Branch flow in this repository:** this is a product repository, so a change to the module needs a Fibery item. It has no `dev`, `test` or `release` branch: a change goes to `master` with a pull request, and a version of the module is released with a tag on `master` and published when a product release closes. A change to a document needs no item.
