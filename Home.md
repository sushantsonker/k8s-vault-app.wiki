## Pre-requisites
* Create 2 storage classes - vault-sc and consul-sc
* Create namespace vault

## Install Consul (Ensure minimum 3 nodes are available in your cluster)

`git clone https://github.com/hashicorp/consul-helm.git`

* Edit values.yaml and set storageClass to consul-sc


`helm install ./consul-helm -n vault --generate-name`

## Install Vault
`git clone https://github.com/hashicorp/vault-helm.git`

`cd vault-helm/`

* Edit values.yaml and set storageClass for dataStorage and auditStorage to vault-sc

`helm install ./vault-helm -n vault --generate-name`

`kubectl get pods -n vault`

* The vault-0 pods report that they are Running but they are not ready 0/1. That is because Vault in each pod is executes a status check defined in a readinessProbe.

`kubectl -n vault exec vault-0 -- vault status`

* Retrieve the status of Vault on the vault-0 pod.

`kubectl -n vault exec vault-0 -- vault status`

* The status command reports that Vault is not initialized and that it is sealed.

## Initialize and Unseal vault
`kubectl -n vault exec vault-0 -- vault operator init -key-shares=1 -key-threshold=1 -format=json > cluster-keys.json`

* View the unseal key found in cluster-keys.json and assign it to a variable

`cat cluster-keys.json | jq -r ".unseal_keys_b64[]"`

`VAULT_UNSEAL_KEY=$(cat cluster-keys.json | jq -r ".unseal_keys_b64[]")`

* Unseal the vault

`kubectl -n vault exec vault-0 -- vault operator unseal $VAULT_UNSEAL_KEY`

## Set a secret in vault
* Retrieve the root token from cluster-keys.json

`cat cluster-keys.json | jq -r ".root_token"`

* Exec into the vault-0 pod

`kubectl -n vault exec -it vault-0 -- /bin/sh`

`vault login <root token>`

* Enable kv-v2 secrets at the path secret

`vault secrets enable -path=secret kv-v2`

* Create a secret at the path secret/webapp/config

`vault kv put secret/webapp/config username="static-user" password="static-password"`

* Verify secret is available to secret/webapp/config

`vault kv get secret/webapp/config`

## Configure k8s authentication
* Enable k8s authentication method

`vault auth enable kubernetes`

* Configure the k8s authentication method to use the service account token, the location of the k8s host and its cert

`vault write auth/kubernetes/config token_reviewer_jwt="$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443" kubernetes_ca_cert=@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt`

* Write out a policy named webapp that allows for read capability for secret at path secret/data/webapp/config

`vault policy write webapp - <<EOF
path "secret/data/webapp/config" {
  capabilities = ["read"]
}
EOF`

* Create a role that binds the policy to the serviceaccount

`vault write auth/kubernetes/role/webapp bound_service_account_names=vault bound_service_account_namespaces=vault policies=webapp ttl=24h`

Ref: https://learn.hashicorp.com/vault/getting-started-k8s/minikube


