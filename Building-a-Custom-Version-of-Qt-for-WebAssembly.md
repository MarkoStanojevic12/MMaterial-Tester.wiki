# Building a Custom Version of Qt for WebAssembly

This guide explains how to build and configure a custom version of Qt for WebAssembly (WASM). Starting with **Qt 6.7**, the official Qt builds for WASM are no longer installable via the `aqt` installer. Building your own version allows you to strip unnecessary features, resulting in a smaller binary.

---

## Customizing Qt with `qt_lite.txt`

### Location of `qt_lite.txt`

The customization file, `qt_lite.txt`, is located in the `misc/` directory of the Qt repository. This file specifies the Qt features to enable or disable.

### Enabling Additional Features

To enable specific Qt components for new project requirements, update the `qt_lite.txt` file to include the necessary features.

---

## CI Caching for Custom Qt Builds

The CI pipeline includes a caching mechanism to store:

- **Custom Qt Builds**: Prebuilt versions of Qt configured with `qt_lite.txt`.
- **`aqt` Installed Qt Versions**: Standard Qt installations using the `aqt` installer.

### Clearing the CI Cache

If you modify the `qt_lite.txt` file to enable or disable features, clear the CI cache to ensure changes are applied.

#### Steps to Clear the Cache:
1. Navigate to the **Actions** section in your GitHub repository.
2. Select the **Cache** section.
3. Locate and clear the relevant cache entry.

---

## Additional Notes

- For new **MM (multimedia or other module)** features, ensure that the corresponding Qt features are enabled in `qt_lite.txt`.
- Regularly review and update the `qt_lite.txt` file and patches to align with your project needs.

---

By following this guide, you can maintain a lean and tailored version of Qt for your WebAssembly projects while leveraging CI efficiency.
