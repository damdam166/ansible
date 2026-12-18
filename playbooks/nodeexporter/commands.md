# Commands to use to make it work

For ansible.

## install requirements

```bash
cd ansible/
ansible-galaxy install -r playbooks/nodeexporter/requirements.yml
```

## Launch

```bash
cd ansible/
ansible-playbook -extra-vars="ansible_sudo_pass=CHANGEME_IF_NEEDED" \
    playbooks/nodeexporter/install-nodeexporter.yaml
```

### EOF
