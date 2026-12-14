# Microsoft.Windows365
  
> [!NOTE]
> The code samples in this document are generated from API usage examples contributed by Resource Providers in their [Azure Rest API specifications](https://github.com/Azure/azure-rest-api-specs). Any issues should be reported and addressed in the source.


## microsoft.windows365/serviceconnectors

Create a service connector with a system-assigned identity
```bicep
resource exampleResource 'Microsoft.Windows365/serviceConnectors@2026-11-01-preview' = {
  name: 'example'
  identity: {
    type: 'SystemAssigned'
  }
  location: 'eastus2'
  properties: {
  }
}
```

Create a service connector with a user-assigned identity
```bicep
resource exampleResource 'Microsoft.Windows365/serviceConnectors@2026-11-01-preview' = {
  name: 'example'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.ManagedIdentity/userAssignedIdentities/identity1': {
      }
    }
  }
  location: 'eastus2'
  properties: {
  }
}
```

Create a service connector with multiple user-assigned identities
```bicep
resource exampleResource 'Microsoft.Windows365/serviceConnectors@2026-11-01-preview' = {
  name: 'example'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.ManagedIdentity/userAssignedIdentities/connector-identity-1': {
      }
      '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.ManagedIdentity/userAssignedIdentities/connector-identity-2': {
      }
    }
  }
  location: 'eastus2'
  properties: {
  }
}
```

Create a service connector with system-assigned and multiple user-assigned identities
```bicep
resource exampleResource 'Microsoft.Windows365/serviceConnectors@2026-11-01-preview' = {
  name: 'example'
  identity: {
    type: 'SystemAssigned, UserAssigned'
    userAssignedIdentities: {
      '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.ManagedIdentity/userAssignedIdentities/connector-identity-1': {
      }
      '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.ManagedIdentity/userAssignedIdentities/connector-identity-2': {
      }
    }
  }
  location: 'eastus2'
  properties: {
  }
}
```

Create or update a service connector with existing user-assigned identities and target resource mappings
```bicep
resource exampleResource 'Microsoft.Windows365/serviceConnectors@2026-11-01-preview' = {
  name: 'example'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.ManagedIdentity/userAssignedIdentities/connector-identity-1': {
      }
      '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.ManagedIdentity/userAssignedIdentities/connector-identity-2': {
      }
    }
  }
  location: 'eastus2'
  properties: {
    targetResourceIdentityMappings: [
      {
        principalId: '22222222-2222-4222-8222-222222222222'
        targetResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.KeyVault/vaults/connector-vault-1'
      }
      {
        principalId: '22222222-2222-4222-8222-222222222222'
        targetResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.KeyVault/vaults/connector-vault-2'
      }
      {
        principalId: '33333333-3333-4333-8333-333333333333'
        targetResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.KeyVault/vaults/connector-vault-3'
      }
    ]
  }
}
```
