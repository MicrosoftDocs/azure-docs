---
title: Linter rule - use recent module versions
description: Linter rule - use recent module versions
ms.topic: reference
ms.custom: devx-track-bicep
ms.date: 12/06/2026
---

# Linter rule - use recent module versions

This rule looks for old [public module](./modules.md#public-module-registry) versions. It's recommended to use the most recent module versions.

The rule checks module references to the public module registry (`br/public:` or `br:mcr.microsoft.com/bicep/`) that use a version tag. It fails if the registry has any version with a higher [semantic version](https://semver.org) than the referenced tag. There's no age threshold: a newer version causes a failure as soon as it's published. The rule doesn't check modules in private registries, template specs, or local files, and it doesn't check public module references that use a digest instead of a tag.

The rule uses a list of available versions that Bicep downloads from the public registry and caches. If Bicep can't download the list, the rule reports a warning instead of checking versions.

> [!NOTE]
> This rule is off by default. Change the level in [bicepconfig.json](./bicep-config-linter.md) to enable it.

## Linter rule code

To customize rule settings, use the following value in the [Bicep configuration file](bicep-config-linter.md):

`use-recent-module-versions`

## Solution

The following example fails this test because an older module version is used:

```bicep
module storage 'br/public:avm/res/storage/storage-account:0.6.0' = {
  name: 'myStorage'
  params: {
    name: 'store${resourceGroup().name}'
  }
}
```

Use **Quick Fix** to use the latest module version:

:::image type="content" source="./media/linter-rule-use-recent-module-versions/linter-rule-use-recent-module-versions-quick-fix.png" alt-text="A screenshot of using Quick fix for the use-recent-module-versions linter rule.":::

## Review upgrades before you apply them

This rule tells you that a module is *not recent*. A newer version isn't automatically a safe drop-in replacement. Before you upgrade a module version:

- Read the module's changelog or release notes for breaking changes, such as renamed or removed parameters and outputs, or changed default values.
- Build the Bicep file to find compilation errors and fix any new linter warnings.
- Run a [what-if operation](./deploy-what-if.md) against each existing environment, and confirm that it shows only the changes you expect.

## Pin module versions for reproducible deployments

A Bicep file always uses the module version that it references, regardless of whether a newer version exists. Reproducibility comes from pinning the version in the module reference, not from this rule. Reference an explicit version tag, such as `0.6.0`, and upgrade only when you choose to.

## Next steps

For more information about the linter, see [Use Bicep linter](./linter.md).
