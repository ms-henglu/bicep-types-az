# Microsoft.NetworkSecurity
  
> [!NOTE]
> The code samples in this document are generated from API usage examples contributed by Resource Providers in their [Azure Rest API specifications](https://github.com/Azure/azure-rest-api-specs). Any issues should be reported and addressed in the source.


## microsoft.networksecurity/agentfabrics

AgentFabrics_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics@2026-07-21-preview' = {
  name: 'example'
  identity: {
    type: 'SystemAssigned'
  }
  location: 'eastus'
  properties: {
    defaultPolicyGroups: [
      '/subscriptions/11809CA1-E126-4017-945E-AA795CD5C5A9/resourceGroups/rgnetworksecurity/providers/Microsoft.NetworkSecurity/policyGroups/testPolicyGroup'
    ]
    trustDomain: 'contoso.agentfabric'
  }
  tags: {
  }
}
```

## microsoft.networksecurity/agentfabrics/members

Members_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics/members@2026-07-21-preview' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    workload: {
      type: 'ACI'
      resourceId: '/subscriptions/11809CA1-E126-4017-945E-AA795CD5C5A9/resourceGroups/rgnetworksecurity/providers/Microsoft.ContainerInstance/containerGroups/testContainerGroup'
    }
  }
}
```

Members_CreateOrUpdate_AgentFabricSandbox
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics/members@2026-07-21-preview' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    workload: {
      type: 'AgentFabricSandbox'
      agentIdentity: {
        agentId: 'aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee'
        tenantId: '72f988bf-86f1-41af-91ab-2d7cd011db47'
      }
      domain: 'sandbox-member.testaifabric.contoso.com'
      endpoints: [
        {
          name: 'http'
          port: 8080
        }
      ]
      image: {
        digest: 'sha256:2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae'
        pullPolicy: 'IfNotPresent'
        uri: 'contoso.azurecr.io/agents/sandbox:1.0.0'
      }
      resources: {
        cpu: '2'
        disk: '20Gi'
        memory: '4Gi'
      }
    }
  }
}
```

## microsoft.networksecurity/policygroups

PolicyGroups_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-07-21-preview' = {
  name: 'example'
  location: 'eastus'
  properties: {
    description: 'A policy group for testing'
    displayName: 'Test Policy Group'
    networkSecurityPolicies: [
      {
        name: 'allowOutbound'
        type: 'FqdnFiltering'
        destination: {
          type: 'Fqdns'
          fqdns: [
            'example.com'
            'contoso.com'
          ]
        }
        direction: 'Outbound'
        ports: [
          443
          80
        ]
        priority: 10
        source: {
          type: 'WorkloadIdPatterns'
          patterns: [
            'workload1'
            'workload2'
          ]
        }
      }
    ]
    priority: 100
  }
  tags: {
    env: 'test'
  }
}
```

PolicyGroups_CreateOrUpdate_ContentInspection
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-07-21-preview' = {
  name: 'example'
  location: 'eastus'
  properties: {
    description: 'A policy group demonstrating content inspection policies'
    displayName: 'Content Inspection Policy Group'
    networkSecurityPolicies: [
      {
        type: 'ContentInspection'
        promptInjectionProtection: {
          onDetection: 'BlockAndAlert'
          promptLocations: [
            '$.messages[*].content'
            '$.input'
          ]
          responseLocations: [
            '$.choices[*].message.content'
          ]
          sensitivity: 'High'
        }
        source: {
          type: 'WorkloadIdPatterns'
          patterns: [
            'spiffe://contoso.com/ns/default/sa/*'
          ]
        }
      }
    ]
    priority: 100
  }
  tags: {
    env: 'test'
  }
}
```

PolicyGroups_CreateOrUpdate_Mcp
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-07-21-preview' = {
  name: 'example'
  location: 'eastus'
  properties: {
    description: 'A policy group demonstrating MCP server policies'
    displayName: 'MCP Policy Group'
    networkSecurityPolicies: [
      {
        type: 'Mcp'
        defaultAction: 'Deny'
        destination: {
          type: 'WorkloadIdPatterns'
          patterns: [
            'spiffe://contoso.com/ns/mcp/sa/*'
          ]
        }
        rules: [
          {
            action: 'Allow'
            tools: [
              'search'
              'fetch'
            ]
          }
          {
            action: 'Deny'
            tools: [
              'deleteFile'
            ]
          }
        ]
        source: {
          type: 'WorkloadIdPatterns'
          patterns: [
            'spiffe://contoso.com/ns/default/sa/*'
          ]
        }
      }
      {
        type: 'Mcp'
        defaultAction: 'Allow'
        destination: {
          type: 'Fqdns'
          fqdns: [
            'mcp.contoso.com'
          ]
        }
        rules: [
          {
            action: 'Deny'
            tools: [
              'executeShell'
              'writeFile'
            ]
          }
        ]
        source: {
          type: 'WorkloadIdPatterns'
          patterns: [
            'spiffe://contoso.com/ns/default/sa/*'
          ]
        }
      }
      {
        type: 'Mcp'
        defaultAction: 'Deny'
        destination: {
          type: 'AddressPrefixes'
          prefixes: [
            '10.0.0.0/24'
          ]
        }
        rules: [
          {
            action: 'Allow'
            tools: [
              'listResources'
              'readResource'
            ]
          }
        ]
        source: {
          type: 'WorkloadIdPatterns'
          patterns: [
            'spiffe://contoso.com/ns/default/sa/*'
          ]
        }
      }
    ]
    priority: 100
  }
  tags: {
    env: 'test'
  }
}
```

PolicyGroups_CreateOrUpdate_TlsInspection
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-07-21-preview' = {
  name: 'example'
  location: 'eastus'
  properties: {
    description: 'A policy group demonstrating TLS inspection policies'
    displayName: 'TLS Inspection Policy Group'
    networkSecurityPolicies: [
      {
        type: 'TlsInspection'
        certificate: {
          mode: 'AzureManagedCA'
        }
        source: {
          type: 'WorkloadIdPatterns'
          patterns: [
            'spiffe://contoso.com/ns/default/sa/*'
          ]
        }
      }
    ]
    priority: 100
  }
  tags: {
    env: 'test'
  }
}
```

PolicyGroups_CreateOrUpdate_UrlFiltering
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-07-21-preview' = {
  name: 'example'
  location: 'eastus'
  properties: {
    description: 'A policy group demonstrating URL filtering'
    displayName: 'URL Filtering Policy Group'
    networkSecurityPolicies: [
      {
        type: 'UrlFiltering'
        defaultAction: 'Deny'
        destination: {
          type: 'Fqdns'
          fqdns: [
            'api.contoso.com'
          ]
        }
        rules: [
          {
            name: 'allowProductApi'
            method: 'GET'
            action: 'Allow'
            hostname: 'api.contoso.com'
            paths: [
              '/v1/products'
              '/v1/products/*'
            ]
            priority: 10
          }
          {
            name: 'denyAdmin'
            action: 'Deny'
            paths: [
              '/admin/*'
            ]
            priority: 20
          }
        ]
        source: {
          type: 'AddressPrefixes'
          prefixes: [
            '10.0.0.0/24'
          ]
        }
      }
    ]
    priority: 100
  }
  tags: {
    env: 'test'
  }
}
```
