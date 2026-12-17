# Twenty's own CI, switched off for this copy

These are the GitHub Actions workflows and the Dependabot config from the original Twenty repository.
GitHub only runs workflows that are in `.github/workflows/`, so moving them here turns them off.

They were moved because, in this repo, they would:
- run on every push and on schedules (7 are scheduled), using up your GitHub Actions minutes;
- fail, because they need Twenty's own secrets and infrastructure;
- (Dependabot) open dependency-update pull requests automatically.

The only active workflow is `.github/workflows/deploy-railway.yaml`.
To turn one of these back on, move it back into `.github/workflows/`.
