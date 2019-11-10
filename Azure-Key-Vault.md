# Azure Key Vault

We use Azure Key Vault for safely storing the Refresh Tokens.

## Workflow

Here's the official tutorial on how to implement it: [Azure Key Vault]

### Service Reference

We decided to use the Service Reference feature for the Key Vault, since it's easy to use and manage.

### Configuration

```csharp
.ConfigureAppConfiguration((ctx, builder) =>
            {
                var keyVaultEndpoint = GetKeyVaultEndpoint();
                if (!string.IsNullOrEmpty(keyVaultEndpoint))
                {
                    var azureServiceTokenProvider = new AzureServiceTokenProvider();
                    var keyVaultClient = new KeyVaultClient(
                        new KeyVaultClient.AuthenticationCallback(
                            azureServiceTokenProvider.KeyVaultTokenCallback));
                    builder.AddAzureKeyVault(
                        keyVaultEndpoint, keyVaultClient, new DefaultKeyVaultSecretManager());
                }
            }
```

`GetKeyVaultEndpoint()` basically returns the URL to your Azure Key Vault. In our case it's `https://tcslackbot-key-vault.vault.azure.net/`.

### Azure CLI

In order to be able to use the Azure Key Vault on development machines, you need to download the [Azure CLI] and login with your Azure account by running `az login` in a console.


[Azure Key Vault]: https://docs.microsoft.com/en-us/azure/key-vault/vs-key-vault-add-connected-service
[Azure CLI]: https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest

### Accessing Secrets

The secrets will get added to the `IConfiguration` instance which we get via [Dependency Injection]. Here's an example how you can access the keys:

```csharp
var some_value = _configuration["some_key"]
```

[Dependency Injection]: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-3.0

### Creating new Keys

https://stackoverflow.com/questions/41048034/c-create-new-keys-and-secrets-in-azure-key-vault
https://www.codit.eu/blog/the-danger-of-using-config-addazurekeyvault-in-net-core/?country_sel=be

### Reload Configuration

https://docs.microsoft.com/en-us/aspnet/core/security/key-vault-configuration?view=aspnetcore-3.0

## Managed Identity

https://www.youtube.com/watch?v=cJHujRdPYT0
https://docs.microsoft.com/en-us/azure/key-vault/tutorial-net-create-vault-azure-web-app

