---
title: About custom traffic selectors
description: Learn about custom traffic selectors for VPN Gateway.
titleSuffix: Azure VPN Gateway
author: diberry
ms.service: azure-vpn-gateway
ms.topic: how-to
ms.date: 12/1/2026
ms.author: diberry
ms.reviewer: duau, tcsougan
---
# Custom traffic selectors for VPN Gateway

There are certain scenarios where you might not want to allow the entire virtual network address space or local network address space to negotiate traffic for a specific VPN Gateway connection. You can use custom traffic selectors to specify the address spaces that are allowed.

Custom traffic selectors are supported for both policy-based and route-based VPN gateways. The custom-configured traffic selectors are proposed only when a VPN gateway initiates the connection. A VPN gateway accepts any traffic selectors proposed by a remote gateway (on-premises VPN device). This behavior is consistent among all connection modes (`Default`, `InitiatorOnly`, and `ResponderOnly`).

## Portal

You can define traffic selectors in the Azure portal. You can either create a new connection with the required settings, or update an existing connection. In the following steps, we update an existing connection with the required settings.

1. In the Azure portal, navigate to **Virtual network gateways** and select the gateway you want to configure.
1. In the **Settings** section, select **Connections**.
1. Select the connection you want to configure.
1. Select **Configuration**.
1. On the Configuration page, Enable **Use policy based traffic selector**.
1. Select the **Connection Mode** you want to use. The options are **Default**, **InitiatorOnly**, and **ResponderOnly**. The default is **Default**.
1. Enable **Use custom traffic selectors**.
1. For **Local address range**, enter the address ranges that you want to use. The address ranges must be in CIDR notation. You can specify multiple address ranges by separating them with commas, or create separate lines for each address range.
1. For **Remote address range**, enter the address ranges that you want to use. The address ranges must be in CIDR notation. You can specify multiple address ranges by separating them with commas, or use multiple lines. The behavior is different depending on whether you use a single line or multiple lines. This behavior is described in the next sections.
1. **Save** the changes.

### Addresses on a single line

In the following example, a single QMSA with 3 TSi to 3 TSr is specified.

:::image type="content" source="./media/custom-traffic-selectors/same-line.png" alt-text="Screenshot showing custom traffic selector addresses using the same line." lightbox ="./media/custom-traffic-selectors/same-line.png":::

When you specify addresses on a single line, the behavior is as follows:

* When the addresses are specified on a single line, the tunnel comes up and creates a QMSA for the local range and remote range pairs.
* The QMSA is created for the entire range of addresses specified.

### Addresses on multiple lines

In the following example, addresses are specified on separate lines. When you specify addresses on separate lines, the behavior is different than when you specify addresses all on the same line.

:::image type="content" source="./media/custom-traffic-selectors/separate-lines.png" alt-text="Screenshot showing custom traffic selector addresses using multiple lines." lightbox ="./media/custom-traffic-selectors/separate-lines.png":::

When you specify addresses on separate lines, the behavior is as follows:

* When the tunnel comes up, it creates a QMSA for only the 1st line.
* The rest of the local range and remote range pairs aren't created until traffic is attempted. When traffic is attempted, it triggers to create a QMSA for that traffic.
* For QMSAs that aren't yet created, when packets are sent, the first few packets are unsuccessful until there's a QMSA for the traffic.

## PowerShell

