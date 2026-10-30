---
title: Refresh client authentication in Azure SignalR Service
description: Learn how to refresh authentication and update user claims on an Azure SignalR Service connection without reconnecting.
author: MoChilia
ms.author: shiyingchen
ms.service: azure-signalr-service
ms.topic: how-to
ms.date: 10/30/2026
---

# Refresh client authentication in Azure SignalR Service

Azure SignalR Service supports refreshing authentication on an existing connection without reconnecting. Clients can renew expiring authentication or apply updated user claims while keeping the connection open.

The feature uses the same server options and client APIs as [SignalR authentication refresh in .NET 11](/aspnet/core/release-notes/aspnetcore-11#signalr-authentication-refresh). This article describes the Azure SignalR Service setup. For client configuration, refresh notifications, and custom refresh policies, see the ASP.NET Core documentation.

## Prerequisites

- An application configured to use Azure SignalR Service and authenticate clients.
- For Default mode, .NET 11 or later and version 1.34.0 or later of `Microsoft.Azure.SignalR`.
- For Serverless mode, version 1.34.0 or later of `Microsoft.Azure.SignalR.Management`, or a version of the Azure Functions SignalR Service extension that supports authentication refresh.
- A .NET 11 or later SignalR client.

## Default mode

In an existing authenticated ASP.NET Core application, register Azure SignalR Service and enable refresh for the hub:

```csharp
builder.Services.AddSignalR().AddAzureSignalR();
```

```csharp
app.MapHub<ChatHub>("/chat", options =>
{
    options.EnableAuthenticationRefresh = true;
    options.CloseOnAuthenticationExpiration = true;
}).RequireAuthorization();
```

Azure SignalR Service SDK will handle authentication refresh at `{hubUrl}/refresh`.

`CloseOnAuthenticationExpiration` closes the connection when authentication expires. Enabling it is recommended so that connections close if authentication isn't refreshed before expiration.

Configure the client as described in the [ASP.NET Core authentication refresh documentation](/aspnet/core/release-notes/aspnetcore-11#signalr-authentication-refresh). Connect to your application's hub URL and configure your token provider to return a valid application access token for each refresh.

For a complete implementation, see the [Default mode authentication refresh sample](https://github.com/aspnet/AzureSignalR-samples/tree/main/samples/AuthRefreshSample/DefaultMode).

<!-- TODO: Verify the Default mode sample link after AuthRefreshSample is merged to main and before publishing this article. -->

## Serverless mode

In Serverless mode, your application hosts `POST {hubUrl}/negotiate` and `POST {hubUrl}/refresh`. Implement these endpoints with the Management SDK or Azure Functions SignalR Service bindings. Both endpoints must authenticate and authorize the application's clients.

### Use the Management SDK

Reuse a `ServiceHubContext` as described in [Use the Management SDK](signalr-howto-use-management-sdk.md).

In the negotiation endpoint, authenticate the user and call `NegotiateWithTokenLifetimeAsync`:

```csharp
var result = await serviceHubContext.NegotiateWithTokenLifetimeAsync(
    new NegotiationOptions
    {
        UserId = userId,
        Claims = claims,
        AuthenticationExpiresOn = expiresOn,
        CloseOnAuthenticationExpiration = true
    },
    cancellationToken);
```

Return JSON containing `url = result.Url`, `accessToken = result.AccessToken`, and `tokenLifetimeSeconds = result.TokenLifetimeSeconds`. Returning the lifetime lets clients schedule automatic refresh, so your application must also expose the refresh endpoint.

In the refresh endpoint, validate the new application credentials and read the private connection token from the `X-SignalR-Connection-Token` header. Reject a missing token; don't substitute the public connection ID. Then call:

```csharp
var result = await serviceHubContext.RefreshConnectionAuthenticationAsync(
    connectionToken,
    new RefreshConnectionAuthenticationOptions
    {
        Claims = claims,
        AuthenticationExpiresOn = expiresOn
    },
    cancellationToken);
```

After success, return JSON containing `accessToken = result.AccessToken` and `tokenLifetimeSeconds = result.TokenLifetimeSeconds`. Return an appropriate HTTP error if authentication or the SDK operation fails.

Derive `userId`, `claims`, and the future `expiresOn` from the validated application identity. Use the same identity mapping for negotiation and refresh; authentication refresh can't change the connection's user identifier. Omitting a new authentication expiration preserves the existing deadline rather than extending it.

For a complete endpoint implementation, see the [Management SDK authentication refresh sample](https://github.com/aspnet/AzureSignalR-samples/tree/main/samples/AuthRefreshSample/Serverless/Management).

<!-- TODO: Verify the sample links after AuthRefreshSample is merged to main and before publishing this article. -->

#### Add a refresh policy

Apply any additional refresh policy before calling `RefreshConnectionAuthenticationAsync`. Return HTTP 403 if your policy rejects the refreshed identity. If the policy needs the connection's current claims, retrieve them first:

```csharp
var previous = await serviceHubContext.GetConnectionClaimsAsync(
    connectionToken, cancellationToken);
```

Compare `previous.Claims` with the newly validated claims using your application's policy. Retrieve previous claims only when needed, handle SDK failures, and don't return a successful refresh response if the policy or SDK operation fails.

### Use Azure Functions SignalR Service bindings

Azure Functions applications can use SignalR Service input bindings instead of calling the Management SDK directly. Use the connection information binding for negotiation and the refresh input binding to refresh an existing connection. In the isolated worker model, the refresh attribute is `SignalRRefreshInput`; in the in-process model, it's `SignalRRefresh`.

Configure the refresh binding with the hub name and private connection token from the `X-SignalR-Connection-Token` request header. Ensure that the endpoints validate application credentials and apply the same user identity mapping. Return the connection information, including `tokenLifetimeSeconds`, from negotiation, and the refreshed `accessToken` and `tokenLifetimeSeconds` from refresh.

For binding configuration and endpoint examples, see the [authentication refresh sample](https://github.com/aspnet/AzureSignalR-samples/tree/main/samples/AuthRefreshSample).

<!-- TODO: Point to the Functions binding sample subdirectory when it is merged to main. -->

The client configuration is the same for both approaches and matches Default mode. For cross-origin browser clients, allow the trusted client origin, POST, and the `Authorization` and `X-SignalR-Connection-Token` headers in your application's CORS policy. Don't log connection tokens or access tokens.

Management SDK refresh supports both Transient and Persistent transports; use Persistent transport for multiple service endpoints. Subsequent upstream messages carry the refreshed claims; refresh itself doesn't trigger an upstream invocation.
