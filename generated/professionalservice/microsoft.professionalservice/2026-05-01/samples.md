# Microsoft.ProfessionalService
  
> [!NOTE]
> The code samples in this document are generated from API usage examples contributed by Resource Providers in their [Azure Rest API specifications](https://github.com/Azure/azure-rest-api-specs). Any issues should be reported and addressed in the source.


## microsoft.professionalservice/resources

Create a Professional Service subscription level resource
```bicep
resource exampleResource 'Microsoft.ProfessionalService/resources@2026-05-01' = {
  name: 'example'
  location: 'global'
  properties: {
    description: 'Contoso consulting engagement'
    autoRenew: false
    productCode: '0009ffc0-0000-0160-886c-6ed856eaff86'
    quantity: 1
    quoteId: '11d0b05ae5a5'
    storefront: 'AzurePortal'
  }
  tags: {
    environment: 'test'
  }
}
```
