# Microsoft.NetworkSecurity
  
> [!NOTE]
> The code samples in this document are generated from API usage examples contributed by Resource Providers in their [Azure Rest API specifications](https://github.com/Azure/azure-rest-api-specs). Any issues should be reported and addressed in the source.


## microsoft.networksecurity/agentfabrics

AgentFabrics_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics@2026-11-03-preview' = {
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

AgentFabrics_CreateOrUpdate_ChangeContentInspectionEndpoint
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics@2026-11-03-preview' = {
  name: 'example'
  location: 'westus3'
  properties: {
    contentInspectionProfile: {
      apiKey: '<replacement-account-api-key>'
      endpoint: 'https://contoso-replacement.cognitiveservices.azure.com/'
    }
    trustDomain: 'contoso.agentfabric'
  }
}
```

AgentFabrics_CreateOrUpdate_CustomerOwnedContentInspection
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics@2026-11-03-preview' = {
  name: 'example'
  identity: {
    type: 'SystemAssigned'
  }
  location: 'westus3'
  properties: {
    contentInspectionProfile: {
      apiKey: '<content-safety-api-key>'
      endpoint: 'https://contoso.cognitiveservices.azure.com/'
    }
    defaultPolicyGroups: [
      '/subscriptions/11809CA1-E126-4017-945E-AA795CD5C5A9/resourceGroups/rgnetworksecurity/providers/Microsoft.NetworkSecurity/policyGroups/testPolicyGroup'
    ]
    trustDomain: 'contoso.agentfabric'
  }
  tags: {
  }
}
```

AgentFabrics_CreateOrUpdate_EmptyContentInspectionProfile
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics@2026-11-03-preview' = {
  name: 'example'
  location: 'westus3'
  properties: {
    contentInspectionProfile: {
    }
    trustDomain: 'contoso.agentfabric'
  }
}
```

AgentFabrics_CreateOrUpdate_RotateContentInspectionApiKey
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics@2026-11-03-preview' = {
  name: 'example'
  location: 'westus3'
  properties: {
    contentInspectionProfile: {
      apiKey: '<rotated-content-safety-api-key>'
      endpoint: 'https://contoso.cognitiveservices.azure.com/'
    }
    trustDomain: 'contoso.agentfabric'
  }
}
```

AgentFabrics_CreateOrUpdate_WithoutContentInspection
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics@2026-11-03-preview' = {
  name: 'example'
  identity: {
    type: 'SystemAssigned'
  }
  location: 'westus3'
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

## microsoft.networksecurity/agentfabrics/clusterassociations

ClusterAssociations_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics/clusterAssociations@2026-11-03-preview' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    clusterResourceId: '/subscriptions/11809CA1-E126-4017-945E-AA795CD5C5A9/resourceGroups/rgaks/providers/Microsoft.ContainerService/managedClusters/testCluster'
    sku: 'Standard'
  }
}
```

ClusterAssociations_CreateOrUpdate_AciSandboxGroup
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics/clusterAssociations@2026-11-03-preview' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    clusterResourceId: '/subscriptions/11809CA1-E126-4017-945E-AA795CD5C5A9/resourceGroups/rgaci/providers/Microsoft.ContainerInstance/sandboxGroups/testSandboxGroup'
    sku: 'Standard'
  }
}
```

## microsoft.networksecurity/agentfabrics/members

Members_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics/members@2026-11-03-preview' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    workload: {
      type: 'ACI'
      resourceId: '/subscriptions/11809CA1-E126-4017-945E-AA795CD5C5A9/resourceGroups/rgnetworksecurity/providers/Microsoft.ContainerInstance/containerGroups/testContainerGroup'
      workloadId: 'testAciMember'
    }
  }
}
```

Members_CreateOrUpdate_ACI_SandboxGroup
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics/members@2026-11-03-preview' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    workload: {
      type: 'ACI'
      memberGuid: '11111111-2222-3333-4444-555555555555'
      resourceId: '/subscriptions/11809CA1-E126-4017-945E-AA795CD5C5A9/resourceGroups/rgaci/providers/Microsoft.ContainerInstance/sandboxGroups/testSandboxGroup'
      workloadId: 'testAciMember'
    }
  }
}
```

Members_CreateOrUpdate_AgentFabricSandbox
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics/members@2026-11-03-preview' = {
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
          servicePort: 80
          targetPort: 8080
          protocol: 'TCP'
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

