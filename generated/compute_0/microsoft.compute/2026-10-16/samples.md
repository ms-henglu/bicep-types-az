# Microsoft.Compute
  
> [!NOTE]
> The code samples in this document are generated from API usage examples contributed by Resource Providers in their [Azure Rest API specifications](https://github.com/Azure/azure-rest-api-specs). Any issues should be reported and addressed in the source.


## microsoft.compute/locations/bulkcreate

Create two Linux virtual machines with a shared profile
```bicep
resource exampleResource 'Microsoft.Compute/locations/bulkCreate@2026-10-16' = {
  parent: parentResource 
  name: 'example'
  properties: {
    capacity: 2
    capacityType: 'VM'
    computeProfile: {
      computeApiVersion: '2024-11-01'
      virtualMachineProfile: {
        hardwareProfile: {
          vmSize: 'Standard_D2s_v5'
        }
        networkProfile: {
          networkApiVersion: '2022-11-01'
          networkInterfaceConfigurations: [
            {
              name: 'vm-nic'
              properties: {
                deleteOption: 'Delete'
                ipConfigurations: [
                  {
                    name: 'ipconfig'
                    properties: {
                      primary: true
                      subnet: {
                        id: '/subscriptions/57018409-63ae-4ec4-91ef-57bafe128d74/resourceGroups/rg-bulk-create/providers/Microsoft.Network/virtualNetworks/batch-vnet/subnets/default'
                      }
                    }
                  }
                ]
                primary: true
              }
            }
          ]
        }
        osProfile: {
          adminUsername: 'azureuser'
          computerName: 'batchvm'
          linuxConfiguration: {
            disablePasswordAuthentication: true
            patchSettings: {
              assessmentMode: 'AutomaticByPlatform'
              patchMode: 'AutomaticByPlatform'
            }
            provisionVMAgent: true
            ssh: {
              publicKeys: [
                {
                  path: '/home/azureuser/.ssh/authorized_keys'
                  keyData: 'ssh-rsa <your-public-key>'
                }
              ]
            }
          }
        }
        storageProfile: {
          imageReference: {
            offer: '0001-com-ubuntu-server-jammy'
            publisher: 'Canonical'
            sku: '22_04-lts-gen2'
            version: 'latest'
          }
          osDisk: {
            createOption: 'FromImage'
            deleteOption: 'Delete'
            managedDisk: {
              storageAccountType: 'Premium_LRS'
            }
          }
        }
      }
    }
  }
  zones: [
    '1'
  ]
}
```

Create two Spot virtual machines with a shared profile
```bicep
resource exampleResource 'Microsoft.Compute/locations/bulkCreate@2026-10-16' = {
  parent: parentResource 
  name: 'example'
  properties: {
    capacity: 2
    capacityType: 'VM'
    computeProfile: {
      computeApiVersion: '2024-11-01'
      virtualMachineProfile: {
        billingProfile: {
          maxPrice: -1
        }
        evictionPolicy: 'Delete'
        hardwareProfile: {
          vmSize: 'Standard_D2s_v5'
        }
        networkProfile: {
          networkApiVersion: '2022-11-01'
          networkInterfaceConfigurations: [
            {
              name: 'vm-nic'
              properties: {
                deleteOption: 'Delete'
                ipConfigurations: [
                  {
                    name: 'ipconfig'
                    properties: {
                      primary: true
                      subnet: {
                        id: '/subscriptions/57018409-63ae-4ec4-91ef-57bafe128d74/resourceGroups/rg-bulk-create/providers/Microsoft.Network/virtualNetworks/batch-vnet/subnets/default'
                      }
                    }
                  }
                ]
                primary: true
              }
            }
          ]
        }
        osProfile: {
          adminUsername: 'azureuser'
          computerName: 'batchvm'
          linuxConfiguration: {
            disablePasswordAuthentication: true
            patchSettings: {
              assessmentMode: 'AutomaticByPlatform'
              patchMode: 'AutomaticByPlatform'
            }
            provisionVMAgent: true
            ssh: {
              publicKeys: [
                {
                  path: '/home/azureuser/.ssh/authorized_keys'
                  keyData: 'ssh-rsa <your-public-key>'
                }
              ]
            }
          }
        }
        priority: 'Spot'
        storageProfile: {
          imageReference: {
            offer: '0001-com-ubuntu-server-jammy'
            publisher: 'Canonical'
            sku: '22_04-lts-gen2'
            version: 'latest'
          }
          osDisk: {
            createOption: 'FromImage'
            deleteOption: 'Delete'
            managedDisk: {
              storageAccountType: 'Premium_LRS'
            }
          }
        }
      }
    }
  }
  zones: [
    '1'
  ]
}
```

## microsoft.compute/locations/bulkcreatecustom

Create two Linux virtual machines with individual names and tags
```bicep
resource exampleResource 'Microsoft.Compute/locations/bulkCreateCustom@2026-10-16' = {
  parent: parentResource 
  name: 'example'
  properties: {
    capacity: 2
    capacityType: 'VM'
    computeProfile: {
      computeApiVersion: '2024-11-01'
      virtualMachineProfile: {
        hardwareProfile: {
          vmSize: 'Standard_D2s_v5'
        }
        networkProfile: {
          networkApiVersion: '2022-11-01'
          networkInterfaceConfigurations: [
            {
              name: 'vm-nic'
              properties: {
                deleteOption: 'Delete'
                ipConfigurations: [
                  {
                    name: 'ipconfig'
                    properties: {
                      primary: true
                      subnet: {
                        id: '/subscriptions/57018409-63ae-4ec4-91ef-57bafe128d74/resourceGroups/rg-bulk-create/providers/Microsoft.Network/virtualNetworks/batch-vnet/subnets/default'
                      }
                    }
                  }
                ]
                primary: true
              }
            }
          ]
        }
        osProfile: {
          adminUsername: 'azureuser'
          computerName: 'batchvm'
          linuxConfiguration: {
            disablePasswordAuthentication: true
            patchSettings: {
              assessmentMode: 'AutomaticByPlatform'
              patchMode: 'AutomaticByPlatform'
            }
            provisionVMAgent: true
            ssh: {
              publicKeys: [
                {
                  path: '/home/azureuser/.ssh/authorized_keys'
                  keyData: 'ssh-rsa <your-public-key>'
                }
              ]
            }
          }
        }
        storageProfile: {
          imageReference: {
            offer: '0001-com-ubuntu-server-jammy'
            publisher: 'Canonical'
            sku: '22_04-lts-gen2'
            version: 'latest'
          }
          osDisk: {
            createOption: 'FromImage'
            deleteOption: 'Delete'
            managedDisk: {
              storageAccountType: 'Premium_LRS'
            }
          }
        }
      }
    }
    overridesProfile: {
      overrides: [
        {
          tags: {
            role: 'web'
          }
          virtualMachineName: 'web-01'
          virtualMachineProfile: {
            osProfile: {
              computerName: 'web-01'
            }
          }
        }
        {
          tags: {
            role: 'worker'
          }
          virtualMachineName: 'worker-01'
          virtualMachineProfile: {
            osProfile: {
              computerName: 'worker-01'
            }
          }
        }
      ]
    }
  }
  zones: [
    '1'
  ]
}
```

Create virtual machines with generated names and per-VM zones
```bicep
resource exampleResource 'Microsoft.Compute/locations/bulkCreateCustom@2026-10-16' = {
  parent: parentResource 
  name: 'example'
  properties: {
    capacity: 2
    capacityType: 'VM'
    computeProfile: {
      computeApiVersion: '2024-11-01'
      virtualMachineProfile: {
        hardwareProfile: {
          vmSize: 'Standard_D2s_v5'
        }
        networkProfile: {
          networkApiVersion: '2022-11-01'
          networkInterfaceConfigurations: [
            {
              name: 'vm-nic'
              properties: {
                deleteOption: 'Delete'
                ipConfigurations: [
                  {
                    name: 'ipconfig'
                    properties: {
                      primary: true
                      subnet: {
                        id: '/subscriptions/57018409-63ae-4ec4-91ef-57bafe128d74/resourceGroups/rg-bulk-create/providers/Microsoft.Network/virtualNetworks/batch-vnet/subnets/default'
                      }
                    }
                  }
                ]
                primary: true
              }
            }
          ]
        }
        osProfile: {
          adminUsername: 'azureuser'
          computerName: 'batchvm'
          linuxConfiguration: {
            disablePasswordAuthentication: true
            patchSettings: {
              assessmentMode: 'AutomaticByPlatform'
              patchMode: 'AutomaticByPlatform'
            }
            provisionVMAgent: true
            ssh: {
              publicKeys: [
                {
                  path: '/home/azureuser/.ssh/authorized_keys'
                  keyData: 'ssh-rsa <your-public-key>'
                }
              ]
            }
          }
        }
        storageProfile: {
          imageReference: {
            offer: '0001-com-ubuntu-server-jammy'
            publisher: 'Canonical'
            sku: '22_04-lts-gen2'
            version: 'latest'
          }
          osDisk: {
            createOption: 'FromImage'
            deleteOption: 'Delete'
            managedDisk: {
              storageAccountType: 'Premium_LRS'
            }
          }
        }
      }
    }
    overridesProfile: {
      overrides: [
        {
          tags: {
            partition: 'first'
          }
          zone: '1'
        }
        {
          tags: {
            partition: 'second'
          }
          zone: '2'
        }
      ]
      virtualMachineNamePrefix: 'batch-worker'
    }
  }
  zones: [
    '1'
  ]
}
```
