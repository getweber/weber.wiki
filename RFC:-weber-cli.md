# Overview
weber is a powerful tool, but is limited in the meaning that it requires forking from it and merging continuously to get updates.

One such place where such a model existed is `ember-app-kit` (EAK) which became obsolete and partially transformed into `ember-cli`. The main difference is that `ember-cli` is an external tool that manages a partial source tree containing only the app-specific logic, with all the scaffolding hidden away at its own core.

# General Requirements

1. weber-cli should be easily installable or updatable via `pip`: `pip install -U weber`
2. weber-cli should manage apps using a different virtualenv than the one it was installed in (leveraging the same `.env` trick we employ today
3. weber-cli apps should be modular, with people only opting out with what they want

# Workflow Example

```bash
$ weber new myapp
$ cd myapp
$ weber testserver
...
$ weber deploy --dest production
```