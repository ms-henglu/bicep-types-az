# Microsoft.SaaS
  
> [!NOTE]
> The code samples in this document are generated from API usage examples contributed by Resource Providers in their [Azure Rest API specifications](https://github.com/Azure/azure-rest-api-specs). Any issues should be reported and addressed in the source.


## microsoft.saas/resources

Create a SaaS subscription level resource
```bicep
resource exampleResource 'Microsoft.SaaS/resources@2026-04-01' = {
  name: 'example'
  location: 'global'
  properties: {
    description: 'Contoso SaaS seat subscription'
    autoRenew: true
    productCode: '0007150b-0000-0160-2654-64a36bcef7ba'
    quantity: 1
    quoteId: '11d0b05ae5a5'
    storefront: 'AzurePortal'
  }
  tags: {
    environment: 'test'
  }
}
```
