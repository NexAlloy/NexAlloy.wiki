Many issues encountered with this module stem from incorrect profile optimization. Before asking for help, please try the following steps to resolve common problems.

### Common Symptoms

These issues indicate that the LSPosed module is not correctly hooking into the target application.

| Application | Symptom |
| :--- | :--- |
| **Spotify** | Audio advertisements are still playing, and the "Premium" tab at the bottom does not disappear. |
| **YouTube** | Swipe controls, Background playback on lock screen not work. |

---

### Troubleshooting Steps

The fix depends on the **root environment** you are using.

#### 1. For Magisk Users

* **Step 1: Verify Magisk DenyList (or Zygisk DenyList)**
    * Ensure that the target applications (e.g., Spotify, YouTube) are **NOT** included in the Magisk DenyList (or Zygisk DenyList) configuration.
* **Step 2: Re-optimize**
    * In the **LSPosed Manager**, go to the Module Scope settings page.
    * **Long-press** on the target application(s) (e.g., Spotify, YouTube).
    * In the menu that appears, tap **"Re-optimize"**.

---

#### 2. For KernelSU Users

* **Step 1: Adjust App Profile in KernelSU Manager**
    * Open the **KernelSU Manager** application.
    * Go to the **Superuser** tab.
    * Find the target application(s) (e.g., Spotify, YouTube).
    * Set the app's **App Profile** to **Custom**.
    * **Disable** the **umount modules** toggle switch for that app.
* **Step 2: Re-optimize**
    * In the **LSPosed Manager**, go to the Module Scope settings page.
    * **Long-press** on the target application(s) (e.g., Spotify, YouTube).
    * In the menu that appears, tap **"Re-optimize"**.

### Still not working
If none of the above methods work, there must be other reasons causing the incorrect optimization profile. The **final solution** is to **reinstall the target application** whenever issues arise.   
If you discover a stable solution, please inform me through the support channels.