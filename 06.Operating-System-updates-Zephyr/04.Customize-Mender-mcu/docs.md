---
title: Customize Mender MCU
taxonomy:
    category: docs
---

You can customize the Mender MCU client's behavior on microcontrollers. However, Zephyr has no file system for configuration files, these settings are primarily configured at build time (Kconfig options) or by implementing code callbacks. Below are key areas you may want to adjust:

## Server URL and tenant token

By default, the Mender MCU client is configured to communicate with **hosted Mender USA**, which requires a Tenant Token for the device to authenticate to your account. The Mender server URL and tenant token can be set via Kconfig options:

* `MENDER_SERVER_HOST` – the base URL of the Mender server. By default, this points to hosted Mender (e.g., "https://hosted.mender.io"). If you are using a on-premises Mender server, set `CONFIG_MENDER_SERVER_HOST_ON_PREM=y` and change this to your server's URL​ with `CONFIG_MENDER_SERVER_HOST="https://mender.mydomain.org"`.
* `MENDER_SERVER_TENANT_TOKEN` – the authentication token associating the device with your hosted Mender tenant (`CONFIG_MENDER_SERVER_TENANT_TOKEN="<your token here>"`). This must be set for devices connecting to the hosted Mender​. You can obtain the token from your hosted Mender account in the "My organization" menu and compile it into the firmware. Always treat the tenant token as a secret. If you are using an on-premises Mender server (Open Source or Enterprise), you can leave this token empty or unset as it is not used in non-multi-tenant servers.

## Certificates and TLS

All communication with the Mender server and the Artifact storage is done over HTTPS. The Mender MCU client uses Zephyr's TLS API provided by Mbed TLS, and verifies the server certificates against the CA certificates you compile into the firmware. A microcontroller has no operating system Root CA store, so **you are responsible for the CA certificates on your devices and for keeping them up to date.**

!! If a device cannot verify the server certificate, it cannot connect to the Mender server and cannot receive the update that would fix its CA certificates. Recovering such a device may require flashing it with physical access, unless it has another way to receive updates.

### Which CA certificates to trust

