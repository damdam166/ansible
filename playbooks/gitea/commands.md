# Commands to use to make it work

For ansible.

## install requirements

```bash
cd ansible/
ansible-galaxy role install -i playbooks/gitea/requirements.txt
ansible-galaxy collection install -i playbooks/gitea/requirements.txt
```

For the secrets:

```bash
cd secrets/
cp env.example.sh env.sh # Edit this thing.
source env.sh
```

## Launch

```bash
cd ansible/
ansible-playbook -extra-vars="ansible_sudo_pass=CHANGEME_IF_NEEDED" \
    playbooks/gitea/gitea_deploy_runner.yaml
```

### EOF
