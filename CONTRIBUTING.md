# Contributing

`main` should always work. Every change reaches it through a pull request.

## Making a change

1. Find or open an issue that describes the problem.
2. Update `main` and create a branch:

   ```shell
   git switch main
   git pull
   git switch -c feat/short-description
   ```

3. Make small, focused commits.
4. Push the branch and open a pull request that says `Closes #<issue number>`.
5. Fix any failed checks and respond to the review.
6. The project owner approves the change and squash merges it.

## Branch names and commit messages

Commit messages and pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/): `type: short description`. The pull request title becomes the commit message on `main`.

| Type | Use it for | Example branch |
|---|---|---|
| `feat` | New behaviour | `feat/incident-api` |
| `fix` | A bug fix | `fix/empty-log-result` |
| `docs` | Documentation only | `docs/setup-guide` |
| `test` | Tests only | `test/simulator-seed` |
| `ci` | GitHub Actions | `ci/python-checks` |
| `chore` | Setup and maintenance | `chore/update-dependencies` |

## Rules

- Use made-up data only. Never add employer, client or personal data.
- Never commit passwords, tokens or API keys. If you do, revoke the secret first: deleting it in a later commit does not remove it from the history.
- Report test results as they happened, including failures and anything not tested.
- Label AI reviews as AI. They do not count as a human review.
