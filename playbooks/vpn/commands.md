# How to use this thing

The idea is to automatically deploy a VPN config on a target.

Tool: nmcli
VPN: ProtoVPN (wireguard config file)

## Install

Do this:

```bash
cd secrets/
cp vpn.example.conf vpn.conf # Edit.
```

## Deploy

Do this:

```bash
cd ansible/
ansible-playbook -extra-vars="ansible_sudo_pass=CHANGEME_IF_NEEDED" \
    playbooks/vpn/deploy_vpn.yaml 
```

### EOF
