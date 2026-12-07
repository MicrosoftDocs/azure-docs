---
title: Linter rule - use stable VM image
description: Linter rule - use stable VM image
ms.topic: reference
ms.custom: devx-track-bicep
ms.date: 12/06/2026
---

# Linter rule - use stable VM image

Virtual machines shouldn't use preview images. This rule checks the following properties in `properties.storageProfile.imageReference` of a resource declaration and fails if any of them contain the string `preview` (case-insensitive):

- `offer`
- `sku`
- `version`

The rule checks only string literals that are set directly in the `imageReference` object or in a variable that the `imageReference` property references. It doesn't evaluate values that come from parameters, string interpolation, or function calls.

This rule checks that an image is *stable* (not a preview image). It doesn't check whether an image is *recent* or whether your deployment is *reproducible*:

- **Stable**: The image isn't a preview release. This rule checks only for this condition.
- **Recent**: The image version is up to date. A value of `version: 'latest'` resolves to the newest published version at the time of deployment.
- **Reproducible**: Every deployment uses the same image. Only a pinned, specific image version gives you this result.

A non-preview image with `version: 'latest'` passes this rule, but `latest` resolves to whichever version is newest when the virtual machine is created. As the publisher releases new versions, the same Bicep file can create virtual machines from different images.

## Linter rule code

To customize rule settings, use the following value in the [Bicep configuration file](bicep-config-linter.md)

`use-stable-vm-image`

## Solution

The following example fails this test.

```bicep
param location string = resourceGroup().location

resource vm 'Microsoft.Compute/virtualMachines@2025-04-01' = {
  name: 'virtualMachineName'
  location: location
  properties: {
    storageProfile: {
      imageReference: {
        offer: 'WindowsServer-preview'
        sku: '2019-Datacenter-preview'
        version: 'preview'
      }
    }
  }
}
```

You can fix it by using an image that doesn't contain the string `preview` in the imageReference.

```bicep
param location string = resourceGroup().location

resource vm 'Microsoft.Compute/virtualMachines@2025-04-01' = {
  name: 'virtualMachineName'
  location: location
  properties: {
    storageProfile: {
      imageReference: {
        offer: 'WindowsServer'
        sku: '2019-Datacenter'
        version: 'latest'
      }
    }
  }
}
```

If you need reproducible deployments, pin a specific image version instead of `latest`, and update the version deliberately after you test the new image. To list the available versions for an image, use a command such as `az vm image list --publisher MicrosoftWindowsServer --offer WindowsServer --sku 2019-Datacenter --all --output table`. The following example passes the pinned version as a parameter:

```bicep
param location string = resourceGroup().location

@description('A specific published image version, such as a value returned by az vm image list --all.')
param imageVersion string

resource vm 'Microsoft.Compute/virtualMachines@2025-04-01' = {
  name: 'virtualMachineName'
  location: location
  properties: {
    storageProfile: {
      imageReference: {
        publisher: 'MicrosoftWindowsServer'
        offer: 'WindowsServer'
        sku: '2019-Datacenter'
        version: imageVersion
      }
    }
  }
}
```

Alternatively, build your own image and reference a specific image version in an [Azure Compute Gallery](/azure/virtual-machines/azure-compute-gallery) by setting `imageReference.id` to the resource ID of the gallery image version. When you move to a newer image version, review the release notes for the image and test the change before you deploy it to production.

## Next steps

For more information about the linter, see [Use Bicep linter](./linter.md).
