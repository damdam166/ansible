# Commands to use to make it work

For ansible.

## install the repository

```bash
git clone https://github.com/damdam166/MyCoolAgent
```

## Launch

```bash
cd ansible/
ansible-playbook -extra-vars="ansible_sudo_pass=CHANGEME_IF_NEEDED" \
    playbooks/nodeexporter/install-nodeexporter.yaml
```

## Copy the credential files

```bash
scp auth.json ...:~/.pi/agent/
scp rss.json ...:~/.pi/agent/
scp telegram.json ...:~/.pi/agent/
```

### EOF
