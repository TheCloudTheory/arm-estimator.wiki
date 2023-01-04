Azure Cost Estimator will automatically infer some metrics based on the provided resources configuration. Those additional calculation may be related to expected usage, free tiers for resources or implicit metrics which are not directly defined. See below for detailed information.

### Log Analytics

While Log Analytics supports `Microsoft_OperationalInsights_workspaces_Paug_Data_Ingestion` usage pattern in ACE, you can achieve more granular usage calculation if you leverage `dailyQuotaGb` parameter:
```
resource la 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: 'infer-la-cost'
  location: rgLocation
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    workspaceCapping: {
      dailyQuotaGb: 5
    }
  }
}
```
If `dailyQuotaGb` is defined, it overrides any value defined by `Microsoft_OperationalInsights_workspaces_Paug_Data_Ingestion` pattern.

### Azure Container Registry

As `Microsoft_ContainerRegistry_registries_Task_vCPU_Duration` first 100 minutes are free, when usage pattern for this metric is used, it'll incorporate the free tier. Thus anytime you define custom value for `Microsoft_ContainerRegistry_registries_Task_vCPU_Duration`, ACE will report no cost for it until you define more than 100 minutes of its use.

### Azure Kubernetes Service

When AKS is defined in your template, ACE will calculate its cost based not only on the AKS SKU selected, but also infer cost based on the agent pools. For example - let's assume you're creating a small AKS cluster based on Standard_DS3_v2 VMs. The result calculation will include cost of such an agent pool:
```
[Create] aks-priv
   \--- Type: Microsoft.ContainerService/managedClusters
   \--- Location: EU West
   \--- Total cost: 595.68 USD
   \--- Delta: +595.68 USD

Aggregated metrics:

-> DS3 v2 [595.6800000000001 USD]

Used metrics:

-> DS3 v2 | Virtual Machines DSv2 Series | DS3 v2 | 0.272 for 1 Hour
```