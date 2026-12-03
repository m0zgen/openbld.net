---
slug: ansible-vault-in-five-minutes
title: "↗ Ansible Vault in Five Minutes"
date: 2026-12-03
authors: [sysadminkz]
tags: [ansible, vault, automation, cybersecurity]
description: "A quick guide to using Ansible Vault for securing sensitive data in your automation workflows."
---

![Ansible Vault in Five Minutes](images/ansible-vault-in-five-minutes.webp)

I use Ansible Vault to keep [benZine](2026-02-03-openbld-upgrade-benzine-infra.md) API tokens in an encrypted YAML file alongside my playbooks. Git stores the encrypted file, and Ansible unlocks it when I run a playbook with the vault password.

{/* truncate */}

## Update an existing token

From the ansible catalog, run:

```bash
ansible-vault edit vault/benzine-api-tokens.yml
```

Enter the vault password if prompted. Ansible opens a temporary plaintext copy in your editor. Change the token, save, and quit. Ansible encrypts the updated file again before writing it back.

To choose the editor for this run:

```bash
EDITOR=nano ansible-vault edit vault/benzine-api-tokens.yml
```

## Set it up for the first time

If the file doesn't exist yet, create it directly as an encrypted file:

```bash
mkdir -p vault
ansible-vault create vault/benzine-api-tokens.yml
```

The file holds ordinary YAML variables. This example uses a placeholder token and an illustrative variable name:

```yaml
benzine_api_token: "<your-api-token>"
```

If you already have a plaintext YAML file at that path, encrypt it in place:

```bash
ansible-vault encrypt vault/benzine-api-tokens.yml
```

## Load the tokens in a playbook

For a playbook at the repository root, add the vault file to the play's `vars_files`:

```yaml
- hosts: benzine
  vars_files:
    - vault/benzine-api-tokens.yml
```

Use `{{ benzine_api_token }}` wherever the play needs the token. If the playbook is named `deploy.yml`, run:

```bash
ansible-playbook deploy.yml --ask-vault-pass
```

## Two commands worth remembering

| Command | What it does |
| --- | --- |
| `ansible-vault view vault/benzine-api-tokens.yml` | Displays the decrypted YAML in your terminal. |
| `ansible-vault rekey vault/benzine-api-tokens.yml` | Changes the password used to encrypt the vault file. |

Commit the encrypted YAML and keep the vault password outside the repository. Vault protects secrets at rest. Use `no_log: true` on tasks whose output could expose the token, and keep it out of debug output.

* [Ansible Vault documentation](https://docs.ansible.com/projects/ansible/latest/vault_guide/vault.html)