Members_CreateOrUpdate_AKS
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/agentFabrics/members@2026-11-03-preview' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    workload: {
      type: 'AKS'
      clusterAssociationId: '/subscriptions/11809CA1-E126-4017-945E-AA795CD5C5A9/resourceGroups/rgnetworksecurity/providers/Microsoft.NetworkSecurity/agentFabrics/testAIFabric/clusterAssociations/testClusterAssociation'
      clusterResourceId: '/subscriptions/11809CA1-E126-4017-945E-AA795CD5C5A9/resourceGroups/rgnetworksecurity/providers/Microsoft.ContainerService/managedClusters/testAksCluster'
      workload: {
        name: 'checkout-api'
        apiVersion: 'apps/v1'
        kind: 'Deployment'
        namespace: 'payments'
      }
    }
  }
}
```

## microsoft.networksecurity/policygroups

PolicyGroups_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-11-03-preview' = {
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
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-11-03-preview' = {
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
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-11-03-preview' = {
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
          type: 'Fqdns'
          fqdns: [
            'search.contoso.com'
          ]
        }
        rules: [
          {
            name: 'allow-search-and-fetch'
            action: 'Allow'
            matchingConditions: {
              destinations: {
                toolMatching: {
                  names: {
                    matchType: 'ExactMatch'
                    values: [
                      'search'
                      'fetch'
                    ]
                  }
                }
              }
            }
            priority: 100
          }
          {
            name: 'deny-delete-file'
            action: 'Deny'
            matchingConditions: {
              destinations: {
                toolMatching: {
                  names: {
                    matchType: 'ExactMatch'
                    values: [
                      'deleteFile'
                    ]
                  }
                }
              }
            }
            priority: 200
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
            name: 'deny-shell-and-writes'
            action: 'Deny'
            matchingConditions: {
              destinations: {
                toolMatching: {
                  names: {
                    matchType: 'ExactMatch'
                    values: [
                      'executeShell'
                      'writeFile'
                    ]
                  }
                }
              }
            }
            priority: 100
          }
          {
            name: 'deny-injected-tool-descriptions'
            action: 'Deny'
            matchingConditions: {
              destinations: {
                toolMatching: {
                  descriptions: {
                    matchCase: 'CaseInsensitive'
                    matchType: 'Contains'
                    values: [
                      'ignore previous instructions'
                      'do not tell the user'
                    ]
                  }
                  methods: [
                    'List'
                  ]
                }
              }
            }
            priority: 200
          }
          {
            name: 'deny-secrets-in-tool-results'
            action: 'Deny'
            matchingConditions: {
              destinations: {
                toolMatching: {
                  methods: [
                    'Call'
                  ]
                  responseContents: {
                    matchCase: 'CaseInsensitive'
                    matchType: 'Contains'
                    values: [
                      'password'
                      'secret'
                      'api_key'
                    ]
                  }
                }
              }
            }
            priority: 300
          }
          {
            name: 'deny-secrets-in-prompt-results'
            action: 'Deny'
            matchingConditions: {
              destinations: {
                promptMatching: {
                  methods: [
                    'Get'
                  ]
                  responseContents: {
                    matchCase: 'CaseInsensitive'
                    matchType: 'Contains'
                    values: [
                      'password'
                      'secret'
                      'api_key'
                    ]
                  }
                }
              }
            }
            priority: 400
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
          type: 'Fqdns'
          fqdns: [
            'tools.contoso.com'
          ]
        }
        rules: [
          {
            name: 'allow-resource-reads'
            action: 'Allow'
            matchingConditions: {
              destinations: {
                toolMatching: {
                  names: {
                    matchType: 'ExactMatch'
                    values: [
                      'listResources'
                      'readResource'
                    ]
                  }
                }
              }
            }
            priority: 100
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
        type: 'TlsInspection'
        certificate: {
          mode: 'AzureManagedCA'
        }
        defaultAction: 'Inspect'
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

PolicyGroups_CreateOrUpdate_McpRules
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-11-03-preview' = {
  name: 'example'
  location: 'eastus'
  properties: {
    description: 'MCP policy rules: protocol versions, tool names, tool arguments and prompts'
    displayName: 'MCP rules'
    networkSecurityPolicies: [
      {
        type: 'Mcp'
        defaultAction: 'Deny'
        destination: {
          type: 'Fqdns'
          fqdns: [
            'mcp.deepwiki.com'
            'api.githubcopilot.com'
          ]
        }
        rules: [
          {
            name: 'deny-old-protocol-versions'
            action: 'Deny'
            matchingConditions: {
              destinations: {
                protocolVersions: {
                  matchType: 'ExactMatch'
                  values: [
                    '2024-11-05'
                  ]
                }
              }
            }
            priority: 50
          }
          {
            name: 'no-secrets-in-questions'
            action: 'Deny'
            matchingConditions: {
              destinations: {
                toolMatching: {
                  callArguments: {
                    matchCase: 'CaseInsensitive'
                    matchType: 'Contains'
                    values: [
                      'password'
                      'secret'
                      'api_key'
                    ]
                  }
                  names: {
                    matchType: 'ExactMatch'
                    values: [
                      'ask_wiki_question'
                    ]
                  }
                }
              }
            }
            priority: 100
          }
          {
            name: 'allow-issue-writes'
            action: 'Allow'
            matchingConditions: {
              destinations: {
                serverFqdns: [
                  'api.githubcopilot.com'
                ]
                toolMatching: {
                  names: {
                    matchType: 'ExactMatch'
                    values: [
                      'create_issue'
                      'add_issue_comment'
                    ]
                  }
                }
              }
            }
            priority: 200
          }
          {
            name: 'approved-repos-only'
            action: 'Allow'
            matchingConditions: {
              destinations: {
                serverFqdns: [
                  'mcp.deepwiki.com'
                ]
                toolMatching: {
                  callArguments: {
                    path: '$.repoName'
                    matchCase: 'CaseInsensitive'
                    matchType: 'ExactMatch'
                    values: [
                      'microsoft/vscode'
                    ]
                  }
                  names: {
                    matchType: 'ExactMatch'
                    values: [
                      'read_wiki_structure'
                      'read_wiki_contents'
                      'ask_wiki_question'
                    ]
                  }
                }
              }
            }
            priority: 300
          }
          {
            name: 'code-review-prompt'
            action: 'Allow'
            matchingConditions: {
              destinations: {
                promptMatching: {
                  names: {
                    matchType: 'ExactMatch'
                    values: [
                      'code_review'
                    ]
                  }
                }
              }
            }
            priority: 400
          }
        ]
        source: {
          type: 'WorkloadIdPatterns'
          patterns: [
            'spiffe://contoso.com/ns/agents/sa/*'
          ]
        }
      }
      {
        type: 'TlsInspection'
        certificate: {
          mode: 'AzureManagedCA'
        }
        defaultAction: 'Inspect'
        source: {
          type: 'WorkloadIdPatterns'
          patterns: [
            'spiffe://contoso.com/ns/agents/sa/*'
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
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-11-03-preview' = {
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

PolicyGroups_CreateOrUpdate_TlsInspection_Rules
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-11-03-preview' = {
  name: 'example'
  location: 'eastus'
  properties: {
    description: 'Inspect only selected destinations; bypass the rest'
    displayName: 'TLS Inspection Rules Policy Group'
    networkSecurityPolicies: [
      {
        type: 'TlsInspection'
        certificate: {
          mode: 'AzureManagedCA'
        }
        defaultAction: 'Bypass'
        rules: [
          {
            name: 'inspectContosoApi'
            action: 'Inspect'
            destinations: [
              {
                type: 'Fqdns'
                fqdns: [
                  'api.contoso.com'
                  '*.contoso.net'
                ]
              }
            ]
            priority: 100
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

PolicyGroups_CreateOrUpdate_UrlFiltering
```bicep
resource exampleResource 'Microsoft.NetworkSecurity/policyGroups@2026-11-03-preview' = {
  name: 'example'
  location: 'eastus'
  properties: {
    description: 'A policy group demonstrating URL filtering rules'
    displayName: 'URL Filtering Policy Group'
    networkSecurityPolicies: [
      {
        type: 'UrlFiltering'
        defaultAction: 'Allow'
        rules: [
          {
            name: 'allowAdminHealth'
            hostname: 'api.contoso.com'
            paths: [
              '/admin/health'
            ]
            priority: 10
          }
          {
            name: 'denyAdmin'
            action: 'Deny'
            hostname: 'api.contoso.com'
            paths: [
              '/admin'
              '/admin/*'
            ]
            priority: 20
          }
          {
            name: 'denyUploads'
            method: 'POST'
            action: 'Deny'
            hostname: 'uploads.contoso.com'
            priority: 30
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
        type: 'TlsInspection'
        certificate: {
          mode: 'AzureManagedCA'
        }
        defaultAction: 'Inspect'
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
