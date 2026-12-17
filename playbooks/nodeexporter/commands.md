# Commands to use to make it work

For ansible.

## install requirements

```bash
cd ansible/
ansible-galaxy role install -i playbooks/nodeexporter/requirements.txt
```

## Launch

```bash
cd ansible/
ansible-playbook -extra-vars="ansible_sudo_pass=CHANGEME_IF_NEEDED" \
    playbooks/nodeexporter/install-nodeexporter.yaml
```

### EOF
