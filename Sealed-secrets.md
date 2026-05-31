Sealed secrets allow encrypting secrets that may be then be safely checked into git.   
[About sealed secrets](https://github.com/bitnami-labs/sealed-secrets?tab=readme-ov-file#sealed-secrets-for-kubernetes)

***

Create Secret file (plaintext.json)

```
{
    "kind": "Secret",
    "apiVersion": "v1",
    "metadata": {
        "name": "paws-secrets",    <-- wrapper name
        "creationTimestamp": null
    },
    "data": {
        "SECRET1": "secretsecret",
        "SECRET2": "supersecret"

    }
}
```

Replace the key values with the base64-encoded values:

```
{
    "kind": "Secret",
    "apiVersion": "v1",
    "metadata": {
        "name": "paws-secrets",    <-- wrapper name
        "creationTimestamp": null
    },
    "data": {
        "SECRET1": "c2VjcmV0c2VjcmV0Cg==",
        "SECRET2": "c3VwZXJzZWNyZXQK"

    }
}
```
When running `base64`, use the `-w 0` option so as not to get an extra \n.   


Seal (encrypt) the secret `kubeseal --cert server_pub.pem -f plaintext.json -w sealed.json`  
[kubeseal usage](https://github.com/bitnami-labs/sealed-secrets?tab=readme-ov-file#usage)    

The sealed file can now be checked into git 

When using locally, note that the secret has to be addressed as `sealedsecret.bitnami.com/xxx-secret`