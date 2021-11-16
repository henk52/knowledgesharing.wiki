# Azure cook book

## Availability

### Availability set

* https://docs.microsoft.com/en-us/azure/virtual-machines/availability

## Troubleshooting


#### The Resource 'Microsoft.Compute/virtualMachines/perf-test' under resource group 'XXX' was not found.

Run the command again.

./create_vm_in_state_set.sh
```
{"status":"Failed","error":{"code":"DeploymentFailed","message":"At least one resource deployment operation failed. Please list deployment operations for details. Please see https://aka.ms/DeployOperations for usage details.","details":[{"code":"NotFound","message":"{\r\n  \"error\": {\r\n    \"code\": \"ResourceNotFound\",\r\n    \"message\": \"The Resource 'Microsoft.Compute/virtualMachines/perf-test' under resource group 'XXX' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\"\r\n  }\r\n}"}]}}
```

#### 

```
Addition of a VM with managed disks to non-managed Availability Set or addition of a VM with blob based disks to managed Availability Set is not supported. Please create an Availability Set with 'Aligned' SKU in order to add a VM with managed disks to it.
```