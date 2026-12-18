# Commands to use to make it work

For ansible.

## install requirements

```bash
cd ansible/
ansible-galaxy install -r playbooks/gitea/requirements.yml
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
