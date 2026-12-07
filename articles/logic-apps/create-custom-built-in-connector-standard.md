---
title: Create Built-in Connectors for Standard Workflows
description: Create your own built-in connectors for Standard workflows in Azure Logic Apps.
services: logic-apps
ms.suite: integration
ms.reviewer: estfan, daviburg, apseth, psrivas, azla
ms.topic: how-to
ms.update-cycle: 1095-days
ms.date: 12/07/2026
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

* An Azure Cosmos DB account, database, and container or collection. For more information, review [Quickstart: Create an Azure Cosmos DB account, database, container and items from the Azure portal](/azure/cosmos-db/sql/create-cosmosdb-resources-portal).

## High-level steps

The following outline describes the high-level steps to build the example connector:

1. Create a class library project.

1. In your project, add the **Microsoft.Azure.Workflows.WebJobs.Extension** NuGet package as a NuGet reference.

1. Provide the operations for your built-in connector by using the NuGet package to implement the methods for the interfaces named [**IServiceOperationsProvider**](custom-connector-overview.md#iserviceoperationsprovider) and [**IServiceOperationsTriggerProvider**](custom-connector-overview.md#iserviceoperationstriggerprovider).

1. Register your custom built-in connector with the Azure Functions runtime extension.

1. Install the connector for use.

## Create your class library project

1. In Visual Studio Code, create a .NET 8 class library project. For example, from a terminal, run the following command:

   ```bash
   dotnet new classlib --framework net8.0 --name CosmosDbConnector
   ```

1. In your project, add the **Microsoft.Azure.Workflows.WebJobs.Extension** NuGet package:

   ```bash
   dotnet add package Microsoft.Azure.Workflows.WebJobs.Extension
   ```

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
   return "CosmosDBTrigger";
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

When you're done, review the following class diagram that shows the implementation for all the classes in the **Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB.dll** extension bundle:

* **CosmosDbServiceOperationsProvider**
* **CosmosDbServiceProvider**
* **CosmosDbServiceProviderStartup**

![Conceptual code map diagram that shows complete class implementation.](./media/create-custom-built-in-connector-standard/methods-implementation-code-map-diagram.png)

## Install your connector

To add the NuGet reference from the previous section, in the extension bundle named **Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB.dll**, update the **extensions.json** file. For more information, go to the **Azure/logicapps-connector-extensions** repo, and review the PowerShell script named [**add-extension.ps1**](https://github.com/Azure/logicapps-connector-extensions/blob/main/src/Common/tools/add-extension.ps1).

1. Update the extension bundle to include the custom built-in connector.

1. In Visual Studio Code, which should have the **Azure Logic Apps (Standard) for Visual Studio Code** extension installed, create a logic app project, and install the extension package using the following PowerShell command:

   **PowerShell**

   ```powershell
   dotnet add package "Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB" --version 1.0.0  --source $extensionPath
   ```

   Alternatively, from your logic app project's directory using a PowerShell prompt, run the PowerShell script named [**add-extension.ps1**](https://github.com/Azure/logicapps-connector-extensions/blob/main/src/Common/tools/add-extension.ps1):

   ```powershell
   .\add-extension.ps1 {Cosmos-DB-output-bin-NuGet-folder-path} CosmosDB
   ```

   **Bash**

   To use Bash instead, from your logic app project's directory, run the PowerShell script with the following command:

   ```bash
   powershell -file add-extension.ps1 {Cosmos-DB-output-bin-NuGet-folder-path} CosmosDB
   ```

   If the extension for your custom built-in connector was successfully installed, you get output that looks similar to the following example:

   ```output
   C:\Users\{your-user-name}\Desktop\demoproj\cdbproj>powershell -file C:\myrepo\github\logicapps-connector-extensions\src\Common\tools\add-extension.ps1 C:\myrepo\github\logicapps-connector-extensions\src\CosmosDB\bin\Debug\CosmosDB

   Nuget extension path is C:\myrepo\github\logicapps-connector-extensions\src\CosmosDB\bin\Debug\
   Extension dll path is C:\myrepo\github\logicapps-connector-extensions\src\CosmosDB\bin\Debug\net8.0\Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB.dll
   Extension bundle module path is C:\Users\{your-user-name}\.azure-functions-core-tools\Functions\ExtensionBundles\Microsoft.Azure.Functions.ExtensionBundle.Workflows{version}
   EXTENSION PATH is C:\Users\{your-user-name}\.azure-functions-core-tools\Functions\ExtensionBundles\Microsoft.Azure.Functions.ExtensionBundle.Workflows\{version}\bin\extensions.json and dll Path is C:\myrepo\github\logicapps-connector-extensions\src\CosmosDB\bin\Debug\net8.0\Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB.dll
   SUCCESS: The process "func.exe" with PID 26692 has been terminated.
      Determining projects to restore...
      Writing C:\Users\{your-user-name}\AppData\Local\Temp\tmpD343.tmp`<br>
   info : Adding PackageReference for package 'Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB' into project 'C:\Users\{your-user-name}\Desktop\demoproj\cdbproj.csproj'.
   info : Restoring packages for C:\Users\{your-user-name}\Desktop\demoproj\cdbproj.csproj...
   info : Package 'Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB' is compatible with all the specified frameworks in project 'C:\Users\{your-user-name}\Desktop\demoproj\cdbproj.csproj'.
   info : PackageReference for package 'Microsoft.Azure.Workflows.ServiceProvider.Extensions.CosmosDB' version '1.0.0' updated in file 'C:\Users\{your-user-name}\Desktop\demoproj\cdbproj.csproj'.
   info : Committing restore...
   info : Generating MSBuild file C:\Users\{your-user-name}\Desktop\demoproj\cdbproj\obj\cdbproj.csproj.nuget.g.props.
   info : Generating MSBuild file C:\Users\{your-user-name}\Desktop\demoproj\cdbproj\obj\cdbproj.csproj.nuget.g.targets.
   info : Writing assets file to disk. Path: C:\Users\{your-user-name}\Desktop\demoproj\cdbproj\obj\project.assets.json.
   log : Restored C:\Users\{your-user-name}\Desktop\demoproj\cdbproj\cdbproj.csproj (in 1.5 sec).
   Extension CosmosDB is successfully added.

   C:\Users\{your-user-name}\Desktop\demoproj\cdbproj\>
   ```

1. If any **func.exe** process is running, make sure to close or exit that process before you continue to the next step.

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
