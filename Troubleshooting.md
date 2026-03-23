# `401 auth/user` & Connection Issues

If you encounter a **"401 auth/user"** error in VRCX, please follow this guide to troubleshoot your network environment.

### Prerequisite: Check your Credentials
Before proceeding, ensure that:
1. Your username and password are correct.
2. You can successfully log in to the [official VRChat website](https://vrchat.com/home/login).

**If you can log in to the website but VRCX still shows "401 auth/user," the issue is likely related to your network routing or environment.**

---

## Understanding the "401 auth/user" Error
VRCX uses the official VRChat API. The **401 auth/user** error indicates an authentication failure, meaning the VRChat servers have rejected your session or credentials.

Since every network environment is unique, the VRCX developers cannot "fix" these errors on your behalf. You will need to debug your own local network settings using the suggestions below.

## Potential Causes & Debugging Suggestions

### 1. IP Address Inconsistency
VRCX and the VRChat game client (or website) should ideally share the same network identity (IP address).
* **The Issue:** If your network routing changes while the app is running, or if VRCX is routed through a different gateway/node than your browser or the game client, the VRChat API may flag the session as invalid.
* **What to check:** Ensure that VRCX and the VRChat game are using the same network path. If you use routing software, try to keep the exit node consistent for both applications.

### 2. Network Proxies and Game Accelerators
Many users utilize third-party network tools or "game accelerators" to improve connectivity.
* **Process-Specific Routing:** Some accelerators only "boost" the game process (`VRChat.exe`), leaving VRCX to connect via your standard ISP or a different route. This discrepancy is a common cause of authentication errors.
* **Debugging:** Check if your network tool allows you to include the VRCX process in its routing path, or consider a system-wide routing method to ensure consistency.

### 3. IPv6 Connectivity
In certain regions or network configurations, IPv6 can cause intermittent authentication failures with VRChat's API endpoints.
* **Observation:** If you experience frequent session drops despite having a valid login, IPv6 might be interfering with the API handshake.
* **Test:** You may want to try temporarily disabling IPv6 in your Windows Network Adapter settings to see if the connection stabilizes.

### 4. VRChat Service Maintenance
Always verify if the issue is global before changing your settings.
* **Check:** [VRChat Status Page](https://status.vrchat.com/)
* If the API is undergoing maintenance or experiencing degraded performance, authentication errors may occur regardless of your local configuration.

---

> **Disclaimer:** These steps are provided as general guidance. Because VRCX relies on external API responses and local network conditions, we cannot provide a definitive solution for individual environment issues.