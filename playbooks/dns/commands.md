# What is this thing

- Based on: https://github.com/harutyundermenjyan/
(it requires python3.12 or python3.11)

- Purpose: deploy a Bind9 DNS server with a REST Api so that I can connect it
to a terraform provider.

## Install

```bash
ansible-galaxy install -r playbooks/dns/requirements.yml
```

## Launch

```bash
cd ansible/
ansible-playbook playbooks/dns/deploy_dns_server.yaml
```

### EOF
