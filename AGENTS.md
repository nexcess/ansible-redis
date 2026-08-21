# ansible-redis

Ansible role that builds Redis (and Redis Sentinel) from source and configures it as a system service.

## Architecture in a paragraph

Distro-packaged Redis is usually stale or version-locked to the OS, so this role compiles a
chosen `redis_version` from source instead, giving full control over version and build options
(including 32-bit builds). It's a single role that plays two distinct configurations depending
on the `redis_sentinel` variable: `tasks/server.yml` sets up a Redis server (standalone or
replicating via `redis_slaveof`), while `tasks/sentinel.yml` sets up a Sentinel instance
monitoring one or more masters — the two are mutually exclusive per play, so a
master/slave/Sentinel topology is built by applying this same role multiple times with
different variables. `tasks/main.yml` orchestrates the shared pipeline: validate variables,
download and checksum-verify the source tarball (or accept a local `redis_tarball`), install
build dependencies, compile and install, then hand off to the server or Sentinel branch, tagged
`download`/`install`/`config` for selective runs. Service unit templates are selected per
`ansible_os_family` with a `default/` fallback, and per init system (SysV vs. systemd) via
`ansible_service_mgr`. The role declares no Galaxy dependencies (`meta/main.yml`) and is
self-contained.

## File map

```
.travis.yml        # CI: syntax-check + integration runs against test/*.yml (see Commands)
.kitchen.yml        # Test Kitchen (Vagrant) scenarios for local multi-OS verification
defaults/
  main.yml          # ~60 user-tunable role variables, documented in README's Role Variables section
handlers/
  main.yml          # restart handlers for redis-server and Sentinel, notified by config changes
meta/
  main.yml          # Galaxy metadata: supported platforms, no role dependencies
tasks/
  main.yml          # entry point: check_vars -> download -> dependencies -> install -> server|sentinel -> local_facts
  check_vars.yml    # fails the play if a required checksum is missing for the Ansible/version combo in use
  download.yml      # fetches (or copies, if redis_tarball is set) and checksum-verifies the source tarball
  dependencies.yml  # build toolchain per ansible_os_family (Debian/RedHat/Suse), plus 32-bit variants
  install.yml       # compiles Redis, creates the redis user/dirs, runs `make install`
  server.yml        # standalone/replicated Redis: init/systemd unit, config file, log/pid dirs, start
  sentinel.yml      # Sentinel counterpart of server.yml
  local_facts.yml   # writes /etc/ansible/facts.d/redis.fact when redis_local_facts is true
templates/
  Debian/, RedHat/, default/   # OS-specific service unit templates, selected via with_first_found
  etc/                          # tmpfiles.d and facts.d templates, deployed to matching system paths
  redis.conf.j2, redis_sentinel.conf.j2, redis.init.conf.j2   # rendered config files
test/
  test_server.yml, test_sentinel.yml, test_all.yml   # Travis playbooks (standalone, Sentinel, full replication topology)
  integration/      # Test Kitchen suites (default, logfile, sentinel, checksum, service-name), each with serverspec
vars/
  main.yml          # sha1 checksum table per Redis version, used for checksum verification on Ansible 2.x
```

## Commands

CI (`.travis.yml`, runs against Ansible 1.9.4 and latest):
```bash
ansible-playbook -i localhost, test/test_server.yml --syntax-check
ansible-playbook -i localhost, test/test_sentinel.yml --syntax-check
ansible-playbook -i localhost, test/test_server.yml --connection=local --sudo
ansible-playbook -i localhost, test/test_sentinel.yml --connection=local --sudo
ansible-playbook -i localhost, test/test_all.yml --connection=local --sudo
```

Local multi-OS verification (Test Kitchen + Vagrant, `.kitchen.yml`):
```bash
bundle install
bundle exec kitchen test              # all suites x all platforms
bundle exec kitchen test default-ubuntu-1404   # one suite/platform
```

No `ansible-lint` or `yamllint` config is present in this repo — don't assume either runs in CI.

## Conventions

- `redis_sentinel: true` switches a host from the server branch to the Sentinel branch; it does
  not run both. Build a Sentinel-monitored deployment by applying the role again with different
  variables on different hosts (or multiple times on one host with different `redis_port`s, as
  `test/test_all.yml` does).
- Checksum verification behaves differently by Ansible major version: Ansible 1.x only supports
  sha256 and requires the caller to supply `redis_checksum` by hand; Ansible 2.x looks up a sha1
  from the `redis_checksums` table in `vars/main.yml` unless `redis_checksum` is overridden. Adding
  a new Redis version means adding its sha1 to that table — the generation command is in the
  file's own header comment.
- OS-specific templates (init scripts, systemd units) follow a `with_first_found` fallback: an
  `{{ ansible_os_family }}/` template if one exists, else `default/`. Add a new OS override by
  dropping a same-named template in a new `ansible_os_family` subdirectory.

## See also

- [README.md](README.md) — installation and example playbooks (single node, replication, Sentinel)
