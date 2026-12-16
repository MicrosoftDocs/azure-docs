---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 15/12/2026
ms.service: azure-app-service
---

> [!WARNING]
> PHP on Windows reached the [end of support](https://github.com/Azure/app-service-linux-docs/blob/master/Runtime_Support/php_support.md#end-of-life-for-php-74) in November 2022. PHP is supported only for App Service on Linux. This article is for reference only.

> 
> For applications that don't require PHP, deny .php requests by using IIS Request Filtering. Merge the following configuration into your existing web.config, preserving other settings and avoiding a duplicate <system.webServer> section. This filter returns 404.7, even if a custom PHP handler is present, while other endpoints continue to work. Validate your applications after applying the change.

```xml
<configuration>
  <system.webServer>
    <security>
      <requestFiltering>
        <fileExtensions>
          <remove fileExtension=".php" />
          <add fileExtension=".php" allowed="false" />
        </fileExtensions>
      </requestFiltering>
    </security>
  </system.webServer>
</configuration>
```
