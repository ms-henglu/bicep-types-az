# Microsoft.NetApp
  
> [!NOTE]
> The code samples in this document are generated from API usage examples contributed by Resource Providers in their [Azure Rest API specifications](https://github.com/Azure/azure-rest-api-specs). Any issues should be reported and addressed in the source.


## microsoft.netapp/netappaccounts

Accounts_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts@2026-09-01' = {
  name: 'example'
  location: 'eastus'
  properties: {
  }
}
```

Accounts_CreateOrUpdateLdapConfig
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts@2026-09-01' = {
  name: 'example'
  location: 'eastus'
  properties: {
    ldapConfiguration: {
      bindAuthenticationLevel: 'Simple'
      bindDN: 'cn=user,dc=domain,dc=com'
      bindPasswordAkvConfig: {
        azureKeyVaultUri: 'https://myvault.vault.azure.net/'
        secretName: 'bindPassword'
        userAssignedIdentity: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.ManagedIdentity/userAssignedIdentities/myIdentity'
      }
      certificateCNHost: 'ldap.krypton.com'
      domain: 'example.com'
      groupDN: 'OU=subdirectory,OU=directory,DC=example,DC=com'
      ldapPort: 636
      ldapServers: [
        '192.0.2.1'
        '192.0.2.2'
      ]
      netGroupDN: 'OU=subdirectory,OU=directory,DC=example,DC=com'
      secureLdapType: 'LdapOverTLS'
      serverCACertificate: '<REDACTED>'
      userDN: 'OU=subdirectory,OU=directory,DC=example,DC=com'
    }
  }
}
```

Accounts_CreateOrUpdateWithActiveDirectory
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts@2026-09-01' = {
  name: 'example'
  location: 'eastus'
  properties: {
    activeDirectories: [
      {
        aesEncryption: true
        dns: '10.10.10.3'
        domain: '10.10.10.3'
        ldapOverTLS: false
        ldapSigning: false
        organizationalUnit: 'OU=Engineering'
        password: '<REDACTED>'
        site: 'SiteName'
        smbServerName: 'SMBServer'
        username: 'ad_user_name'
      }
    ]
  }
}
```

## microsoft.netapp/netappaccounts/backuppolicies

BackupPolicies_Create
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/backupPolicies@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'westus'
  properties: {
    dailyBackupsToKeep: 10
    enabled: true
    monthlyBackupsToKeep: 10
    weeklyBackupsToKeep: 10
  }
}
```

## microsoft.netapp/netappaccounts/backupvaults

BackupVault_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/backupVaults@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
}
```

## microsoft.netapp/netappaccounts/backupvaults/backups

BackupsUnderBackupVault_Create
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/backupVaults/backups@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  properties: {
    label: 'myLabel'
    volumeResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1/volumes/volume1'
  }
}
```

## microsoft.netapp/netappaccounts/capacitypools

Pools_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/capacityPools@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    qosType: 'Auto'
    serviceLevel: 'Premium'
    size: 4398046511104
  }
}
```

Pools_CreateOrUpdate_CustomThroughput
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/capacityPools@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    customThroughputMibps: 128
    qosType: 'Manual'
    serviceLevel: 'Flexible'
    size: 4398046511104
  }
}
```

## microsoft.netapp/netappaccounts/capacitypools/caches

Caches_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/capacityPools/caches@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    cacheSubnetResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/cacheVnet/subnets/cacheSubnet1'
    encryptionKeySource: 'Microsoft.NetApp'
    filePath: 'cache-west-us2-01'
    ldap: 'Enabled'
    ldapServerType: 'OpenLdap'
    originClusterInformation: {
      peerAddresses: [
        '192.0.2.10'
        '192.0.2.11'
      ]
      peerClusterName: 'cluster1'
      peerVolumeName: 'originvol1'
      peerVserverName: 'vserver1'
    }
    peeringSubnetResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/icLifVnet/subnets/peeringSubnet1'
    size: 107374182400
  }
}
```

Caches_CreateOrUpdate_SMB
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/capacityPools/caches@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    cacheSubnetResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/cacheVnet/subnets/cacheSubnet1'
    encryptionKeySource: 'Microsoft.NetApp'
    filePath: 'cache-smb-01'
    originClusterInformation: {
      peerAddresses: [
        '192.0.2.10'
        '192.0.2.11'
      ]
      peerClusterName: 'cluster1'
      peerVolumeName: 'originvol1'
      peerVserverName: 'vserver1'
    }
    peeringSubnetResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/icLifVnet/subnets/peeringSubnet1'
    size: 107374182400
    smbSettings: {
      smbAccessBasedEnumeration: 'Enabled'
      smbEncryption: 'Enabled'
      smbNonBrowsable: 'Enabled'
      smbOplocks: 'Enabled'
    }
  }
}
```

