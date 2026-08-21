# Contributing

Ansible role that builds Redis (and Redis Sentinel) from source and configures it as a system service.

## Development setup

See [AGENTS.md](AGENTS.md#commands) for build/test/lint commands — not repeated here.

## Opening a PR

Use this repo's PR template — link the ticket (or state why there isn't one) and describe how the
change was verified.

## Before you open a PR

- [ ] `ansible-playbook --syntax-check` passes for the affected `test/*.yml` playbooks
- [ ] The relevant Test Kitchen suite passes locally (`bundle exec kitchen test`), if Vagrant is available
- [ ] Docs (`README.md`/`AGENTS.md`) updated if this changes role variables, supported platforms, or how the role is used
