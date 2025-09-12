# Install-Hashicorp-vault
## Step 1: Installing HC Vault Packages

```
sudo apt-get update && sudo apt-get upgrade -y
sudo apt install net-tools
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vault

systemctl daemon-reload
systemctl start vault
systemctl enable vault
systemctl status vault
```

## Step 2: vault configure
```
vault login
cp -p /etc/vault.d/vault.hcl /etc/vault.d/vault.hcl.backup
sudo nano /etc/vault.d/vault.hcl
```
updated the VM-IP under the “address” field.
```
# Copyright (c) HashiCorp, Inc.
# SPDX-License-Identifier: MPL-2.0

# Full configuration options can be found at https://www.vaultproject.io/docs/configuration

ui = true

#mlock = true
#disable_mlock = true

storage "file" {
  path = "/opt/vault/data"
}

#storage "consul" {
#  address = "127.0.0.1:8500"
#  path    = "vault"
#}

# HTTP listener
listener "tcp" {
  address = "192.168.1.103:8200"
  tls_disable = 1
#}

# HTTPS listener
#listener "tcp" {
  #address       = "0.0.0.0:8200"
  #tls_cert_file = "/opt/vault/tls/tls.crt"
  #tls_key_file  = "/opt/vault/tls/tls.key"
}

# Enterprise license_path
# This will be required for enterprise as of v1.8
#license_path = "/etc/vault.d/vault.hclic"

# Example AWS KMS auto unseal
#seal "awskms" {
#  region = "us-east-1"
#  kms_key_id = "REPLACE-ME"
#}

# Example HSM auto unseal
#seal "pkcs11" {
#  lib            = "/usr/vault/lib/libCryptoki2_64.so"
#  slot           = "0"
#  pin            = "AAAA-BBBB-CCCC-DDDD"
#  key_label      = "vault-hsm-key"
#  hmac_key_label = "vault-hsm-hmac-key"
#}
```

```
systemctl restart vault
export VAULT_ADDR='http://127.0.0.1:8200'
vault login <root_token>
vault kv list <namespace> 
vault kv get <namespace>/<name>
```

Ref: https://medium.com/@achatterjee.82/how-to-install-hashicorp-vault-on-ubuntu-a28740a7e88b