## microsoft.netapp/netappaccounts/capacitypools/volumes

Volumes_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/capacityPools/volumes@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    creationToken: 'my-unique-file-path'
    serviceLevel: 'Premium'
    subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
    usageThreshold: 107374182400
  }
}
```

Volumes_CreateOrUpdate_SMB
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/capacityPools/volumes@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    creationToken: 'my-smb-volume'
    protocolTypes: [
      'CIFS'
    ]
    serviceLevel: 'Premium'
    smbAccessBasedEnumeration: 'Enabled'
    smbContinuouslyAvailable: true
    smbEncryption: true
    smbNonBrowsable: 'Enabled'
    smbOplocks: 'Enabled'
    subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
    usageThreshold: 107374182400
  }
}
```

## microsoft.netapp/netappaccounts/capacitypools/volumes/buckets

Buckets_CreateOrUpdate
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/capacityPools/volumes/buckets@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  properties: {
    path: '/path'
    fileSystemUser: {
      nfsUser: {
        groupId: 1000
        userId: 1001
      }
    }
    permissions: 'ReadOnly'
    server: {
      certificateObject: '<REDACTED>'
      fqdn: 'fullyqualified.domainname.com'
      onCertificateConflictAction: 'Update'
    }
  }
}
```

Buckets_CreateOrUpdateWithAkv
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/capacityPools/volumes/buckets@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  properties: {
    path: '/path'
    akvDetails: {
      certificateAkvDetails: {
        certificateKeyVaultUri: 'https://REDACTED.vault.azure.net/'
        certificateName: 'my-certificate'
      }
      credentialsAkvDetails: {
        credentialsKeyVaultUri: 'https://REDACTED.vault.azure.net/'
        secretName: 'my-secret'
      }
    }
    fileSystemUser: {
      nfsUser: {
        groupId: 1000
        userId: 1001
      }
    }
    permissions: 'ReadOnly'
    server: {
      fqdn: 'fullyqualified.domainname.com'
      onCertificateConflictAction: 'Fail'
    }
  }
}
```

## microsoft.netapp/netappaccounts/capacitypools/volumes/snapshots

Snapshots_Create
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/capacityPools/volumes/snapshots@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
}
```

## microsoft.netapp/netappaccounts/capacitypools/volumes/volumequotarules

VolumeQuotaRules_Create
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/capacityPools/volumes/volumeQuotaRules@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'westus'
  properties: {
    quotaSizeInKiBs: 100005
    quotaTarget: '1821'
    quotaType: 'IndividualUserQuota'
  }
}
```

## microsoft.netapp/netappaccounts/snapshotpolicies

SnapshotPolicies_Create
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/snapshotPolicies@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    dailySchedule: {
      hour: 14
      minute: 30
      snapshotsToKeep: 4
    }
    enabled: true
    hourlySchedule: {
      minute: 50
      snapshotsToKeep: 2
    }
    monthlySchedule: {
      daysOfMonth: '10,11,12'
      hour: 14
      minute: 15
      snapshotsToKeep: 5
    }
    weeklySchedule: {
      day: 'Wednesday'
      hour: 14
      minute: 45
      snapshotsToKeep: 3
    }
  }
}
```

## microsoft.netapp/netappaccounts/volumegroups

VolumeGroups_Create_Custom
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/volumeGroups@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'westus'
  properties: {
    groupMetaData: {
      applicationIdentifier: 'CU2'
      applicationType: 'CUSTOM'
      groupDescription: 'Volume group'
    }
    volumes: [
      {
        name: 'test-cus-data1'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data1'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data1'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data2'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data2'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data2'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data3'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data3'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data3'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data4'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data4'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data4'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data5'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data5'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data5'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data6'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data6'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data6'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data7'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data7'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data7'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data8'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data8'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data8'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data9'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data9'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data9'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data10'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data10'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data10'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data11'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data11'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data11'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data12'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data12'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data12'
        }
        zones: [
          '1'
        ]
      }
    ]
  }
}
```

