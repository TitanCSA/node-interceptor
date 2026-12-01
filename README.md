# node-interceptor

<!-- simple-start:start -->
Read keyboard and mouse input in a Node.js app.

[First steps](#first-steps) · [Develop](#sdk-and-packages) · [Maintain](https://github.com/TitanCSA/sdk-packages/blob/main/CONTRIBUTING.md)

## First steps

Install the Interceptor Keyboard & Mouse driver, then run the package's first example.
<!-- simple-start:end -->

<!-- full-version-contact:start -->
> [!IMPORTANT]
> **Version without the one-hour demo limit**
>
> In [Discord](https://discord.com/app), choose **Add Friend** and enter **`titancsa`**. Mention **node-interceptor** and ask for the full **Interceptor** driver. Purchase details are sent privately.
<!-- full-version-contact:end -->

**Node.js / TypeScript bindings for the Microsoft-signed Interceptor Keyboard & Mouse Windows kernel filter driver.** Receive input from individual devices, modify or block events, and send input through their Windows device paths.

**[Download](https://github.com/TitanCSA/node-interceptor/releases/latest)** · [API](docs/API.md) · [Build/tests](docs/BUILD.md) · [Driver](https://github.com/TitanCSA/Interceptor-Keyboard-Mouse)

Adapted from [Rami-Sabbagh/node-interception](https://github.com/Rami-Sabbagh/node-interception). The `Interception`, `Device`, stroke types, filters and wait/send/receive workflow are preserved. A new native bridge uses TitanCSA's demo driver. The original Interception driver/DLL is not installed.

## Install

1. Install a supported **Node.js 20+** runtime on **Windows 10 1709+ / Windows 11 x64**.
2. In your application folder, install the published [npm package](https://www.npmjs.com/package/interceptor-keyboard-mouse):

```powershell
npm install interceptor-keyboard-mouse@1.0.0
npx interceptor-keyboard-mouse /install
```

Accept the administrator prompt. **Restart Windows if requested**; setup exit `3010` means installation succeeded and a restart is needed. For the graphical setup use `npx interceptor-keyboard-mouse --ui`. Package installation itself never elevates or modifies drivers.

Run capture scripts from an **administrator terminal**. Prebuilt Node-API 8 addons are included for x64 and ia32 Node on x64 Windows; no C++ compiler or runtime dependencies are required to use the downloaded package. The npm package name is `interceptor-keyboard-mouse`; its setup command has the same name. API guides and examples are also available in the [central SDK folder](https://github.com/TitanCSA/sdk-packages/tree/main/projects/node-interceptor/node-interceptor-JavaScript-npm).

```powershell
npx interceptor-keyboard-mouse --status
npx interceptor-keyboard-mouse /uninstall
```

The installer uses the same setup engine as the driver's own console/UI installers. Close capture applications before uninstalling. The graphical installer also offers diagnostics and restart guidance. An existing overlapping combined Interceptor edition must be uninstalled with its own setup first.

The older GitHub archive `titancsa-node-interceptor-1.0.0.tgz` uses the module name `@titancsa/node-interceptor` and the `node-interceptor` setup command. The commands and example here use the npm package.

## Receive, change, forward

```javascript
const { Interception, FilterKeyState } = require('interceptor-keyboard-mouse');
const input = new Interception();

async function main() {
  try {
    input.setFilter('keyboard', FilterKeyState.ALL);
    for (;;) {
      const device = await input.wait();
      if (!device) break;
      const stroke = device.receive();
      if (!stroke) continue;
      if (stroke.code === 0x1e) stroke.code = 0x30; // A -> B.
      device.send(stroke);                         // Forward other keys too.
    }
  } finally {
    if (!input.isDestroyed()) input.destroy();
  }
}
main().catch(console.error);
```

Keyboard states use the original API convention: **DOWN=0**, **UP=1**; E0/E1 are additional flag bits. This differs from AutoHotkey callback states. Keyboard `code` is a hardware scan code, not a Unicode character or virtual-key code.

`receive()` removes an event from its queue. Forward it with `send()` to keep it, modify its fields to remap it, or deliberately omit `send()` to block it. `wait(1000)` resolves to a device or `null` on timeout. Native faults reject/throw detailed English errors with `win32Code`; they are not silently reported as empty input.

TypeScript declarations are bundled. `require()` and ESM named imports work with the CommonJS entry point. See [examples](examples) for monitoring, blocking a selected key, remapping A/B, inverted mouse movement and device-specific handling.

## Compatibility

For Node.js projects using the Interceptor Keyboard Mouse READ driver, use the [READ Node.js SDK and installation guide](https://github.com/TitanCSA/sdk-packages/tree/main/projects/Interceptor-Keyboard-Mouse-READ#install-a-binding). This adapter uses the classic Keyboard & Mouse driver.


- Devices **1–10 are keyboards**, **11–20 are mouse devices**. Query connected devices instead of assuming a particular ID; IDs belong to the current capture.
- Get devices by family, inspect hardware IDs, set keyboard/mouse state filters, synthesize or forward scan codes, movement, buttons and wheel data.
- Async and synchronous waits; one outstanding wait per context. Async waits leave the JS event loop available. `destroy()` cancels a pending async wait and restores passthrough.
- Bounded native queue; overflow/driver revocation/expiry stop capture and surface an error. Objects and pending waits remain safe when a context closes.
- **One capture application at a time** with this driver. Close the viewer/AutoHotkey bridge before starting your script. Nonzero original cross-context `setPrecedence()` returns an explicit unsupported error; multi-process priority/chaining is not emulated.
- Ten device identities per family per capture, including disconnected identities. Recreate the context after substantial hot-plug changes. No ARM64 prebuild is supplied. Electron uses the Node-API binary, but every Electron release has not been tested.

Unselected events are forwarded by the bridge worker; the adapter does not install a second driver or add per-device kernel filtering. JS pauses/slow processing can still delay selected input. No zero-latency or universal device compatibility claim is made. Physical **Ctrl+Alt+Delete** revokes capture.

## Demo, source and licensing

The matching Interceptor-Keyboard-Mouse demo driver source is available; see
[driver/README.md](driver/README.md) for build instructions and separate
evaluation-source terms. Those terms apply to Titan-authored driver code. Third-party
source licenses and existing application/SDK licenses remain applicable. Full/commercial
implementation and private signing or activation material are excluded.

The bundled driver is the existing **one-hour demo per Windows kernel boot**, beginning with the first capture and shared across this edition's applications. At expiry capture/injection stop; physical input returns to passthrough. Closing, reinstalling or changing wrappers does not reset the allowance. Windows **Restart** starts a new allowance. For an unrestricted driver, DM **`titancsa` on Discord**.

The complete user-mode addon/wrapper source and the two-file Interceptor SDK are included. **Demo/evaluation driver source is documented in [driver/README.md](driver/README.md).** The adapted Node wrapper is **LGPL-3.0-or-later**, the SDK/bridge carry their MIT notices, and the signed driver has [separate binary terms](licenses/DRIVER.txt). See [NOTICE](NOTICE) for exact upstream revisions and changes.

## Responsible use

For lawful automation, accessibility, input customization, testing and research. Users are responsible for authorization, laws and third-party rules. Illegal or unauthorized use is not endorsed. The software is provided **AS IS**, without warranties or liability to the extent permitted by law; existing license terms and non-excludable rights remain applicable.

<!-- central-sdk-packages:start -->
<a name="paquets-et-installation"></a>

## SDK and packages

Choose a language in the [SDK and package guide](https://github.com/TitanCSA/sdk-packages/tree/main/projects/node-interceptor#readme) for exact install commands and examples. If your example requires a driver or app, install it separately.
<!-- central-sdk-packages:end -->