* **Hosted Mender:** trust the **Root CA** and the **Fallback Root CA** of your hosted Mender server, and the Root CAs of the Artifact storage, as listed in [Root CAs used in hosted Mender](../../02.Overview/17.Requirements/docs.md#root-cas-used-in-hosted-mender). Public certificate authorities change their chains without notice, and hosted Mender switches to the Fallback Root CA if the primary one becomes unavailable.
* **On-premise server with a public certificate:** trust the Root CA of your certificate and at least one fallback Root CA you can switch to.
* **On-premise server with a self-signed certificate:** you **must** provision that self-signed CA or certificate on the device.

Do not trust intermediate certificates, only root certificates. Intermediates change much more often than roots.

### Adding the CA certificates

Use `tls_credential_add()` to add the CA certificates to the TLS stack before the client connects:

```c
tls_credential_add(TAG, TLS_CREDENTIAL_CA_CERTIFICATE, cert_data, cert_size);
```

The Mender MCU client uses up to three tags:

* `CONFIG_MENDER_NET_CA_CERTIFICATE_TAG_PRIMARY`: always enabled, meant for the Mender server.
* `CONFIG_MENDER_NET_CA_CERTIFICATE_TAG_SECONDARY`: enabled with `CONFIG_MENDER_NET_CA_CERTIFICATE_TAG_SECONDARY_ENABLED`, meant for the Artifact storage, which is on a different domain.
* `CONFIG_MENDER_NET_CA_CERTIFICATE_TAG_TERTIARY`: enabled with `CONFIG_MENDER_NET_CA_CERTIFICATE_TAG_TERTIARY_ENABLED`, for example for a secondary server URL.

On every connection, to the Mender server or to the Artifact storage, the client loads the CA certificates of all enabled tags into a single list of trusted certificates. A CA certificate in any enabled tag is trusted for every host, and every enabled tag must hold a credential, or the connection fails. Do not add the same CA certificate to more than one tag, as each copy uses Mbed TLS heap.

Each tag holds one credential. To trust more than one CA certificate under the same tag, for example the Root CA and the Fallback Root CA, concatenate the certificates into a single PEM bundle. A PEM credential must be NUL-terminated and `cert_size` must include the terminating NUL. A DER credential holds a single certificate.

The [integration example](https://github.com/mendersoftware/mender-mcu-integration?target=_blank) embeds the certificates with CMake's `generate_inc_file_for_target`, which turns a certificate file into a C array.

### Mbed TLS memory

Enable Zephyr's TLS support (`CONFIG_NET_SOCKETS_SOCKOPT_TLS=y`), RSA and ECDSA with the NIST P-256 and P-384 curves, and the SHA-256 and SHA-384 hashes, so the device can verify every chain listed in the Requirements page. The integration's `prj.conf` is an example.

Mbed TLS allocates the TLS record buffers, the server certificate chain and the trusted CA certificates from its own heap (`CONFIG_MBEDTLS_HEAP_SIZE`) on every connection. If the heap is too small, certificate verification fails with `-0x2700` (`MBEDTLS_ERR_X509_CERT_VERIFY_FAILED`) and the flag `MBEDTLS_X509_BADCERT_NOT_TRUSTED`, the same error as an untrusted certificate.

* Use at least 48 KB (`CONFIG_MBEDTLS_HEAP_SIZE=49152`) for hosted Mender with the Root CA, the Fallback Root CA and the Artifact storage Root CA. We recommend 56 KB (`CONFIG_MBEDTLS_HEAP_SIZE=57344`), which leaves room for additional CA certificates when a certificate authority changes its chain.
* Each additional trusted CA certificate needs about 2 KB more heap.
* Test the TLS connection to the Mender server and to the Artifact storage on your hardware before shipping, with the smallest heap you plan to use.

## Polling intervals

Microcontroller devices often need to manage network usage and power, so Mender's polling intervals may need tuning:

* `MENDER_CLIENT_UPDATE_POLL_INTERVAL` – how often the client polls the server for deployment updates.
* `MENDER_CLIENT_INVENTORY_REFRESH_INTERVAL` – how often the client sends inventory data to the server. 


In the demo application (mender-mcu-integration), these are set to  values suitable for demo purposes (30 seconds for update polling and 60 seconds for inventory refresh). For production deployments, however, default settings are much higher: seven days for both update polling and inventory refresh. Longer intervals help reduce power consumption and network load and are aligned with our fair usage policy. Running production devices with demo intervals (e.g., polling every 30 or 60 seconds) is considered unacceptable and may trigger rate limits. We strongly recommend that you adjust these intervals in your project to ensure both optimal performance and compliance with fair usage standards.

## Device identity

Every Mender device has an identity, which consists of one or more attributes that uniquely identify it. In Mender MCU, you must implement the **identity callback** in code to return the device's identity string​. A common choice is to use a hardware identifier such as a MAC address, chip unique ID, or a combination of attributes. For instance, on an ESP32, you could retrieve and use the base MAC address, like `mac=AA:BB:CC:DD:EE:FF`. The identity is sent to the Mender Server for device authentication. By default, if you do not implement an identity callback, the device will not have an identity and thus cannot be uniquely recognized by the server – so this is a required part of integration. Typically, you will write a small function that populates a buffer with the ID string and register it with the Mender client before activation. The identity callback is created by calling `mender_get_identity_cb` which is defined in the [client API](https://github.com/mendersoftware/mender-mcu/blob/main/include/mender/client.h?target=_blank). This callback is then registered to the MCU client as a part of the callback structure passed to `mender_client_init()`. 

Example of adding device identity:

```C
static mender_identity_t mender_identity = { .name = "mac", .value = "AA:BB:CC:DD:EE:FF"};

mender_err_t
mender_get_identity_cb(const mender_identity_t **identity) {
    if (NULL != identity) {
        *identity = &mender_identity;
        return MENDER_OK;
    }
    return MENDER_FAIL;
}

// Set up Mender client callbacks.
// Other callbacks (for networking, inventory, etc.) should be set as needed.
mender_client_callbacks_t mender_callbacks = {
    .get_identity = mender_get_identity_cb,
    // .network_connect = ...,
    // .restart = ...,
    // etc.
};

void setup_mender_client(void) {
    // Register your callbacks when initializing the Mender client.
    mender_client_init(&mender_client_config, &mender_callbacks);
}
```

More examples can be found inside the [mender-mcu-integration project](https://github.com/mendersoftware/mender-mcu-integration?target=_blank). 

## Device tier


By default, the `mender-mcu` sets the device tier to `micro`.
If your device requires more capabilities, you can change the tier using the Kconfig option `MENDER_DEVICE_TIER`.

## Inventory

Inventory data is additional information about the device that is reported to the Mender server such as device (or system) type, firmware version, hardware revision, etc. It is provided as key-value pairs which can be arbitrarily named. On Linux, inventory data is provided by executable scripts. On Zephyr, you can set up inventory data by constructing key-value pairs and passing them to the client with a callback. You can add an inventory callback by calling `mender_inventory_add_callback`, which is defined in the [inventory API](https://github.com/mendersoftware/mender-mcu/blob/main/include/mender/inventory.h?target=_blank). Callbacks and inventory data are either persistent or dynamic. Persistent data is only queried using the respective callback once, dynamic data is queried with the respective callback at every inventory refresh interval.

Example of adding a persistent callback:

```C
static mender_err_t
persistent_inventory_cb(mender_keystore_t **keystore, uint8_t *keystore_len) {
    static mender_keystore_t inventory[] = { { .name = "Name", .value = "Example value" } };
    *keystore = inventory;
    *keystore_len = 1;
    return MENDER_OK;
}

mender_inventory_add_callback(persistent_inventory_cb, true /* persistent */);
```

This registers one inventory item that the client will send on its inventory update together with some built-in inventory data​. In the example above, `mender_inventory_set()` is called with a static array of items; you could also build this dynamically (e.g., by reading system info). More examples can be found inside the [mender-mcu-integration project](https://github.com/mendersoftware/mender-mcu-integration?target=_blank). 

## Update Module (zephyr-image)

On the Mender Client, Update Modules are external executables or scripts that the Mender Client invokes to install a specific update type like a Debian package or a container. The Mender MCU client models the Update Modules API. Refer to the [Update Modules chapter in Mender Docs](https://docs.mender.io/artifact-creation/create-a-custom-update-module) for an introduction. In Mender MCU an Update Module is implemented as a set of C callback functions integrated directly into the firmware. This design makes update handling efficient on resource-constrained devices, while still following the standard Mender Update Module workflow (Download, Install, Reboot, Commit, etc.) behind the scenes.

By default, the **zephyr-image Update Module** is compiled in​. This module knows how to handle a Zephyr application binary: writing it to the inactive slot and coordinating with MCUboot for the swap. You do not need to modify this for Zephyr firmware updates on MCUboot integrated Zephyr boards.

### Custom Update Modules for Special Use Cases

The zephyr-image module covers the standard Zephyr and MCUboot update scenario. Still, Mender’s Update Module framework allows you to implement custom Update Modules to handle other use cases as needed. In Mender MCU, writing a custom module means coding a new set of C callback functions to perform whatever update logic you require and to register that module with the client. A typical use case is if you need to support a different bootloader than MCUboot for your board, or to update a separate MCU or CPU connected to your Zephyr device.

Implementing a custom Update Module involves defining the handler functions for the relevant update states and integrating them into the Mender client. It’s often helpful to use the zephyr-image module’s implementation as a reference – its source code is available in the [Mender MCU repository](https://github.com/mendersoftware/mender-mcu?target=_blank)​ for inspiration and to understand how each state is handled. By following the same patterns, you can tailor a custom Update Module to your device’s needs. You can also look at the dummy Noop Update Module in Mender MCU integration repository to get the barebones of an Update Module that does nothing and implement the states that are required for your update process. Remember to consult the Update Modules chapter for guidance on the expected state flow and behaviors for custom modules​.

## Other settings and callbacks

The Mender MCU client offers additional callbacks and settings:
* **Network connect/release callbacks**: If your device's network interface is not always on, you can provide callbacks to bring it up before an update check and bring it down after​. For instance, a device could power on a modem only when needed. If not required, these can be set to NULL (assuming the network is always available).
* **Reboot (restart) callback**: You can supply a callback that triggers a device reset. If needed, the client may call this to reboot the device after an update is installed​. Often, you can simply use Zephyr's `sys_reboot()` in this callback.
* **Authentication keys**: The Mender client will store its authentication keys and update state in flash. Ensure your Zephyr storage settings (such as enabling NVS or file storage if needed) are compatible. The client manages the specifics internally – on the first run, it generates a device key pair and persists the private key for future authentication.

In summary, customization is done by setting the appropriate **Kconfig options** for build-time configuration and implementing **C callbacks** for runtime behavior. In the next section, we list the essential configuration options and variables available.
