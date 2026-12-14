# PureStorage.Block
  
> [!NOTE]
> The code samples in this document are generated from API usage examples contributed by Resource Providers in their [Azure Rest API specifications](https://github.com/Azure/azure-rest-api-specs). Any issues should be reported and addressed in the source.


## purestorage.block/reservations

Reservations_Create
```bicep
resource exampleResource 'PureStorage.Block/reservations@2026-11-01-preview' = {
  name: 'example'
  location: 'eastus'
  properties: {
    marketplace: {
      offerDetails: {
        offerId: 'purestorage-block-offer'
        planId: 'standard-plan'
        planName: 'Standard Plan'
        publisherId: 'pure_storage'
        termId: '12-month-term'
        termUnit: 'month'
      }
      subscriptionStatus: 'PendingFulfillmentStart'
    }
    user: {
      companyDetails: {
        address: {
          addressLine1: '1 Microsoft Way'
          addressLine2: 'Suite 100'
          city: 'Redmond'
          country: 'United States'
          postalCode: '98052'
          state: 'Washington'
        }
        companyName: 'Contoso Ltd.'
      }
      emailAddress: 'john.doe@contoso.com'
      firstName: 'John'
      lastName: 'Doe'
      phoneNumber: '+1-425-555-1234'
      upn: 'john.doe@contoso.com'
    }
  }
  tags: {
    environment: 'production'
  }
}
```

## purestorage.block/storagepools

StoragePools_Create
```bicep
resource exampleResource 'PureStorage.Block/storagePools@2026-11-01-preview' = {
  name: 'example'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/Microsoft.ManagedIdentity/userAssignedIdentities/storage-pool-mi': {
      }
    }
  }
  location: 'eastus'
  properties: {
    availabilityZone: '1'
    encryption: {
      encryptionType: 'CustomerManaged'
      keyUrl: 'https://cmktesting.vault.azure.net/keys/cmk-key-v1/4f916a010bc3470daed6ba94f0c4e608'
    }
    provisionedBandwidthMbPerSec: 17
    reservationResourceId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/PureStorage.Block/reservations/reservation-01'
    vnetInjection: {
      subnetId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/Microsoft.Network/virtualNetworks/vnet-01/subnets/subnet-01'
      vnetId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/Microsoft.Network/virtualNetworks/vnet-01'
    }
  }
  tags: {
    environment: 'production'
  }
}
```

StoragePools_Create_DefaultEncryption
```bicep
resource exampleResource 'PureStorage.Block/storagePools@2026-11-01-preview' = {
  name: 'example'
  identity: {
    type: 'None'
  }
  location: 'eastus'
  properties: {
    availabilityZone: '1'
    provisionedBandwidthMbPerSec: 17
    reservationResourceId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/PureStorage.Block/reservations/reservation-01'
    vnetInjection: {
      subnetId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/Microsoft.Network/virtualNetworks/vnet-01/subnets/subnet-01'
      vnetId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/Microsoft.Network/virtualNetworks/vnet-01'
    }
  }
  tags: {
    environment: 'production'
  }
}
```

StoragePools_Create_MicrosoftManaged
```bicep
resource exampleResource 'PureStorage.Block/storagePools@2026-11-01-preview' = {
  name: 'example'
  identity: {
    type: 'None'
  }
  location: 'eastus'
  properties: {
    availabilityZone: '1'
    encryption: {
      encryptionType: 'MicrosoftManaged'
    }
    provisionedBandwidthMbPerSec: 17
    reservationResourceId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/PureStorage.Block/reservations/reservation-01'
    vnetInjection: {
      subnetId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/Microsoft.Network/virtualNetworks/vnet-01/subnets/subnet-01'
      vnetId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/Microsoft.Network/virtualNetworks/vnet-01'
    }
  }
  tags: {
    environment: 'production'
  }
}
```

## purestorage.block/storagepools/telemetrytargets

TelemetryTargets_Create
```bicep
resource exampleResource 'PureStorage.Block/storagePools/telemetryTargets@2026-11-01-preview' = {
  parent: parentResource 
  name: 'example'
  properties: {
    logIngestionUrl: 'https://pool-telemetry.eastus-1.ingest.monitor.azure.com/dataCollectionRules/dcr-69c21f8a659d4eba8791a99553dfe8b4/streams/Microsoft-OTLP-Logs/otlp/v1/logs'
    metricIngestionUrl: 'https://pool-telemetry.eastus-1.metrics.ingest.monitor.azure.com/dataCollectionRules/dcr-69c21f8a659d4eba8791a99553dfe8b4/streams/Microsoft-OtelMetrics/otlp/v1/metrics'
    targetType: 'ApplicationInsights'
    telemetryTargetResourceId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgmonitor/providers/Microsoft.Insights/components/pool-telemetry'
  }
}
```

## purestorage.block/storagepools/volumegroups

VolumeGroups_Create
```bicep
resource exampleResource 'PureStorage.Block/storagePools/volumeGroups@2026-11-01-preview' = {
  parent: parentResource 
  name: 'example'
  location: 'eastus'
  properties: {
    performanceParameters: {
      bandwidthLimitMbPerSec: 500
      iopsLimit: 10000
    }
    protectionParameters: {
      frequency: 'PT1H'
      retention: 'P7D'
    }
    sourceSnapshotResourceId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/PureStorage.Block/storagePools/storagepool-01/volumeGroups/volumegroup-src/snapshots/snapshot-01'
    sourceType: 'snapshot'
  }
  tags: {
    environment: 'production'
  }
}
```

## purestorage.block/storagepools/volumegroups/snapshots

VolumeGroupSnapshots_Create
```bicep
resource exampleResource 'PureStorage.Block/storagePools/volumeGroups/snapshots@2026-11-01-preview' = {
  parent: parentResource 
  name: 'example'
  properties: {
    sourceSnapshotResourceId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/PureStorage.Block/storagePools/storagepool-01/volumeGroups/volumegroup-01/snapshots/snapshot-01'
  }
}
```

## purestorage.block/storagepools/volumegroups/volumes

Volumes_Create
```bicep
resource exampleResource 'PureStorage.Block/storagePools/volumeGroups/volumes@2026-11-01-preview' = {
  parent: parentResource 
  name: 'example'
  properties: {
    provisionedSize: 10737418240
    sourceType: 'volume'
    sourceVolumeResourceId: '/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rgpurestorage/providers/PureStorage.Block/storagePools/storagepool-01/volumeGroups/volumegroup-01/volumes/source-volume'
  }
}
```
