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

Here's how we save the refresh tokens in key vault once the user has linked his TimeCockpit account:

```csharp
// Create a new key vault client
var azureServiceTokenProvider = new AzureServiceTokenProvider();
var callback = new KeyVaultClient.AuthenticationCallback(azureServiceTokenProvider.KeyVaultTokenCallback);
var keyVaultClient = new KeyVaultClient(callback);

// Save the secret in the database
await keyVaultClient.SetSecretAsync(Program.GetKeyVaultEndpoint(), secretName, secretValue);
```

> Note: You need to reload the configuration, otherwise you cannot use the newly created secrets.

### Reload Configuration

You need to reload the configuration, because the secrets are only cached and therefore it does not contain the newly created secrets. 

```
((IConfigurationRoot)_configuration).Reload();
```

There's also the option to create a [ReloadInterval](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.azurekeyvault.azurekeyvaultconfigurationoptions.reloadinterval?view=dotnet-plat-ext-3.1#Microsoft_Extensions_Configuration_AzureKeyVault_AzureKeyVaultConfigurationOptions_ReloadInterval), but it's a better solution to simply refresh it when you need id.

More information can be found [here](https://docs.microsoft.com/en-us/aspnet/core/security/key-vault-configuration?view=aspnetcore-3.0#reload-secrets).

## Managed Identity

In order to be able to use managed identities you need to enable it via the `Identity` option in azure. After that you can simply add your application to the `Access policies` of the key vault. 

For more information watch [this](https://www.youtube.com/watch?v=cJHujRdPYT0) video or follow [this](https://docs.microsoft.com/en-us/azure/key-vault/tutorial-net-create-vault-azure-web-app#enable-a-managed-identity) tutorial.