You can define traffic selectors by using the `trafficSelectorPolicies` attribute on a connection via the [New-AzIpsecTrafficSelectorPolicy](/powershell/module/az.network/new-azipsectrafficselectorpolicy) Azure PowerShell command. For the specified traffic selector to take effect, be sure to [enable policy-based traffic selectors](vpn-gateway-connect-multiple-policybased-rm-ps.md#enablepolicybased).

1. Declare the variables. The following example shows how to declare the variables. You can use the same variables in the next steps.

   ```azurepowershell-interactive
   Select-AzSubscription -SubscriptionId "UPDATE THESUBSCRIPTION ID" 
   $rgname = "UPDATE THE RESOURCE GROUP NAME"
   $location = "UPDATE THE REGION NAME"
   $vnetGateway = Get-AzVirtualNetworkGateway -ResourceGroupName $rgname -Name "UPDATE THE VNET GATEWAY NAME"
   $localnetGateway = Get-AzLocalNetworkGateway -ResourceGroupName $rgname -Name "UPDATE THE VNET GATEWAY NAME"
   $sharedKey = "******"
   $vnetConnectionName = "UPDATE THE CONNECTION NAME"
   ```

1. Create the traffic selector policy. The following example shows how to create a traffic selector policy with a single line. To specify multiple address ranges, separate them with commas.

   ```azurepowershell-interactive
   $trafficSelectorPolicy = New-AzIpsecTrafficSelectorPolicy -LocalAddressRange ("10.30.0.4/32") -RemoteAddressRange ("10.50.0.0/24")
   New-AzVirtualNetworkGatewayConnection -ResourceGroupName $rgname -name $vnetConnectionName -location $location -VirtualNetworkGateway1 $vnetGateway -LocalNetworkGateway2 $localnetGateway -ConnectionType IPsec -RoutingWeight 3 -SharedKey $sharedKey -UsePolicyBasedTrafficSelectors $true -TrafficSelectorPolicy ($trafficSelectorPolicy) 
   ```

## Troubleshoot traffic selector mismatches

Traffic selectors define the local and remote address ranges that an IPsec security association (SA) can carry. During negotiation, the VPN peers agree on selectors for the SA. Packets must match those negotiated ranges to pass through the tunnel.

### Default wildcard traffic selectors

For a route-based VPN connection, when `UsePolicyBasedTrafficSelectors` is `false`, Azure VPN Gateway uses any-to-any (wildcard) traffic selectors by default. For IPv4, these selectors are `0.0.0.0/0` for both the local and remote address ranges. Routing determines which traffic is sent through the tunnel; wildcard selectors don't create routes or override network security rules.

Disabling policy-based traffic selectors doesn't mean that traffic selectors aren't used. An on-premises device can propose narrower selectors when it initiates negotiation, as described at the beginning of this article. Check the negotiated selectors rather than assuming that every active SA uses wildcard ranges.

When `UsePolicyBasedTrafficSelectors` is `true`, Azure uses prefix-based selectors. You can specify custom traffic selectors to control the ranges Azure proposes when it initiates the connection.

### Symptoms and diagnostics

A site-to-site VPN connection can appear connected while packets for some source and destination pairs are dropped because they don't match the selectors of the negotiated SA. Connectivity might work for one subnet but fail for another, or change after a tunnel rekey.

Look for the `IPSEC_SEND_TS_MISMATCH` error in gateway diagnostic output. This error indicates that outbound traffic doesn't match the traffic selectors of the IPsec SA. Also check the **Tunnel Egress TS Mismatch Packet Drop** and **Tunnel Ingress TS Mismatch Packet Drop** metrics for increasing drop counts.

To investigate:

1. [Configure VPN Gateway diagnostic logging](monitor-vpn-gateway.md) and collect logs while you reproduce the failing traffic.
1. Review `IKEDiagnosticLog` for IKE negotiation events and `TunnelDiagnosticLog` for tunnel state changes. Correlate the timestamps, peer IP addresses, and affected connection with traffic selector mismatch errors and packet drops.
1. Review the on-premises device's IPsec logs and active SAs to identify the negotiated local and remote ranges. Compare them with the source and destination addresses of the dropped packets.

### View the configuration and align selectors

1. Retrieve the connection configuration by using Azure CLI or Azure PowerShell. Replace the resource group and connection names with your values, and select the subscription that contains the connection.

   **Azure CLI**

   ```azurecli-interactive
   az network vpn-connection show --resource-group MyResourceGroup --name MyConnection --query "{usePolicyBasedTrafficSelectors:usePolicyBasedTrafficSelectors,trafficSelectorPolicies:trafficSelectorPolicies,ipsecPolicies:ipsecPolicies}" --output json
   ```

   **Azure PowerShell**

   ```azurepowershell-interactive
   $connection = Get-AzVirtualNetworkGatewayConnection -ResourceGroupName "MyResourceGroup" -Name "MyConnection"
   $connection | Select-Object UsePolicyBasedTrafficSelectors, TrafficSelectorPolicies, IpsecPolicies | ConvertTo-Json -Depth 10
   ```

   Examine `UsePolicyBasedTrafficSelectors` and `TrafficSelectorPolicies` to determine which selectors Azure is configured to propose. Examine `IpsecPolicies` to verify the associated encryption, integrity, and key exchange settings.

   > [!NOTE]
   > These commands return configured policies, not the live negotiated selectors for each SA. `IpsecPolicies` contains cryptographic settings, not traffic selector address ranges. An empty `TrafficSelectorPolicies` collection doesn't mean that no selectors are in use. When policy-based selectors are disabled, the default proposal is wildcard. Use negotiation diagnostics and the on-premises device's active SAs to confirm the effective selectors.

1. Validate the on-premises device's configuration. Check its encryption domains, proxy IDs, or phase 2 traffic selectors, depending on the device terminology. Azure's local ranges must correspond to the device's remote ranges, and Azure's remote ranges must correspond to the device's local ranges. Ensure that the negotiated ranges cover every required source and destination pair.

1. Align the selector configuration on both peers:
   * If the on-premises device supports route-based VPNs with wildcard selectors, configure compatible any-to-any selectors and keep `UsePolicyBasedTrafficSelectors` set to `false`.
   * If the device requires specific prefix pairs and the connection doesn't use VPN Gateway NAT rules, [enable policy-based traffic selectors](vpn-gateway-connect-multiple-policybased-rm-ps.md#enablepolicybased) and configure matching ranges. To specify custom ranges, use the portal or PowerShell steps earlier in this article. Ensure that the connection also has a compatible [IPsec/IKE policy](vpn-gateway-ipsecikepolicy-rm-powershell.md). If the connection uses VPN Gateway NAT rules, keep policy-based traffic selectors disabled and review compatible selector proposals with the on-premises administrator.

1. After applying the changes, coordinate tunnel renegotiation with the on-premises administrator. Renegotiation can briefly interrupt traffic. Generate traffic for each required address pair, verify the newly negotiated SAs, and confirm that traffic passes without new traffic selector mismatch errors or increasing mismatch drop counts.

### Example custom selector configuration

The following JSON fragment shows connection properties for custom traffic selectors. Azure's local network is `10.30.0.0/24`, and the on-premises network is `10.50.0.0/24`. On the on-premises device, configure `10.50.0.0/24` as local and `10.30.0.0/24` as remote.

```json
{
  "properties": {
    "usePolicyBasedTrafficSelectors": true,
    "trafficSelectorPolicies": [
      {
        "localAddressRanges": [
          "10.30.0.0/24"
        ],
        "remoteAddressRanges": [
          "10.50.0.0/24"
        ]
      }
    ]
  }
}
```

This fragment isn't a complete connection deployment. Retain the other required connection properties. You can use the default IPsec/IKE policy, or configure a custom policy if your on-premises device requires one. If traffic also needs to reach other subnets, include their ranges on both peers rather than leaving them outside the negotiated selectors.

### References

* [IPsec/IKE policy reference and configuration](vpn-gateway-ipsecikepolicy-rm-powershell.md)
* [Connect to on-premises policy-based VPN devices](vpn-gateway-connect-multiple-policybased-rm-ps.md)
* [VPN Gateway monitoring data reference](monitor-vpn-gateway-reference.md)

## Next steps

For more information about VPN Gateway, see the [VPN Gateway FAQ](vpn-gateway-vpn-faq.md).
