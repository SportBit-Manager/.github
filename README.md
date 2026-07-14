# .github

This is SportBit's special organization repository. GitHub uses it to provide
**org-wide defaults** to every repository that does not define its own.

## What's in here

| Path | Purpose |
| --- | --- |
| `profile/README.md` | The public profile shown on the [organization page](https://github.com/). |
| `.github/ISSUE_TEMPLATE/` | Default issue forms (feature request & bug report) and their `config.yml`. |
| `.github/PULL_REQUEST_TEMPLATE.md` | Default pull request template. |

## How the defaults work

A repository only falls back to these files when it does **not** ship its own
equivalent. As soon as a repository adds, for example, its own
`.github/ISSUE_TEMPLATE/`, that local version takes over for issues while the
other defaults here still apply.

To change a default for the whole organization, edit the relevant file in this
repository.
