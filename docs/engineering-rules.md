# Carriyo engineering rules

These rules apply to every Carriyo repository. The rules of one repository are in its own `CLAUDE.md`, which can also name an exception to a rule here.

The source of this file is `shared/engineering-rules.md` in the `Carriyo/skills` repository, and every other repository holds a copy of it. Change the source and run `shared/sync-engineering-rules.sh`; never edit a copy.

## Fibery items

1. **A change that goes out in a release needs a Fibery item.** The scope of a release is read from the Fibery items in it and the branches linked to them. Product code needs an item before its branch is created. So does an infrastructure, Jenkins, test or documentation change that a release depends on.
2. **Other work does not need an item, and can always have one.** Examples are tooling, skills, demo material, website content, a documentation correction that changes no product behaviour, and a change to a rule file or another document in a product repository. Such a change does not wait for a release either: it follows the repository's branch flow for changes outside a release. Create an item whenever you want the work tracked. No rule here is a reason to leave an item out.

## Branches and merges

3. **Name the branch after its item.** Use `tsk-<id>-<slug>` for a task and `bug-<id>-<slug>` for a bug, in lower case. A branch without an item has a short lower-case name that says what it changes. Do not use prefixes such as `feat/`, `fix/` or `chore/`.
4. **Follow the branch flow of the repository.** Each repository states in its `CLAUDE.md` which branches a change passes before it reaches `master`. Not every repository uses every branch, and not every change is part of a release.
5. **The release manager builds `release`.** It is built from the branches that are signed off, so do not merge into `release` to get work released. A fix for a release that is in progress is made on the item's branch and merged into `release` only when the release manager agrees.
6. **Never push to `master`.** `master` changes when a release closes, or with a pull request merged by a person who has the right to update `master`.
7. **Merge with a merge commit and the subject git writes.** Do not squash, and do not pass `-m` to `git merge`. The release tooling reads the default subject (`Merge branch 'x' into y`) to know which branches are in a build. A pull request merged with a merge commit is also read correctly.
8. **Never rebase or force-push `master`, `release`, `test` or `dev`.** Only the release tooling rebuilds `release`, `test` and `dev`.
9. **Update your branch by rebasing it onto `master`.** Never merge `master`, `dev` or `test` into your branch: `dev` and `test` hold work that is not released. The release tooling also rebases a branch onto `master` when it builds a release, so before you continue work on a branch that was in a build, fetch and move your local branch to the remote one.

## Commits and pull requests

10. **Start the commit subject with the Fibery id and your first name** when the work has an item: `TSK-<id> | <Name> | <what changed>` or `BUG-<id> | <Name> | <what changed>`, with the id in capitals. Without an item, the subject is one plain sentence that says what changed.
11. **No AI tool is named as author or co-author.** Do not add `Co-Authored-By` lines or other mentions of an AI tool to a commit, a pull request title or a pull request description.
12. **Never commit a secret in plain text.** This covers keys, tokens, passwords and saved login sessions, in code, configuration, tests and documents. If you find one in a repository, tell the owner of the repository the key name, never the value.

## Changing existing code

13. **Fix code that breaks a rule when you work on it,** if the fix is small. The rules are this file and the repository's own rule files.
14. **State a change that clients can see.** A changed status code, field name, response shape or stored value is written in the Fibery item before the branch is merged, so that it reaches the release changelog.

## APIs, in every service

15. **New code: a create answers 200 with the created record.** A few older endpoints answer 201. Do not copy them, and do not change the status of an existing endpoint as a side effect of other work.
16. **New code: a record of another tenant answers 404,** the same as a record that does not exist.

## Calling the hosted APIs when you test

`<env>` below is `dev`, `test` or `demo`.

17. **Use your own test tenant.** Keep its credentials (API key, client id and client secret) in a file under `~/.secrets/carriyo/`, for example `<env>-tenants.json` keyed by tenant id. Never print them and never copy them into a repository.
18. **Get a token first.** Send `POST https://<env>-api.carriyo.com/oauth/token` with a JSON body that holds `client_id` and `client_secret`. This call takes no API key.
19. **Send these headers on every other call:** `Authorization: Bearer <token>`, `x-api-key` and `tenant-id`.
20. **A 403 that names an explicit deny comes from the authorizer, before the request reaches the service.** Check these first: the `tenant-id` header is the client's tenant, the client is active, the API key is a client key and not a key of the user interface, and the client has a grant for that endpoint. The `scope` in the token response does not show the grants.
