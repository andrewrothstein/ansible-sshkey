andrewrothstein.sshkey
=========
![Build Status](https://github.com/andrewrothstein/ansible-sshkey/actions/workflows/build.yml/badge.svg)

Installs a CA certificate, a host certificate, and a host private key onto the target hosts filesystem

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.sshkey
  src: https://github.com/andrewrothstein/ansible-sshkey.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-sshkey/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.sshkey
```

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - role: andrewrothstein.sshkey
      sshkey_pki_dir: ~/super-secret/my-cluster-pki
      sshkey_target_dir: /etc/target-app
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
