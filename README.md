# ansibleplaybook

Ansible playbooks untuk menyiapkan VM development.

## Playbook

- `setup-vm-dev.yaml` — memastikan tooling yang dibutuhkan terpasang, tervalidasi, dan sudah login.
- `baru.yaml` — setup environment, developer tooling, dan MongoDB.

## Pakai

```bash
ansible-playbook -i <inventory> setup-vm-dev.yaml
```

Tinjau isi playbook dan sesuaikan inventory/variabel dengan mesin tujuan sebelum menjalankan.