VolumeGroups_Create_Custom_SMB
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/volumeGroups@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'westus'
  properties: {
    groupMetaData: {
      applicationIdentifier: 'CU2'
      applicationType: 'CUSTOM'
      groupDescription: 'Volume group'
    }
    volumes: [
      {
        name: 'test-cus-data1'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data1'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data1'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data2'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data2'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data2'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data3'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data3'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data3'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data4'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data4'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data4'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data5'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data5'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data5'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data6'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data6'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data6'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data7'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data7'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data7'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data8'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data8'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data8'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data9'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data9'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data9'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data10'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data10'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data10'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data11'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data11'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data11'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-cus-data12'
        properties: {
          avsDataStore: 'Disabled'
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-cus-data12'
          protocolTypes: [
            'CIFS'
          ]
          serviceLevel: 'Premium'
          smbAccessBasedEnumeration: 'Disabled'
          smbContinuouslyAvailable: false
          smbEncryption: false
          smbNonBrowsable: 'Disabled'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'cus-data12'
        }
        zones: [
          '1'
        ]
      }
    ]
  }
}
```

VolumeGroups_Create_Oracle
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/volumeGroups@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'westus'
  properties: {
    groupMetaData: {
      applicationIdentifier: 'OR2'
      applicationType: 'ORACLE'
      groupDescription: 'Volume group'
    }
    volumes: [
      {
        name: 'test-ora-data1'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-data1'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-data1'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-data2'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-data2'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-data2'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-data3'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-data3'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-data3'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-data4'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-data4'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-data4'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-data5'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-data5'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-data5'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-data6'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-data6'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-data6'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-data7'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-data7'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-data7'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-data8'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-data8'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-data8'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-log'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-log'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-log'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-log-mirror'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-log-mirror'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-log-mirror'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-binary'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-binary'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-binary'
        }
        zones: [
          '1'
        ]
      }
      {
        name: 'test-ora-backup'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-ora-backup'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'ora-backup'
        }
        zones: [
          '1'
        ]
      }
    ]
  }
}
```

VolumeGroups_Create_SapHana
```bicep
resource exampleResource 'Microsoft.NetApp/netAppAccounts/volumeGroups@2026-09-01' = {
  parent: parentResource 
  name: 'example'
  location: 'westus'
  properties: {
    groupMetaData: {
      applicationIdentifier: 'SH9'
      applicationType: 'SAP-HANA'
      groupDescription: 'Volume group'
    }
    volumes: [
      {
        name: 'test-data-mnt00001'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-data-mnt00001'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          proximityPlacementGroup: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/cys_sjain_fcp_rg/providers/Microsoft.Compute/proximityPlacementGroups/svlqa_sjain_multivolume_ppg'
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'data'
        }
      }
      {
        name: 'test-log-mnt00001'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-log-mnt00001'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          proximityPlacementGroup: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/cys_sjain_fcp_rg/providers/Microsoft.Compute/proximityPlacementGroups/svlqa_sjain_multivolume_ppg'
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'log'
        }
      }
      {
        name: 'test-shared'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-shared'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          proximityPlacementGroup: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/cys_sjain_fcp_rg/providers/Microsoft.Compute/proximityPlacementGroups/svlqa_sjain_multivolume_ppg'
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'shared'
        }
      }
      {
        name: 'test-data-backup'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-data-backup'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          proximityPlacementGroup: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/cys_sjain_fcp_rg/providers/Microsoft.Compute/proximityPlacementGroups/svlqa_sjain_multivolume_ppg'
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'data-backup'
        }
      }
      {
        name: 'test-log-backup'
        properties: {
          capacityPoolResourceId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRG/providers/Microsoft.NetApp/netAppAccounts/account1/capacityPools/pool1'
          creationToken: 'test-log-backup'
          exportPolicy: {
            rules: [
              {
                allowedClients: '0.0.0.0/0'
                cifs: false
                hasRootAccess: true
                kerberos5ReadOnly: false
                kerberos5ReadWrite: false
                kerberos5iReadOnly: false
                kerberos5iReadWrite: false
                kerberos5pReadOnly: false
                kerberos5pReadWrite: false
                nfsv3: false
                nfsv41: true
                ruleIndex: 1
                unixReadOnly: true
                unixReadWrite: true
              }
            ]
          }
          protocolTypes: [
            'NFSv4.1'
          ]
          proximityPlacementGroup: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/cys_sjain_fcp_rg/providers/Microsoft.Compute/proximityPlacementGroups/svlqa_sjain_multivolume_ppg'
          serviceLevel: 'Premium'
          subnetId: '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myRP/providers/Microsoft.Network/virtualNetworks/testvnet3/subnets/testsubnet3'
          throughputMibps: 10
          usageThreshold: 107374182400
          volumeSpecName: 'log-backup'
        }
      }
    ]
  }
}
```
