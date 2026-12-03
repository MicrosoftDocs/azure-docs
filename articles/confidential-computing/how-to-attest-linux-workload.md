---
title: Attest a Linux workload with dm-verity and IMA
titleSuffix: Azure Confidential Computing
description: Learn how to measure a read-only workload image with dm-verity and Linux IMA and verify it with Azure Attestation guest attestation and TPM attestation.
author: fmazilu-microsoft
ms.author: fmazilu
ms.service: azure-confidential-computing
ms.topic: how-to
ms.date: 11/16/2026
# Customer intent: As a developer using Linux confidential VMs, I want to verify the identity of a read-only workload image before authorizing access to protected resources.
---

# Attest a Linux workload with dm-verity and IMA

**Applies to:** :heavy_check_mark: Linux VMs

[Guest attestation](guest-attestation-confidential-vms.md) helps you verify that an Azure confidential virtual machine (VM) runs in a hardware-based trusted execution environment. To evaluate a workload image inside the VM, you also need measurements that identify that image.

This article describes how to combine Linux device-mapper verity (dm-verity), Integrity Measurement Architecture (IMA), and the VM's virtual Trusted Platform Module (vTPM). You prepare an approved, read-only workload image, measure its device-mapper configuration, and collect evidence that a relying party can use to compare the measured image with the approved image.

The flow uses two separate Microsoft Azure Attestation (MAA) operations, and each operation returns its own attestation token:

- **Guest attestation** verifies the confidential VM's hardware-backed evidence and returns a token that includes the public key of the vTPM attestation key (AK). Guest attestation doesn't accept or evaluate IMA logs.
- **TPM attestation** verifies a vTPM quote together with the TCG boot log and the IMA log, evaluates your TPM attestation policy, and returns a token that identifies the AK that signed the quote.

The relying party accepts the workload only when both tokens are valid, are fresh for the same request, and identify the same vTPM AK.

> [!NOTE]
> This article covers guest configuration, evidence collection, and the checks that the relying party must perform. It doesn't provide a complete MAA client implementation or a TPM attestation policy that extracts a dm-verity root digest. Verifying the VM environment through guest attestation doesn't by itself establish that a workload image is approved.

## How workload measurement works

The following mechanisms serve different purposes:

| Mechanism | Purpose |
| --- | --- |
| dm-verity | Checks filesystem blocks against a Merkle tree rooted in an approved digest and rejects corrupted data. |
| IMA measurement | Records device-mapper configuration changes in a runtime measurement log and extends measurements into a TPM platform configuration register (PCR), typically PCR 10. |
| TPM quote | Signs the selected PCR state and a fresh challenge issued by MAA during TPM attestation. |
| MAA TPM attestation | Validates the quote, the TCG boot log, and the IMA log, and issues the claims defined by your TPM attestation policy. |
| MAA guest attestation | Validates the confidential VM's hardware report and vTPM evidence, and establishes that the vTPM AK belongs to a hardware-protected confidential VM. |

dm-verity enforces integrity locally. IMA provides evidence for remote verification. PCR 10 doesn't contain the dm-verity root digest directly. It accumulates measurements from an ordered log that includes the device-mapper configuration.

The relying party uses the two MAA tokens to compare the measured root digest with an independently approved value.

## Choose the MAA operation for each requirement

Each requirement in this flow maps to a specific MAA operation. Don't send workload evidence to the guest attestation operation.

