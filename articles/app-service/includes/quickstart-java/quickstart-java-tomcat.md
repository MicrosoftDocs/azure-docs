---
author: btardif
ms.service: azure-app-service
ms.devlang: java
ms.topic: include
ms.date: 12/13/2026
ms.author: byvinyal
---

[Azure App Service](/azure/app-service/) provides a highly scalable, self-patching web app hosting service. In this quickstart, you use the [Maven Plugin for Azure App Service Web Apps](https://github.com/microsoft/azure-maven-plugins/blob/develop/azure-webapp-maven-plugin/README.md) to deploy a Java web application to a Linux Tomcat server in Azure App Service.

If Maven isn't your preferred development tool, check out similar articles for Java developers:
+ [Gradle](../../configure-language-java-deploy-run.md#gradle)
+ [IntelliJ IDEA](/azure/developer/java/toolkit-for-intellij/create-hello-world-web-app)
+ [Eclipse](/azure/developer/java/toolkit-for-eclipse/create-hello-world-web-app)
+ [Visual Studio Code](https://code.visualstudio.com/docs/java/java-webapp)

## Prerequisites

- [!INCLUDE [quickstarts-free-trial-note](~/reusable-content/ce-skilling/azure/includes/quickstarts-free-trial-note.md)]

- [Java Development Kit (JDK) 21](/java/openjdk/download#openjdk-21), such as the Microsoft Build of OpenJDK.
- [Apache Maven](https://maven.apache.org/download.cgi) 3.9 or later.
- [Git](https://git-scm.com/downloads).
- The [Azure CLI](/cli/azure/install-azure-cli). Sign in to Azure by running `az login`.

## Get the sample app

Clone the `tomcat` branch of the [sample app](https://github.com/Azure-Samples/java-docs-spring-hello-world/tree/tomcat), a Spring Boot web app that's packaged as a WAR file for Tomcat:

```bash
git clone --branch tomcat https://github.com/Azure-Samples/java-docs-spring-hello-world helloworld
```

Then change your working directory to the project folder by running `cd helloworld`.

## Configure the Maven plugin

The App Service deployment process uses your Azure CLI sign-in automatically. If you aren't signed in to the Azure CLI, the Maven plugin authenticates with OAuth or device sign-in. For more information, see [Authentication](https://github.com/microsoft/azure-maven-plugins/wiki/Authentication).

Run the following Maven command to configure the deployment by setting the App Service operating system, Java version, and Tomcat version.

```bash
mvn com.microsoft.azure:azure-webapp-maven-plugin:2.14.1:config
```

1. For **Create new run configuration**, type **Y** and then press **Enter**.
1. For **Define value for OS**, type **2** for Linux, and then press **Enter**.
1. For **Define value for javaVersion**, type **1** for Java 21, and then press **Enter**.
1. For **Define value for webContainer**, type **1** for Tomcat 10.1, and then press **Enter**.
1. For **Define value for pricingTier**, type the number for **P1v3**, and then press **Enter**.
1. For **Confirm**, type **Y** and then press **Enter**.

The output should look similar to the following code:

```bash
Please confirm webapp properties
AppName : java-docs-spring-hello-world-1745408005556
ResourceGroup : java-docs-spring-hello-world-1745408005556-rg
Region : centralus
PricingTier : P1v3
OS : Linux
Java Version: Java 21
Web server stack: Tomcat 10.1
Deploy to slot : false
Confirm (Y/N) [Y]: 
[INFO] Saving configuration to pom.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  01:36 min
[INFO] Finished at: 2025-04-23T11:34:44Z
[INFO] ------------------------------------------------------------------------
```

After you confirm your choices, the plugin adds the plugin element and required settings to your project's *pom.xml* file, which configures your web app to run in App Service.

The relevant portion of the *pom.xml* file should look similar to the following example.

```xml
<build>
    <plugins>
        <plugin>
            <groupId>com.microsoft.azure</groupId>
            <artifactId>>azure-webapp-maven-plugin</artifactId>
            <version>x.xx.x</version>
            <configuration>
                <schemaVersion>v2</schemaVersion>
                <resourceGroup>java-docs-spring-hello-world-1745408005556-rg</resourceGroup>
                <appName>java-docs-spring-hello-world-1745408005556</appName>
            ...
            </configuration>
        </plugin>
    </plugins>
</build>
```

You use the values for `<appName>` and `<resourceGroup>`, `java-docs-spring-hello-world-1745408005556` and `java-docs-spring-hello-world-1745408005556-rg` for the demo app, later.

You can modify the configurations for App Service directly in your *pom.xml* file.

- For the complete list of configurations, see [Common Configurations](https://github.com/microsoft/azure-maven-plugins/wiki/Common-Configuration).
- For configurations specific to App Service, see [Azure Web App: Configuration Details](https://github.com/microsoft/azure-maven-plugins/wiki/Azure-Web-App:-Configuration-Details).

## Deploy the app

With all the configuration ready in the *pom.xml* file, you can deploy your Java app to Azure with the following single command.

```bash
mvn package azure-webapp:deploy
```

Once you select from a list of available subscriptions, Maven deploys to Azure App Service. When deployment completes, your application is ready.

For this demo, the URL is `http://java-docs-spring-hello-world-1745408005556.azurewebsites.net`. When you open the URL in your web browser, the app displays **Hello World!**.

Congratulations! You deployed a Java app to App Service.

## Clean up resources

You created the resources for this tutorial in an Azure resource group. If you no longer need them, delete the resource group and all its resources by running the following Azure CLI command.

```azurecli
az group delete --name java-docs-spring-hello-world-1745408005556-rg --yes
```
The command might take a while to run.

