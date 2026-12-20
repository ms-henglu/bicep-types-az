# Microsoft.DigitalAssets
  
> [!NOTE]
> The code samples in this document are generated from API usage examples contributed by Resource Providers in their [Azure Rest API specifications](https://github.com/Azure/azure-rest-api-specs). Any issues should be reported and addressed in the source.


## microsoft.digitalassets/zkprollups

CreateZkpRollup
```bicep
resource exampleResource 'Microsoft.DigitalAssets/zkpRollups@2025-09-01-preview' = {
  name: 'example'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/testrg/providers/Microsoft.ManagedIdentity/userAssignedIdentities/kvReader': {
      }
    }
  }
  location: 'eastus'
  properties: {
    bootNodeId: '79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798483ada7726a3c4655da4fbfc0e1108a8fd17b448a68554199c47d08ffb10d4b8'
    bootNodeIp: '10.0.0.4'
    bootNodeP2pPort: 30303
    bootNodeRpcPort: 8545
    customerOnPremAddressPrefixes: [
      '192.168.100.0/24'
    ]
    customerVpnPublicIp: '203.0.113.10'
    keyVaultId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg1/providers/Microsoft.KeyVault/vaults/myKv'
    keyVaultUserAssignedIdentityResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/testrg/providers/Microsoft.ManagedIdentity/userAssignedIdentities/kvReader'
    serviceBusEndpoint: 'https://sb-da-customer.servicebus.windows.net'
    serviceBusQueueName: 'proofs-output'
    tokenOwnerAccounts: [
      '0x1111111111111111111111111111111111111111'
      '0x2222222222222222222222222222222222222222'
    ]
  }
}
```

## microsoft.digitalassets/zkprollups/partitions

CreatePartition
```bicep
resource exampleResource 'Microsoft.DigitalAssets/zkpRollups/partitions@2025-09-01-preview' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
}
```