| Requirement | MAA operation | API and protocol | Client |
| --- | --- | --- | --- |
| Verify that the VM is a confidential VM and that the vTPM AK belongs to it | Guest attestation | [Attest Azure Guest](/rest/api/attestation/attestation/attest-azure-guest) (`POST {endpoint}/attest/AzureGuest`) | The [guest attestation client library](guest-attestation-confidential-vms.md) and [samples](guest-attestation-example.md). The library calls only this operation. |
| Verify the vTPM quote, TCG boot log, and IMA log, and evaluate the workload measurements by policy | TPM attestation | [Attest Tpm](/rest/api/attestation/attestation/attest-tpm) (`POST {endpoint}/attest/Tpm`) with [request message v2](/azure/attestation/virtualization-based-security-protocol#request-message-v2) of the TPM attestation protocol | An attestation client that collects the evidence and builds the TPM attestation protocol messages. You can send these messages by using an Azure Attestation client library, such as the .NET [AttestationClient.AttestTpm](/dotnet/api/azure.security.attestation.attestationclient.attesttpm) method. |
| Bind the two results and approve the workload image | None | Not applicable | The relying party, such as a release broker, performs these checks. |

The two tokens work together as follows:

1. The relying party issues a fresh, single-use challenge.
1. In the VM, the attestation client calls guest attestation with the challenge as its nonce. The guest attestation token includes the vTPM AK public key as the `HCLAkPub` key under `x-ms-isolation-tee` > `x-ms-runtime` > `keys`.
1. The attestation client calls TPM attestation with a vTPM quote signed by that AK, the TCG boot log, the IMA log, and the same challenge as relying party data (`rp_data`). The TPM attestation token includes the `aikPubHash` claim, which identifies the AK that signed the quote, and the claims issued by your TPM attestation policy.
1. The attestation client sends both tokens to the relying party.
1. The relying party validates both tokens, confirms that both carry its challenge, and confirms that `aikPubHash` matches `HCLAkPub` from the guest attestation token. This match shows that the quote, and the IMA measurements it covers, come from the vTPM of a hardware-protected confidential VM.

The TPM attestation token alone doesn't establish that the AK belongs to a confidential VM's vTPM. The guest attestation token alone doesn't contain workload measurements.

## Prerequisites

- A [Linux confidential VM](quick-create-confidential-vm-portal.md) with a vTPM and administrative access. Use a test VM to evaluate the configuration before incorporating it into your guest image.
- A guest kernel configured for IMA, IMA critical-data measurement, device-mapper IMA measurement, and dm-verity. Confirm that the guest exposes the IMA policy and measurement-log interfaces under `securityfs`. Kernel version alone doesn't establish that these features are enabled.
- The [veritysetup utility](https://man7.org/linux/man-pages/man8/veritysetup.8.html), [tpm2-tools](https://github.com/tpm2-software/tpm2-tools), and filesystem utilities installed where you run the corresponding commands.
- A read-only workload filesystem image, such as an unmounted ext4 image, and a separate file for its hash tree.
- A trusted build and signing process for approving workload images. Keep the private signing key outside the VM.
- A [Microsoft Azure Attestation (MAA) provider](/azure/attestation/overview) to act as the verifier. MAA evaluates each operation by using the provider's policy for that attestation type:
  - The guest attestation policy evaluates the confidential VM evidence.
  - The [TPM attestation policy](/azure/attestation/tpm-attestation-concepts) evaluates the TCG boot log and the IMA log, including `ima-buf` template events, and issues the workload claims. Its `required_pcr_mask` [configuration rule](/azure/attestation/policy-version-1-1) must match the PCRs that you quote.

  MAA is the evidence verifier. The relying party, such as a release broker, validates both MAA tokens and authorizes access.
- An attestation client in the VM that can call both guest attestation and TPM attestation. For details, see [Choose the MAA operation for each requirement](#choose-the-maa-operation-for-each-requirement).

Review the [guest attestation design](guest-attestation-confidential-virtual-machines-design.md) for the hardware-backed trust chain and attestation key. The quote example in this article assumes that IMA extends PCR 10 in the SHA-256 bank. Select the PCR and bank used by your guest if its configuration differs.

Replace all angle-bracketed placeholders in the commands with your own values.

## Build and approve the workload image

Run this step in your trusted build environment, before deploying the image to the VM.

1. Finish building the workload filesystem and unmount it. Don't modify it after generating the hash tree.

1. Create the hash tree and record the output from `veritysetup format`:

    ```bash
    veritysetup format "<data-image>" "<hash-image>" \
      --no-superblock \
      --format=1 \
      --hash=sha256 \
      --data-block-size=4096 \
      --hash-block-size=4096 \
      --hash-offset=0
    ```

    Use a separate hash-image file that doesn't contain data you need to retain. Record the root hash, salt, and data-block count from the output. This example uses format version 1, SHA-256, 4,096-byte data and hash blocks, and a hash offset of zero bytes.

1. Calculate cryptographic hashes of the completed filesystem image and hash-tree file:

    ```bash
    sha256sum "<data-image>" "<hash-image>"
    ```

1. Create an approval manifest containing the image hashes and sizes, root digest, salt, dm-verity format version, hash algorithm, block sizes, data-block count, and hash offset. Include the expected workload mapping name and your release validity requirements.

1. Sign the manifest through your workload-approval process. Configure the guest's trusted launcher and the verifier with the public key or certificate needed to verify that signature.

A root digest identifies an image; it doesn't establish that the image is approved. The verifier must obtain its approval policy independently of the guest.

## Load the IMA measurement policy

Run the remaining guest-side commands inside the confidential VM, not in Azure Cloud Shell.

1. Mount `securityfs` if it isn't already mounted:

    ```bash
    sudo mountpoint -q /sys/kernel/security || \
      sudo mount -t securityfs securityfs /sys/kernel/security
    ```

1. Create the measurement policy:

    ```bash
    sudo mkdir -p /etc/ima
    sudo tee /etc/ima/workload-policy >/dev/null <<'EOF'
    measure func=CRITICAL_DATA label=device-mapper template=ima-buf
    measure func=BPRM_CHECK mask=MAY_EXEC
    measure func=FILE_MMAP mask=MAY_EXEC
    EOF
    ```

    The `CRITICAL_DATA` rule measures device-mapper configuration. The execution rules add measurements for programs and executable file mappings; they don't replace the device-mapper rule. If your image already has an IMA policy, integrate these rules into that policy rather than replacing it with this example.

1. Load the policy before opening the workload mapping:

    ```bash
    sudo sh -c \
      'cat /etc/ima/workload-policy > /sys/kernel/security/ima/policy'
    ```

> [!IMPORTANT]
> IMA policy is kernel state and must be loaded on every boot. For a deployed image, load it through your trusted boot or initialization process before any workload mappings are created. Unless `CONFIG_IMA_WRITE_POLICY` is enabled, the kernel accepts only one custom policy load per boot. Don't continue if the policy fails to load.

Loading a policy doesn't measure an existing mapping retroactively. If you opened the workload mapping before loading the policy, stop the workload, unmount and close the mapping, and then open it again after the policy is active.

## Verify and activate the approved image

Deploy the filesystem image, hash-tree file, and signed approval manifest to the VM.

1. Verify the manifest signature by using the trusted approval key and enforce your release validity requirements. Before using any manifest values, reject invalid signatures, expired approvals, and releases that your policy no longer allows.

1. Verify the complete image files against the hashes and sizes in the signed manifest. Stop if either file doesn't match.

1. Open the dm-verity mapping with the approved parameters. This command uses the format, algorithm, block sizes, and offset from the build example. Replace the root digest, data-block count, and salt with the verified manifest values.

    > [!CAUTION]
    > The `--panic-on-corruption` option causes a guest kernel panic if dm-verity detects corrupted data. Evaluate the availability impact before using this option in production.

    ```bash
    sudo veritysetup open \
      "<data-image>" approved-workload "<hash-image>" "<root-digest>" \
      --no-superblock \
      --format=1 \
      --hash=sha256 \
      --data-block-size=4096 \
      --hash-block-size=4096 \
      --data-blocks="<data-block-count>" \
      --hash-offset=0 \
      --salt="<salt>" \
      --panic-on-corruption
    ```

1. Mount the resulting read-only mapping:

    ```bash
    sudo mkdir -p /opt/approved-workload
    sudo mount -o ro,nodev,nosuid \
      /dev/mapper/approved-workload /opt/approved-workload
    ```

    Start the workload only through your trusted launcher, using files from this mount. Keep writable application data on a separate filesystem.

1. Check for the device-mapper table-load event:

    ```bash
    sudo grep dm_table_load \
      /sys/kernel/security/integrity/ima/ascii_runtime_measurements
    ```

    The event uses the `ima-buf` template and is named `dm_table_load`, not `device-mapper`. Its buffer contains fields such as `name=approved-workload`, `target_name=verity`, and `root_digest=<digest>`. The ASCII log displays the buffer as hexadecimal data. To learn about the event format, see the Linux kernel [device-mapper IMA documentation](https://docs.kernel.org/admin-guide/device-mapper/dm-ima.html).

This local check confirms that a measurement was recorded; it isn't remote verification. A `dm_table_load` event records a table being loaded, not proof that a process is running from it.

## Collect the attestation evidence

Get a fresh, unpredictable challenge from the relying party. The relying party must keep the challenge, enforce its expiration, and accept it only once. Use the same challenge for both MAA operations.

### Get the guest attestation token

Use the [guest attestation client library](guest-attestation-confidential-vms.md) to call guest attestation (`/attest/AzureGuest`), and include the relying party's challenge as the nonce in the client payload. The library collects the hardware report, the vTPM AK certificate, and the other [vTPM evidence](guest-attestation-confidential-virtual-machines-design.md#vtpm-evidence), and sends them to MAA. Keep the returned token for the relying party.

The token returns the nonce in the `x-ms-runtime` > `client-payload` claim. Check how your client encodes the nonce, and have the relying party compare it by using the same encoding.

Guest attestation doesn't submit the IMA log, and the guest attestation token doesn't contain workload measurements.

### Get the TPM attestation token

The following steps prepare the evidence for [request message v2](/azure/attestation/virtualization-based-security-protocol#request-message-v2) of the TPM attestation protocol. Your attestation client sends the protocol messages to `/attest/Tpm`.

1. Start the TPM attestation protocol by sending the [init message](/azure/attestation/virtualization-based-security-protocol#init-message) to `/attest/Tpm`. MAA returns a `challenge` and a `service_context`. MAA's challenge is separate from the relying party's challenge.

1. Read the AK public key and the AK certificate from the Azure-reserved vTPM handles:

    ```bash
    sudo tpm2_readpublic -c 0x81000003 -f pem -o ak-public.pem
    sudo tpm2_nvread -C o 0x01C101D0 -o ak-cert-nv.bin
    openssl x509 -inform DER -in ak-cert-nv.bin -outform DER -out ak-cert.der
    ```

    The NV index is larger than the certificate, so the `openssl` command keeps only the DER-encoded certificate. The handles are documented in the [guest attestation design](guest-attestation-confidential-virtual-machines-design.md#azure-reserved-tpm-nv-indexes). Don't substitute a newly created, unendorsed TPM key.

1. Create the request key that signs the request message, and compute the quote's qualifying data from MAA's challenge. The qualifying data depends on the request key's [binding method](/azure/attestation/virtualization-based-security-protocol#key-object). For the `tpm_quote` binding, it's the hash, computed with the algorithm set in `hash_alg`, of the exact JSON Web Key (JWK) string that you send for the request key, followed by a zero byte and the decoded bytes of MAA's challenge.

1. Quote the PCRs that your TPM attestation policy requires, including PCR 10. In this example, `<qualifying-data-hex>` is the hexadecimal encoding of the qualifying data from the previous step:

    ```bash
    sudo tpm2_quote \
      -c 0x81000003 \
      -l sha256:0,1,2,3,4,5,6,7,10 \
      -q "<qualifying-data-hex>" \
      -m quote.msg \
      -s quote.sig \
      -o quote.pcrs \
      -g sha256
    ```

    This example quotes boot PCRs 0 through 7 and PCR 10. Set the policy's `required_pcr_mask` configuration rule to the same PCRs; its default value requires all 24 PCRs. A quote that doesn't include PCR 10 doesn't cover the IMA measurements.

1. Collect the TCG boot event log and the binary IMA log:

    ```bash
    sudo cat /sys/kernel/security/tpm0/binary_bios_measurements > tcg-log.bin
    sudo cat /sys/kernel/security/integrity/ima/binary_runtime_measurements \
      > ima-log.bin
    ```

    The TCG boot log doesn't replace the IMA runtime log. Submit both.

1. Build and submit the request message:

    - Set `rp_data` to the relying party's challenge and `challenge` to MAA's challenge.
    - In `tpm_att_data` > `current_attestation`, include the TCG log and the IMA log as `logs` entries of type `TCG` and `IMA`, in measurement order. Also include the AK certificate as `aik_cert`, the quoted PCR values as `pcrs`, and the quote message and signature as `quote` and `signature`.
    - Include the request key and the `service_context` that MAA returned.
    - Sign the request with the request key, and send it to `/attest/Tpm`.

1. Keep the TPM attestation token that MAA returns for the relying party. The token contains the `aikPubHash` claim, the relying party data, and the claims issued by your TPM attestation policy.

IMA can append events between the quote and the log collection. Collect the log immediately after the quote. If TPM attestation reports that the logs don't match the quoted PCR values, collect fresh evidence; don't ignore the mismatch.

## Verify the workload evidence

MAA validates the evidence submitted to each operation and evaluates the corresponding attestation policy. For TPM attestation, MAA validates the quote against the AK and checks the submitted logs against the quoted PCR values. Make sure that your TPM attestation policy's `required_pcr_mask` includes PCR 10, because a quote over other PCRs doesn't cover the IMA measurements.

The relying party then validates both tokens and makes the authorization decision. Before granting access, the relying party must complete the following checks:

1. Validate the signature, issuer, and lifetime of both tokens against your MAA provider. Confirm that both tokens carry the challenge that the relying party issued for this request: the guest attestation token in the `x-ms-runtime` > `client-payload` claim, and the TPM attestation token in its relying party data.
1. In the guest attestation token, require the confidential VM claims that your policy expects, such as the isolation type, compliance status, Secure Boot state, and vTPM state. Then read the AK public key from the `HCLAkPub` entry under `x-ms-isolation-tee` > `x-ms-runtime` > `keys`.
1. Confirm that the TPM attestation token's `aikPubHash` claim matches `HCLAkPub`. MAA computes `aikPubHash` as the [base64-encoded SHA-256 hash of the DER-encoded AK public key](/azure/attestation/policy-version-1-1#tpm-attestation). Encode `HCLAkPub` as a DER `SubjectPublicKeyInfo` structure, hash it with SHA-256, and compare the standard base64 encoding of the result. Reject the request if the values differ. Don't use the TPM attestation token's `aikValidated` claim as a substitute for this check.
1. Require TPM attestation policy claims derived from the IMA log that identify the expected workload mapping with `target_name=verity`. Verify the approval manifest's signature and release validity by using the relying party's trusted approval key and policy. Compare the measured root digest and security-relevant dm-verity parameters with the verified manifest. Reject configurations that bypass corruption checks.
1. Enforce the expected number and identity of workload mappings. Evaluate subsequent device-mapper events, including table changes, resume, removal, and rename events. Finding an approved root in one historical table-load event doesn't establish that the approved table is active.
1. Reject missing, malformed, unsupported, or ambiguous evidence. Reject the request if either token is missing, if the tokens carry different challenges, or if the TPM attestation token doesn't contain the workload claims that your policy issues.

Before you rely on this flow, confirm in a test environment that your TPM attestation policy issues claims derived from the `dm_table_load` event in the submitted IMA log. If the TPM attestation token doesn't contain those claims, it doesn't establish the workload's identity.

For local troubleshooting of the quote signature and PCR digest, you can use `tpm2_checkquote`. This command doesn't submit evidence to MAA:

```bash
tpm2_checkquote \
  -u ak-public.pem \
  -m quote.msg \
  -s quote.sig \
  -f quote.pcrs \
  -g sha256 \
  -q "<qualifying-data-hex>"
```

Use an AK public key that matches `HCLAkPub` in a validated guest attestation token, not a key trusted solely because the guest supplied it. This command doesn't validate the confidential VM trust chain, replay the IMA log, or approve a workload.

## Security considerations

- **Trust the measurement environment.** Hardware isolation by itself doesn't establish that the guest kernel, IMA policy, or workload launcher is approved. Protect these components as part of the guest image and evaluate them through your attestation policy.
- **Require both attestation tokens.** A TPM attestation token identifies the key that signed the quote but doesn't by itself establish that the key belongs to a confidential VM's vTPM. A guest attestation token establishes that but contains no workload measurements. Accept the workload only when both tokens identify the same AK and carry the same fresh challenge.
- **Distinguish measurement from execution.** A measured dm-verity configuration identifies a table at measurement time. Your trusted launcher must ensure that the intended workload uses that mapping, can't replace it, and can't load unapproved code from writable locations. A fresh quote doesn't guarantee that state remains unchanged afterward.
- **Distinguish measurement from appraisal.** IMA measurement records events; it doesn't reject unsigned executables. IMA appraisal is a separate, optional local control that can enforce file signatures, including for code on writable filesystems. It requires trusted certificates, signed files, appraisal rules, and enforcement configuration. It doesn't replace dm-verity or remote evidence verification.
- **Bind access to the attested guest.** Release secrets or authorize requests only after platform and workload checks succeed. Bind any subsequent protected exchange to the attested guest and intended recipient key; a valid quote alone doesn't secure that exchange.

## Troubleshoot measurement collection and attestation

| Symptom | Action |
| --- | --- |
| The IMA policy or log interface is missing. | Confirm that `securityfs` is mounted and the running kernel has the required IMA and device-mapper measurement support. |
| The kernel rejects the policy. | Check the kernel audit messages for the rejected rule. Confirm whether a custom policy was already loaded and whether the kernel allows additional policy writes. |
| No `dm_table_load` event appears. | Confirm that the device-mapper rule was active before opening the mapping. Look for the event name, not the policy label. Don't authorize the workload without its evidence. |
| The log doesn't reproduce the quoted PCR value. | Check the PCR bank, binary log format, and completeness of the log. Account for measurements added during collection and request fresh evidence when needed. |
| TPM attestation rejects the quote. | Confirm that the quote's qualifying data is derived from MAA's challenge, not the relying party's challenge. Confirm that the quoted PCRs match the policy's `required_pcr_mask` and that you submitted both the TCG log and the IMA log. |
| `aikPubHash` doesn't match `HCLAkPub`. | Confirm that both tokens come from the same VM and request. Hash the DER `SubjectPublicKeyInfo` encoding of the key, and compare by using standard base64 encoding with padding. |
| The TPM attestation token doesn't contain the expected workload claims. | Review the claims that your TPM attestation policy issues from the IMA log. Don't authorize the workload without them. |

## Next steps

- [Understand the confidential VM guest attestation design](guest-attestation-confidential-virtual-machines-design.md).
- [Use virtual TPMs in Azure confidential VMs](how-to-leverage-virtual-tpms-in-azure-confidential-vms.md).
- [Learn about TPM attestation and Linux IMA](/azure/attestation/tpm-attestation-concepts).
- [Review the TPM attestation protocol](/azure/attestation/virtualization-based-security-protocol).
