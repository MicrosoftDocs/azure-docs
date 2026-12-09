---
title: Create Built-in Connectors for Standard Workflows
description: Create your own built-in connectors for Standard workflows in Azure Logic Apps.
services: logic-apps
ms.suite: integration
ms.reviewer: estfan, daviburg, apseth, psrivas, azla
ms.topic: how-to
ms.update-cycle: 1095-days
ms.date: 12/08/2026
ms.custom: sfi-image-nochange
#Customer intent: As an automation and integration developer who works in Azure Logic Apps, I want to create my built-in connector for use in Standard workflows.
---

# Create custom built-in connectors for Standard workflows in Azure Logic Apps

[!INCLUDE [logic-apps-sku-standard](../../includes/logic-apps-sku-standard.md)]

If you need connectors that aren't available in Standard logic app workflows, you can create your own built-in connectors using the same extensibility model that's used by the [*service provider-based built-in connectors*](custom-connector-overview.md#service-provider-interface-implementation) available for Standard workflows in single-tenant Azure Logic Apps. This extensibility model is based on the [Azure Functions extensibility model](../azure-functions/functions-bindings-register.md).

This article shows how to create an example custom built-in Azure Cosmos DB connector, which has a single Azure Functions-based trigger and no actions. The trigger fires when a new document is added to the lease collection or container in Azure Cosmos DB and then runs a workflow that uses the input payload as the Azure Cosmos DB document.

| Operation | Operation details | Description |
|-----------|-------------------|-------------|
| Trigger | When a document is received | This trigger operation runs when an insert operation happens in the specified Azure Cosmos DB database and collection. |
| Action | None | This connector doesn't define any action operations. |

This sample connector uses the same functionality as the [Azure Cosmos DB trigger for Azure Functions](../azure-functions/functions-bindings-cosmosdb-v2-trigger.md), which is based on [Azure Functions triggers and bindings](../azure-functions/functions-triggers-bindings.md). For the complete sample, review [Sample custom built-in Azure Cosmos DB connector - Azure Logic Apps Connector Extensions](https://github.com/Azure/logicapps-connector-extensions/tree/CosmosDB/src/CosmosDB).

For more information, review the following documentation:

* [Custom connectors for Standard logic apps](custom-connector-overview.md#custom-connector-standard)
* [Service provider-based built-in connectors](custom-connector-overview.md#service-provider-interface-implementation)
* [Single-tenant Azure Logic Apps](single-tenant-overview-compare.md)

## Prerequisites

* An Azure account and subscription. If you don't have a subscription, [sign up for a free Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

* Basic knowledge about single-tenant Azure Logic Apps, Standard logic app workflows, connectors, and how to use Visual Studio Code for creating single tenant-based workflows. For more information, review the following documentation:

  * [Single-tenant versus multitenant in Azure Logic Apps](single-tenant-overview-compare.md)

  * [Create an integration workflow with single-tenant Azure Logic Apps (Standard) - Azure portal](create-single-tenant-workflows-azure-portal.md)

* [Visual Studio Code with the Azure Logic Apps (Standard) extension and other prerequisites installed](create-single-tenant-workflows-azure-portal.md#prerequisites). Your installation should already include the [NuGet package for Microsoft.Azure.Workflows.WebJobs.Extension](https://www.nuget.org/packages/Microsoft.Azure.Workflows.WebJobs.Extension/).

  > [!NOTE]
  >
  > This authoring capability is currently available only in Visual Studio Code.

* Azure Functions Core Tools to run and test the logic app locally. The Azure Logic Apps (Standard) extension downloads Core Tools as a managed dependency. If you use a separate installation, [download and install Core Tools](../azure-functions/functions-run-local.md#install-the-azure-functions-core-tools). For a .NET 10 host, use Core Tools 4.16.0 or later. Run `func --version` to check the command-line installation; Visual Studio Code might use a different managed copy.

* An Azure Cosmos DB account, database, and container or collection. For more information, review [Quickstart: Create an Azure Cosmos DB account, database, container and items from the Azure portal](/azure/cosmos-db/sql/create-cosmosdb-resources-portal).

## High-level steps

The following outline describes the high-level steps to build the example connector:

1. Create a class library project.

1. In your project, add the **Microsoft.Azure.Workflows.WebJobs.Extension** NuGet package as a NuGet reference.

1. Provide the operations for your built-in connector by using the NuGet package to implement the methods for the interfaces named [**IServiceOperationsProvider**](custom-connector-overview.md#iserviceoperationsprovider) and [**IServiceOperationsTriggerProvider**](custom-connector-overview.md#iserviceoperationstriggerprovider).

1. Register your custom built-in connector with the Azure Functions runtime extension.

1. Package the connector class library as a NuGet package.

1. Install the connector for use.

## Create your class library project

> [!IMPORTANT]
>
> This example targets .NET 8. The legacy in-process Logic Apps host runs on .NET 8 and can't load a connector built for .NET 10. [.NET 8 reached end of support on November 10, 2026](/lifecycle/products/microsoft-net-and-net-core), so plan to migrate.
>
> The newer out-of-process Logic Apps host supports .NET 10. For a NuGet-based app, follow [Migrate NuGet-based Logic Apps Standard apps and custom built-in connectors to .NET 10](https://techcommunity.microsoft.com/blog/integrationsonazureblog/migrate-nuget-based-logic-apps-standard-apps-and-custom-built-in-connectors-to-n/4573057) to update and test the connector, dependencies, project, and deployment settings. The migration guide validates an action connector, not a trigger or converter like those in this example. Test this example separately before using it on .NET 10.
>
> If an existing app uses `LOGICAPP_INPROC_REDIRECT=1`, preserve that setting until the .NET 10 build is validated and the deployment is ready. A .NET 10 host can also use compatible .NET 8-targeted packages, but their dependencies still require validation.

1. In Visual Studio Code, create a .NET 8 class library project. For example, from a terminal, run the following command:

   ```bash
   dotnet new classlib --framework net8.0 --name CosmosDbConnector
   ```

1. In your project, add the **Microsoft.Azure.Workflows.WebJobs.Extension** NuGet package:

   ```bash
   dotnet add package Microsoft.Azure.Workflows.WebJobs.Extension
   ```

   > [!NOTE]
   >
   > Current .NET 8 versions of the **Microsoft.Azure.Workflows.WebJobs.Extension** package already include the Azure Cosmos DB Functions binding, **Microsoft.Azure.WebJobs.Extensions.CosmosDB** version 4.6.1 or later, as a transitive dependency, so you don't need to add that binding package separately. The linked sample project instead explicitly references **Microsoft.Azure.WebJobs.Extensions.CosmosDB** version 3.0.3, which uses the legacy **Microsoft.Azure.Documents** types from the Azure Cosmos DB v2 SDK. Don't add the 3.x binding package to this .NET 8 project because that version conflicts with the 4.x dependency. Instead, adapt any sample code that uses **Microsoft.Azure.Documents** types, as described later in this article.

## Implement the service provider interface

To provide the operations for the sample built-in connector, in the **Microsoft.Azure.Workflows.WebJobs.Extension** NuGet package, implement the methods for the following interfaces. The following diagram shows the interfaces with the method implementations that the Azure Logic Apps designer and runtime expect for a custom built-in connector that has an Azure Functions-based trigger:

![Conceptual class diagram showing method implementation for sample Azure Cosmos DB custom built-in connector.](./media/create-custom-built-in-connector-standard/service-provider-cosmos-db-example.png)

### IServiceOperationsProvider

This interface includes methods that provide the operation manifest and enable your service provider to perform connector-specific tasks or business logic, such as running actions. An operation manifest describes an operation's inputs, outputs, and other metadata that the Logic Apps designer uses to display configuration fields and dynamic content. For more information, review [IServiceOperationsProvider](custom-connector-overview.md#iserviceoperationsprovider).

* [**GetService()**](#getservice)

  The designer in Azure Logic Apps requires the [**GetService()**](#getservice) method to retrieve the high-level metadata for your custom service, including the service description, connection input parameters required on the designer, capabilities, brand color, icon URL, and so on.

* [**GetOperations()**](#getoperations)

  The designer in Azure Logic Apps requires the [**GetOperations()**](#getoperations) method to retrieve the operations implemented by your custom service. The operations list is based on Swagger schema. The designer also uses the operation metadata to understand the input parameters for specific operations and generate the outputs as property tokens, based on the schema of the output for an operation.

* [**GetBindingConnectionInformation()**](#getbindingconnectioninformation)

  If your trigger is an Azure Functions-based trigger type, the runtime in Azure Logic Apps requires the [**GetBindingConnectionInformation()**](#getbindingconnectioninformation) method to provide the required connection parameters information to the Azure Functions trigger binding.

* [**InvokeOperation()**](#invokeoperation)

  If your connector has actions, the runtime in Azure Logic Apps uses the [**InvokeOperation()**](#invokeoperation) method to call each action in your connector that runs during workflow execution. If your connector doesn't have actions, this method doesn't need action logic.

  In this example, the Azure Cosmos DB custom built-in connector doesn't have actions, so the method throws a **NotImplementedException**.

For more information about these methods and their implementation, review these methods later in this article.

### IServiceOperationsTriggerProvider

To expose an [Azure Functions trigger](../azure-functions/functions-bindings-example.md) as a trigger in your custom built-in connector, implement this interface. Your trigger then uses the same Azure Functions binding as the corresponding Azure Functions trigger.

**IServiceOperationsTriggerProvider** extends **IServiceOperationsProvider** and adds trigger-specific methods. For more information, review [IServiceOperationsTriggerProvider](custom-connector-overview.md#iserviceoperationstriggerprovider).

* The [**GetFunctionTriggerType()**](#getfunctiontriggertype) method is required to return the string that's the same as the **type** parameter in the Azure Functions trigger binding.

* The [**GetFunctionTriggerDefinition()**](#getfunctiontriggerdefinition) has a default implementation, so you don't need to explicitly implement this method. However, if you want to update the trigger's default behavior, such as provide extra parameters that the designer doesn't expose, you can implement this method and override the default behavior.

### Methods to implement

The following sections describe the methods that the example connector implements in **CosmosDbServiceOperationsProvider**. For the complete sample, review [Sample CosmosDbServiceOperationProvider.cs](https://github.com/Azure/logicapps-connector-extensions/blob/CosmosDB/src/CosmosDB/Providers/CosmosDbServiceOperationProvider.cs), where the class is named **CosmosDBServiceOperationProvider**.

> [!IMPORTANT]
>
> When you have sensitive information, such as connection strings that include usernames and passwords, 
> make sure to use the most secure authentication flow available. For example, Microsoft recommends that 
> you authenticate access to Azure resources with a [managed identity](/entra/identity/managed-identities-azure-resources/overview) 
> when support is available, and assign a role that has the least required privilege.
>
> If this capability is unavailable, make sure to secure connection strings through other measures, such as 
> [Azure Key Vault](/azure/key-vault/general/overview), which you can use with [app settings](edit-app-settings-host-settings.md). 
> You can then [directly reference secure strings](../app-service/app-service-key-vault-references.md), such as connection 
> strings and keys. Similar to ARM templates, where you can define environment variables at deployment time, you can define 
> app settings within your [logic app workflow definition](/azure/templates/microsoft.logic/workflows). 
> You can then capture dynamically generated infrastructure values, such as connection endpoints, storage strings, and more. 
> For more information, see [Application types for the Microsoft identity platform](/entra/identity-platform/v2-app-types).

#### GetService()

The designer calls **GetService()** to retrieve metadata for your service, including its name, identifier, display name, description, icon, capabilities, and connection parameters. In this example, **GetService()** calls the custom helper method **GetServiceOperationApi()** to return the metadata. The example also uses this helper when defining operations and the operation manifest, avoiding duplication. The interface doesn't require this helper method.

```csharp
public ServiceOperationApi GetService()
{
   return this.GetServiceOperationApi();
}

private ServiceOperationApi GetServiceOperationApi()
{
   return new ServiceOperationApi
   {
      Name = "cosmosdb",
      Id = ServiceId,
      Type = DesignerApiType.ServiceProvider,
      Properties = new ServiceOperationApiProperties
      {
         BrandColor = "#0078D4", // Blue
         Description = "Connect to Azure Cosmos DB to receive documents.",
         DisplayName = "Cosmos DB",
         IconUri = new Uri("https://raw.githubusercontent.com/Azure/logicapps-connector-extensions/CosmosDB/src/CosmosDB/icon.png"),
         Capabilities = new ApiCapability[] { ApiCapability.Triggers },
         ConnectionParameters = new ConnectionParameters
         {
            ConnectionString = new ConnectionStringParameters
            {
               Type = ConnectionStringType.SecureString,
               ParameterSource = ConnectionParameterSource.AppConfiguration,
               UIDefinition = new UIDefinition
               {
                  DisplayName = "Connection string",
                  Description = "Azure Cosmos DB connection string",
                  Tooltip = "Provide the Azure Cosmos DB connection string.",
                  Constraints = new Constraints
                  {
                     Required = "true",
                  },
               },
            },
         },
      },
   };
}
```

The metadata properties describe how the designer identifies, displays, and configures the connector:

* **Name** and **Id** identify the service provider. The **Id** associates workflow operations with this provider.
* **Type** identifies this API as a service provider.
* **BrandColor**, **Description**, **DisplayName**, and **IconUri** provide the connector's brand color, summary, display name, and icon. The brand color is blue (`#0078D4`).
* **Capabilities** declares the operation type that the connector supports. This example declares a trigger.
* **ConnectionParameters** describes the connection information the designer collects. **Type** marks the connection string as sensitive, **ParameterSource** specifies app configuration as its source, and **UIDefinition** supplies the label, description, tooltip, and required-field constraint shown in the designer.

##### Define multiple connection fields or options with ConnectionParameterSets

> [!NOTE]
>
> The Azure Cosmos DB example in this article doesn't use **ConnectionParameterSets**. The example uses **ConnectionParameters** because it needs only a connection string. This section is for reference if your own connector needs a different connection model.

Instead of **ConnectionParameters**, you can set the **ConnectionParameterSets** property on **ServiceOperationApiProperties**. Use parameter sets when your connector needs several connection fields, such as a server URL, username, and password, or when you want to offer different connection options, such as different authentication types. Each **ConnectionParameterSet** represents one option. If you define multiple sets, the designer lets you select a set and shows the parameters for that set. Define either **ConnectionParameters** or **ConnectionParameterSets**, not both.

The following example shows a connector for a hypothetical FTP service that uses one parameter set with three fields. In the service metadata, set **ConnectionParameterSets** instead of **ConnectionParameters**:

```csharp
Properties = new ServiceOperationApiProperties
{
   // Other properties omitted for brevity.
   ConnectionParameterSets = GetConnectionParameterSets(),
},
```

The helper method creates the parameter set and its fields:

```csharp
private static ConnectionParameterSets GetConnectionParameterSets()
{
   var parameterSet = new ConnectionParameterSet
   {
      Name = "serverCredentials",
      UIDefinition = new UIDefinition
      {
         DisplayName = "Server credentials",
         Description = "Connect by using a server URL, username, and password.",
      },
   };

   parameterSet.Parameters.Add("serverUrl", new ConnectionStringParameters
   {
      Type = ConnectionStringType.StringType,
      ParameterSource = ConnectionParameterSource.AppConfiguration,
      UIDefinition = new UIDefinition
      {
         DisplayName = "Server URL",
         Description = "The URL of the FTP server, for example ftp://host:21.",
         Constraints = new Constraints { Required = "true" },
      },
   });

   parameterSet.Parameters.Add("username", new ConnectionStringParameters
   {
      Type = ConnectionStringType.StringType,
      ParameterSource = ConnectionParameterSource.AppConfiguration,
      UIDefinition = new UIDefinition
      {
         DisplayName = "Username",
         Description = "The username for the FTP server.",
         Constraints = new Constraints { Required = "true" },
      },
   });

   parameterSet.Parameters.Add("password", new ConnectionStringParameters
   {
      Type = ConnectionStringType.SecureString,
      ParameterSource = ConnectionParameterSource.AppConfiguration,
      UIDefinition = new UIDefinition
      {
         DisplayName = "Password",
         Description = "The password for the FTP server.",
         Constraints = new Constraints { Required = "true" },
      },
   });

   return new ConnectionParameterSets
   {
      UIDefinition = new UIDefinition
      {
         DisplayName = "Connection",
         Description = "FTP server connection.",
      },
      Values = new[] { parameterSet },
   };
}
```

* **ConnectionParameterSets** contains the available sets in **Values**. Its **UIDefinition** describes the connection options in the designer.
* **ConnectionParameterSet** defines one connection option. **Name** identifies the set, and **UIDefinition** supplies the option's display name and description.
* **Parameters** contains the fields for a set. Each dictionary key, such as `serverUrl`, is the parameter name. Your connector uses this name to read the value from the connection parameters at runtime, for example, in **InvokeOperation()** or **GetBindingConnectionInformation()**.
* Each **ConnectionStringParameters** object works like the connection string in the Azure Cosmos DB example. **Type** set to **SecureString** marks sensitive values such as passwords, **ParameterSource** specifies app configuration as the value source, and **UIDefinition** supplies the field's label, description, and constraints.

To offer more than one connection option, create another **ConnectionParameterSet** with its own **Name** and **Parameters**, and add it to **Values**. Your runtime code must then handle the parameters from each set.

#### GetOperations()

The designer calls **GetOperations()** to retrieve the operations that the connector provides. In this example, the connector has one trigger operation, `receiveDocument`. The provider's constructor creates two collections: one with the operation's basic metadata and another with its operation manifest.

The following code belongs in the same service operation provider class as **GetService()**. The helper methods and collections are specific to this example, not interface requirements:

```csharp
private readonly List<ServiceOperation> serviceOperationsList;
private readonly InsensitiveDictionary<ServiceOperation> apiOperationsList;

public CosmosDbServiceOperationsProvider()
{
   this.serviceOperationsList = new List<ServiceOperation>();
   this.apiOperationsList = new InsensitiveDictionary<ServiceOperation>();

   this.apiOperationsList.AddRange(new InsensitiveDictionary<ServiceOperation>
   {
      { "receiveDocument", this.GetReceiveDocumentServiceOperation() },
   });

   this.serviceOperationsList.AddRange(new List<ServiceOperation>
   {
      { this.GetReceiveDocumentServiceOperation().CloneWithManifest(this.GetServiceOperationManifest()) },
   });
}

public IEnumerable<ServiceOperation> GetOperations(bool expandManifest)
{
   return expandManifest ? this.serviceOperationsList : this.GetApiOperations();
}

private IEnumerable<ServiceOperation> GetApiOperations()
{
   return this.apiOperationsList.Values;
}

private ServiceOperation GetReceiveDocumentServiceOperation()
{
   return new ServiceOperation
   {
      Name = "receiveDocument",
      Id = "receiveDocument",
      Type = "receiveDocument",
      Properties = new ServiceOperationProperties
      {
         Api = this.GetServiceOperationApi().GetFlattenedApi(),
         Summary = "Receive document",
         Description = "Receive document from Azure Cosmos DB",
         Visibility = Visibility.Important,
         OperationType = OperationType.ServiceProvider,
         BrandColor = "#0078D4", // Blue
         IconUri = new Uri("https://raw.githubusercontent.com/Azure/logicapps-connector-extensions/CosmosDB/src/CosmosDB/icon.png"),
         Trigger = TriggerType.Batch,
      },
   };
}
```

The example uses these parts to describe and return the operation:

* **apiOperationsList** stores the basic operation metadata by operation ID. **GetApiOperations()** returns the values in this collection.
* **serviceOperationsList** stores a copy of the operation with its manifest attached by **CloneWithManifest()**.
* **expandManifest** determines which collection **GetOperations()** returns: the manifest-expanded list when `true`, or the basic operations when `false`.
* **GetReceiveDocumentServiceOperation()** creates the trigger's metadata. **Name**, **Id**, and **Type** identify the operation; **Summary** and **Description** describe it in the designer.
* **Api** links the operation to the connector that owns it. Each operation carries a reference to its parent connector's metadata, such as the connector's name, ID, display name, icon, and connection parameters. The designer uses this information to show the operation under the correct connector and to determine which connection the operation needs. Because this metadata is the same metadata that **GetService()** returns, the example reuses **GetServiceOperationApi()** instead of defining it again, which keeps the connector and its operations consistent.
* **OperationType** identifies the operation as a service provider operation. **Visibility**, **BrandColor**, and **IconUri** describe its presentation in the designer. **Trigger** identifies it as a batch trigger.

The example's **GetServiceOperationManifest()** helper defines the trigger's connection reference, settings, and input and output schemas:

```csharp
private ServiceOperationManifest GetServiceOperationManifest()
{
   return new ServiceOperationManifest
   {
      ConnectionReference = new ConnectionReferenceFormat
      {
         ReferenceKeyFormat = ConnectionReferenceKeyFormat.ServiceProvider,
      },
      Settings = new OperationManifestSettings
      {
         SecureData = new OperationManifestSettingWithOptions<SecureDataOptions>(),
         TrackedProperties = new OperationManifestSetting
         {
            Scopes = new OperationScope[] { OperationScope.Trigger },
         },
      },
      InputsLocation = new InputsLocation[]
      {
         InputsLocation.Inputs,
         InputsLocation.Parameters,
      },
      Outputs = new SwaggerSchema
      {
         Type = SwaggerSchemaType.Object,
         Properties = new OrdinalDictionary<SwaggerSchema>
         {
            {
               "body", new SwaggerSchema
               {
                  Type = SwaggerSchemaType.Array,
                  Title = "Receive document",
                  Description = "Receive document from Azure Cosmos DB",
                  Items = new SwaggerSchema
                  {
                     Type = SwaggerSchemaType.Object,
                     Properties = new OrdinalDictionary<SwaggerSchema>
                     {
                        {
                           "contentData", new SwaggerSchema
                           {
                              Type = SwaggerSchemaType.String,
                              Title = "Content",
                              Format = "byte",
                              Description = "content",
                           }
                        },
                        {
                           "Properties", new SwaggerSchema
                           {
                              Type = SwaggerSchemaType.Object,
                              Title = "documentProperties",
                              AdditionalProperties = new JObject
                              {
                                 { "type", "object" },
                                 { "properties", new JObject { } },
                              },
                              Description = "Document DB data properties",
                           }
                        },
                     },
                  },
               }
            },
         },
      },
      Inputs = new SwaggerSchema
      {
         Type = SwaggerSchemaType.Object,
         Properties = new OrdinalDictionary<SwaggerSchema>
         {
            {
               "databaseName", new SwaggerSchema
               {
                  Type = SwaggerSchemaType.String,
                  Title = "Database name",
                  Description = "Database name",
               }
            },
            {
               "collectionName", new SwaggerSchema
               {
                  Type = SwaggerSchemaType.String,
                  Title = "Collection name",
                  Description = "Collection name",
               }
            },
            {
               "connectionStringSetting", new SwaggerSchema
               {
                  Type = SwaggerSchemaType.String,
                  Title = "Connection String",
                  Default = "CosmosDB-connectionString",
                  Description = "Connection-string",
               }
            },
         },
         Required = new string[]
         {
            "databaseName",
            "collectionName",
         },
      },
      Connector = this.GetServiceOperationApi(),
      Trigger = TriggerType.Batch,
      Recurrence = new RecurrenceSetting
      {
         Type = RecurrenceType.None,
      },
   };
}
```

The manifest includes the following metadata:

* **ConnectionReference** specifies that the operation uses a service provider connection.
* **Settings** describes secure data and tracked properties for the trigger. **InputsLocation** identifies where the operation's inputs appear.
* **Inputs** defines the database name, collection name, and connection-string setting. The database and collection names are required.
* **Outputs** defines an object with a `body` array of documents. The designer uses the schema to offer output properties as dynamic content.
* **Connector** reuses the service metadata. **Trigger** marks this operation as a batch trigger, and **Recurrence** specifies no recurrence.

> [!TIP]
>
> The **Inputs** and **Outputs** properties use **SwaggerSchema** objects, which follow the OpenAPI (Swagger) schema format. Before you write these schemas in code, create or generate an OpenAPI definition that describes your operation's inputs and outputs. You can then use that definition as a reference for building the corresponding **SwaggerSchema** objects, which makes the schemas easier to design, review, and keep consistent.

#### GetBindingConnectionInformation()

To use the Azure Functions-based trigger type, the following method provides the required connection parameters information to the Azure Functions trigger binding.

```csharp
public string GetBindingConnectionInformation(string operationId, InsensitiveDictionary<JToken> connectionParameters)
{
   return ServiceOperationsProviderUtilities
      .GetRequiredParameterValue(
         serviceId: ServiceId,
         operationId: operationId,
         parameterName: "connectionString",
         parameters: connectionParameters)?
      .ToValue<string>();
}
```

#### InvokeOperation()

The Azure Logic Apps runtime calls this method each time one of your connector's actions runs in a workflow. In this method, you implement the action's business logic, such as calling a service by using an HTTP client, an SDK, or another client that your connector requires. The method has the following parameters:

* **operationId** identifies the action to run. If your connector has multiple actions, use this value to decide which logic to run. The value matches the operation ID that **GetOperations()** returns.
* **connectionParameters** contains the connection values that the workflow provides, such as the connection string defined by **ConnectionParameters** in **GetServiceOperationApi()**.
* **serviceOperationRequest** contains the action's input values, which match the **Inputs** schema in the operation manifest.

The method returns a **ServiceOperationResponse** that contains the action's result. The workflow can use this result in later steps, based on the **Outputs** schema in the operation manifest.

The example Azure Cosmos DB custom built-in connector has only a trigger and no actions. The runtime doesn't call **InvokeOperation()** for triggers, so the example throws a **NotImplementedException**. The method is still required because it's part of the **IServiceOperationsProvider** interface:

```csharp
public Task<ServiceOperationResponse> InvokeOperation(string operationId, InsensitiveDictionary<JToken> connectionParameters, ServiceOperationRequest serviceOperationRequest)
{
   throw new NotImplementedException();
}
```

For an example that implements an action, review [InvokeOperation()](custom-connector-overview.md#invokeoperation).

#### GetFunctionTriggerType()

To use an Azure Functions-based trigger as a trigger in your connector, you have to return the string that's the same as the **type** parameter in the Azure Functions trigger binding.

The following example returns the string for the out-of-the-box built-in Azure Cosmos DB trigger, `"type": "cosmosDBTrigger"`:

```csharp
public string GetFunctionTriggerType()
{
   return "cosmosDBTrigger";
}
```

#### GetFunctionTriggerDefinition()

This method has a default implementation, so you don't need to explicitly implement this method. However, if you want to update the trigger's default behavior, such as provide extra parameters that the designer doesn't expose, you can implement this method and override the default behavior.

<a name="register-connector"></a>

## Register your connector

To register your custom built-in connector as an Azure Functions extension, first create an extension class that registers the service operation provider. If your trigger requires a data conversion, register a converter in the extension. Then create a startup class that adds the extension and service operation provider to the Azure Functions host.

The following sections show how to register your custom built-in connector as an Azure Functions extension.

### Register the service provider

Create the **CosmosDbServiceProvider** Azure Functions extension class, which implements the **IExtensionConfigProvider** interface. Its constructor registers the **CosmosDbServiceOperationsProvider** from the preceding section with the Azure Logic Apps service operations provider. For more information, review [Register Azure Functions binding extensions](../azure-functions/functions-bindings-register.md).

The Azure Functions host calls **Initialize()** when it initializes the extension. Use this method to register any binding rules or converters that the extension needs. In this example, the method registers a converter that changes documents from the built-in [Azure Cosmos DB trigger for Azure Functions](../azure-functions/functions-bindings-cosmosdb-v2-trigger.md?tabs=in-process%2Cfunctionsv2&pivots=programming-language-csharp) into a **JObject** array. The **IExtensionConfigProvider** interface requires **Initialize()**, but you can leave the method empty if your extension doesn't need any initialization.

> [!IMPORTANT]
>
> The following sample code comes from the linked sample project and uses the **Microsoft.Azure.Documents.Document** type from the Azure Cosmos DB v2 SDK, which is available only with **Microsoft.Azure.WebJobs.Extensions.CosmosDB** version 3.x. This type isn't available in the 4.x binding that the .NET 8 **Microsoft.Azure.Workflows.WebJobs.Extension** package includes, so this code doesn't compile as-is in the .NET 8 project. With the 4.x binding, the trigger delivers JSON-serializable items directly, so you can usually remove the **Document** converter and leave the **Initialize()** method empty, or convert from **JArray** instead. Adapt and test the code for your binding version. This part is added for clarification only.

```csharp
using Microsoft.Azure.Documents;
using Microsoft.Azure.WebJobs.Description;
using Microsoft.Azure.WebJobs.Host.Config;
using Microsoft.Azure.Workflows.ServiceProviders.Abstractions;
using Microsoft.WindowsAzure.ResourceStack.Common.Json;
using Newtonsoft.Json.Linq;
using System.Collections.Generic;

namespace Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB
{
   [Extension("CosmosDbServiceProvider", configurationSection: "CosmosDbServiceProvider")]
   public class CosmosDbServiceProvider : IExtensionConfigProvider
   {
      // Initialize a new instance for the CosmosDbServiceProvider class.
      public CosmosDbServiceProvider(ServiceOperationsProvider serviceOperationsProvider, CosmosDbServiceOperationsProvider operationsProvider)
      {
         serviceOperationsProvider.RegisterService(serviceName: CosmosDbServiceOperationsProvider.ServiceName, serviceOperationsProviderId: CosmosDbServiceOperationsProvider.ServiceId, serviceOperationsProviderInstance: operationsProvider);
      }

      // Convert the Azure Cosmos DB Document array to a generic JObject array.
      public static JObject[] ConvertDocumentToJObject(IReadOnlyList<Document> data)
      {
         List<JObject> jobjects = new List<JObject>();

         foreach(var doc in data)
         {
            jobjects.Add((JObject)doc.ToJToken());
         }

         return jobjects.ToArray();
      }

      // In the Initialize method, you can add any custom implementation.
      public void Initialize(ExtensionConfigContext context)
      {
         // Convert the Azure Cosmos DB Document list to a JObject array.
         context.AddConverter<IReadOnlyList<Document>, JObject[]>(ConvertDocumentToJObject);
      }
   }
}
```

### Add a converter

Azure Logic Apps has a generic way to handle any Azure Functions built-in trigger by using the **JObject** array. However, if you want to convert the read-only list of Azure Cosmos DB documents into a **JObject** array, you can add a converter. When the converter is ready, register the converter as part of **ExtensionConfigContext** as shown earlier in this example:

```csharp
// Convert the Azure Cosmos DB  document list to a JObject array.
context.AddConverter<IReadOnlyList<Document>, JObject[]>(ConvertDocumentToJObject);
```

### Create the startup job

Create a startup class to load **CosmosDbServiceProvider** and make **CosmosDbServiceOperationsProvider** available through dependency injection. This registration is required because the **CosmosDbServiceProvider** constructor takes a **CosmosDbServiceOperationsProvider** instance, which the Azure Functions host supplies through dependency injection.

1. Apply the **[assembly:WebJobsStartup]** attribute to identify the startup class.

1. Implement the **IWebJobsStartup** interface. In the **Configure()** method, register the extension and the service operation provider.

   For example, the following code snippet shows the startup class implementation for the sample custom built-in Azure Cosmos DB connector:

   ```csharp
   using Microsoft.Azure.WebJobs;
   using Microsoft.Azure.WebJobs.Hosting;
   using Microsoft.Extensions.DependencyInjection.Extensions;

   [assembly: Microsoft.Azure.WebJobs.Hosting.WebJobsStartup(typeof(Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB.CosmosDbServiceProviderStartup))]

   namespace Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB
   {
      public class CosmosDbServiceProviderStartup : IWebJobsStartup
      {
         public void Configure(IWebJobsBuilder builder)
         {
            builder.AddExtension<CosmosDbServiceProvider>();
            builder.Services.TryAddSingleton<CosmosDbServiceOperationsProvider>();
         }
      }
   }
   ```

   For more information, review [Register services - Use dependency injection in .NET Azure Functions](../azure-functions/functions-dotnet-dependency-injection.md#register-services).

### Class library diagram for implemented classes

When you're done, review the following class diagram that shows the connector classes in the compiled assembly:

* **CosmosDbServiceOperationsProvider**
* **CosmosDbServiceProvider**
* **CosmosDbServiceProviderStartup**

![Conceptual code map diagram that shows complete class implementation.](./media/create-custom-built-in-connector-standard/methods-implementation-code-map-diagram.png)

## Package your connector

The preceding sections show code snippets, not a complete class library. Before you package the connector, make sure your project includes the complete implementation and its dependencies.

> [!NOTE]
>
> The linked sample project targets .NET Core 3.1, uses different class names, and explicitly references **Microsoft.Azure.WebJobs.Extensions.CosmosDB** version 3.0.3, which conflicts with the 4.x version that the .NET 8 **Microsoft.Azure.Workflows.WebJobs.Extension** package requires. Adapt and test the sample, including any code that uses **Microsoft.Azure.Documents** types, before using it with the .NET 8 project described in this article.

1. In the connector project's **CosmosDbConnector.csproj** file, add the following property group inside the `Project` element. If these properties already exist, update their values instead.

   ```xml
   <PropertyGroup>
     <AssemblyName>Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB</AssemblyName>
     <PackageId>Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB</PackageId>
     <Version>1.0.0</Version>
   </PropertyGroup>
   ```

   **AssemblyName** determines the compiled DLL's name. **PackageId** and **Version** identify the NuGet package. For your own connector, choose a unique package ID and adjust the names in the following steps.

1. From the connector project directory, build and package the class library:

   ```bash
   dotnet pack --configuration Release --output ./bin/Release
   ```

   The command produces these files:

   * **bin/Release/net8.0/Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB.dll**: The compiled connector assembly, containing the connector classes.
   * **bin/Release/Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB.1.0.0.nupkg**: The NuGet package, containing the DLL and package metadata.

The DLL is an individual connector assembly, not an extension bundle. The NuGet package lists its package dependencies; it doesn't necessarily contain those dependencies. If your connector references other projects, package them separately and make their packages available to NuGet. When you change and rebuild the connector, increment the package version so that NuGet doesn't reuse a cached package with the same version. For more information, review [Create a NuGet package with the dotnet CLI](/nuget/create-packages/creating-a-package-dotnet-cli).

### Host your NuGet package

For local development, you can use the directory containing the **.nupkg** file as a NuGet source, as shown in the next section. To share the connector with your team or restore it in a build pipeline, publish the package to a NuGet feed. Options include:

* **Azure Artifacts**: Host the package in an Azure DevOps feed. For setup and publishing instructions, see [Publish NuGet packages with Azure Artifacts](/azure/devops/artifacts/nuget/publish).
* **GitHub Packages**: Host the package in GitHub's NuGet registry. GitHub Actions artifacts aren't a NuGet feed. For publishing, authentication, and restore instructions, see [Working with the NuGet registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry).
* **NuGet.org**: Publish the package publicly if you intend to make the connector available to everyone. For more information, see [Publish NuGet packages](/nuget/nuget-org/publish-a-package).

For a hosted feed, use its NuGet source URL instead of the local directory in the following installation steps. Configure authentication for developers and any build pipelines that restore the package by following the feed provider's guidance. Don't commit credentials or access tokens to source control.

## Install your connector

Add the connector's NuGet package to your Standard logic app project. The Azure Functions host also needs extension metadata that identifies the startup class and access to the connector DLL. For local development, this metadata can be in the workflow extension bundle's **extensions.json** file.

1. In Visual Studio Code, create a Standard logic app project.

   By default, Visual Studio Code creates an extension bundle-based (Node.js) project. To use your own built-in connector, you need a NuGet package-based (.NET) project. For conversion steps, see [Convert your project to NuGet package-based (.NET)](create-standard-workflows-visual-studio-code.md#convert-project-nuget).

   > [!IMPORTANT]
   >
   > You can't undo the conversion.

1. Configure a NuGet source for the connector package and sources for its dependencies. For example, if the connector and logic app project directories are siblings, add these entries to a **NuGet.Config** file in the logic app project directory:

   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <configuration>
     <packageSources>
       <add key="localConnector" value="../CosmosDbConnector/bin/Release" />
       <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
     </packageSources>
   </configuration>
   ```

   Adjust the local path to the directory containing the **.nupkg** file. If you already have a **NuGet.Config** file, add any missing sources without replacing your existing configuration. Include any other feeds needed to restore your dependencies.

1. From the logic app project directory, add the package reference:

   ```bash
   dotnet add package Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB --version 1.0.0
   ```

For a .NET 10 NuGet-based project, use project-level extension metadata instead of editing the bundle. Follow the migration guidance in [Create your class library project](#create-your-class-library-project).

For local development, if the host loads extensions from the workflow extension bundle, register the startup class in that bundle:

> [!IMPORTANT]
>
> Changes to a cached bundle can affect other projects that use the same bundle version and can be lost when the bundle is updated. Preserve existing extension registrations and avoid overwriting bundled assemblies.

1. Stop the local logic app host. Locate the `bin` directory for the workflow extension bundle version that your host uses. For example, the default location on Windows is under `%USERPROFILE%\.azure-functions-core-tools\Functions\ExtensionBundles\Microsoft.Azure.Functions.ExtensionBundle.Workflows\<bundle-version>\bin`. On macOS or Linux, the equivalent location is under `~/.azure-functions-core-tools/Functions/ExtensionBundles/Microsoft.Azure.Functions.ExtensionBundle.Workflows/<bundle-version>/bin`.

1. Copy the connector DLL from **bin/Release/net8.0** in the connector project to the bundle's `bin` directory. The host must also be able to resolve the connector's dependencies. If required dependencies aren't already available to the host, make compatible assemblies available without overwriting existing bundle assemblies.

1. In that directory's **extensions.json** file, add the following object to the existing `extensions` array. The `typeName` value identifies the startup class and the assembly containing it. Keep the existing entries and use a unique `name` for your connector.

   ```json
   {
     "name": "CustomCosmosDbConnector",
     "typeName": "Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB.CosmosDbServiceProviderStartup, Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB"
   }
   ```

1. Restart the local logic app host.

If your project uses generated project-level extension metadata instead of a bundle, check that its **extensions.json** identifies your startup class and that the host can resolve the connector assembly and dependencies.

The sample repository's [**add-extension.ps1**](https://github.com/Azure/logicapps-connector-extensions/blob/main/src/Common/tools/add-extension.ps1) illustrates package and bundle registration for an older sample. It uses a `netcoreapp3.1` output path and a different startup class name, so don't use it unchanged with this article's .NET 8 example.

## Test your connector

1. In Visual Studio Code, open your Standard logic app and blank workflow in the designer.

1. On the designer surface, select **Choose an operation** to open the connector operations picker.

1. Under the operations search box, select **Built-in**. In the search box, enter **cosmos db**.

   The operations picker shows your custom built-in connector and trigger, for example:

   ![Screenshot showing Visual Studio Code and the designer for a Standard logic app workflow with the new custom built-in Azure Cosmos DB connector.](./media/create-custom-built-in-connector-standard/visual-studio-code-built-in-connector-picker.png)

1. From the **Triggers** list, select your custom built-in trigger to start your workflow.

1. On the connection pane, provide the following property values to create a connection, for example:

   | Property | Required | Value | Description |
   |----------|----------|-------|-------------|
   | **Connection name** | Yes | <*Azure-Cosmos-DB-connection-name*> | The name for the Azure Cosmos DB connection to create |
   | **Connection String** | Yes | <*Azure Cosmos DB-DB-connection-string*> | The connection string for the Azure Cosmos DB database collection or lease collection where you want to add each new received document. |

   ![Screenshot showing the connection pane when using the connector for the first time.](./media/create-custom-built-in-connector-standard/visual-studio-code-built-in-connector-create-connection.png)

1. When you're done, select **Create**.

1. On the trigger properties pane, provide the following property values for your trigger, for example:

   | Property | Required | Value | Description |
   |----------|----------|-------|-------------|
   | **Database name** | Yes | <*Azure-Cosmos-DB-database-name*> | The name for the Azure Cosmos DB database to use |
   | **Collection name** | Yes | <*Azure-Cosmos-DB-collection-name*> | The name for the Azure Cosmos DB collection where you want to add each new received document. |

   ![Screenshot showing the trigger properties pane.](./media/create-custom-built-in-connector-standard/visual-studio-code-built-in-connector-trigger-properties.png)

   For this example, in code view, the workflow definition, which is in the **workflow.json** file, has a `triggers` JSON object that appears similar to the following sample:

   ```json
   {
      "definition": {
         "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
         "actions": {},
         "contentVersion": "1.0.0.0",
         "outputs": {},
         "triggers": {
            "When_a_document_is_received": {
               "inputs":{
                  "parameters": {
                     "collectionName": "States",
                     "databaseName": "SampleCosmosDB"
                  },
                  "serviceProviderConfiguration": {
                     "connectionName": "cosmosDb",
                     "operationId": "receiveDocument",
                     "serviceProviderId": "/serviceProviders/CosmosDb"
                  },
                  "splitOn": "@triggerOutputs()?['body']",
                  "type": "ServiceProvider"
               }
            }
         }
      },
      "kind": "Stateful"
   }
   ```

   The connection definition, which is in the **connections.json** file, has a `serviceProviderConnections` JSON object that appears similar to the following sample:

   ```json
   {
      "serviceProviderConnections": {
         "cosmosDb": {
            "parameterValues": {
               "connectionString": "@appsetting('cosmosDb_connectionString')"
            },
            "serviceProvider": {
               "id": "/serviceProviders/CosmosDb"
            },
            "displayName": "myCosmosDbConnection"
         }
      },
      "managedApiConnections": {}
   }
   ```

1. In Visual Studio Code, on the **Run** menu, select **Start Debugging**. (Press F5)

1. To trigger your workflow, in the Azure portal, open your Azure Cosmos DB account. On the account menu, select **Data Explorer**. Browse to the database and collection that you specified in the trigger. Add an item to the collection.

   ![Screenshot showing the Azure portal, Azure Cosmos DB account, and Data Explorer open to the specified database and collection.](./media/create-custom-built-in-connector-standard/cosmos-db-account-test-add-item.png)

## Next steps

* [Source for sample custom built-in Azure Cosmos DB connector - Azure Logic Apps Connector Extensions](https://github.com/Azure/logicapps-connector-extensions/tree/CosmosDB/src/CosmosDB)

* [Built-in Service Bus trigger: batching and session handling](https://techcommunity.microsoft.com/blog/integrationsonazureblog/azure-logic-apps-running-anywhere---built-in-service-bus-trigger-batching-and-se/2079995)
