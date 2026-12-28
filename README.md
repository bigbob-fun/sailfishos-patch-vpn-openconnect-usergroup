# OpenConnect VPN "User group" field — Patchmanager patch for Sailfish OS

Adds a **User group** field to the advanced settings of OpenConnect VPN profiles. It sets `OpenConnect.Usergroup`, the same as `openconnect --usergroup`:

- **AnyConnect / Secure Client**: the authentication group of your headend. Some servers need a trailing slash, e.g. `group/`.
- **GlobalProtect**: `portal` or `gateway`.

connman already supports this setting; only the field was missing from the settings app, so until now it had to be added by hand to the profile file in `/home/defaultuser/.local/share/system/privileged/connman-vpn/`.

Tested only on the **Jolla Phone (2026)** with **Sailfish OS 5.2.0.22**. It applies unchanged to **5.2.0.23**, which my phone runs now.

Discussion: https://forum.sailfishos.org/t/37705/2

![User group field in the OpenConnect advanced settings (French UI)](screenshots/user-group-field.png)

## Where

Settings → VPN → long press on an OpenConnect profile → Edit → Advanced settings → **Remote server** section, under "Server after authentication". The label and help text are in English, or in French when the phone is in French.

## How it works

The patch touches one QML file, `/usr/share/sailfish-vpn/openconnect/advanced.qml`: one text field, read with `getProperty('OpenConnect.Usergroup')` and saved with `updateProvider()`, like the other fields of the page. An empty field removes the setting.

## Install

1. Install [Patchmanager](https://openrepos.net/content/patchmanager/patchmanager) 3.x.
2. As root, copy the `patch` folder to `/usr/share/patchmanager/patches/bigbob.fun-vpn-openconnect-usergroup/` (it must contain `patch.json` and `unified_diff.patch`).

   In a terminal on the phone, open a root shell with `devel-su`, then:

   ```
   mkdir -p /usr/share/patchmanager/patches/bigbob.fun-vpn-openconnect-usergroup && cd /usr/share/patchmanager/patches/bigbob.fun-vpn-openconnect-usergroup
   curl -fLO https://raw.githubusercontent.com/bigbob-fun/sailfishos-patch-vpn-openconnect-usergroup/HEAD/patch/patch.json
   curl -fLO https://raw.githubusercontent.com/bigbob-fun/sailfishos-patch-vpn-openconnect-usergroup/HEAD/patch/unified_diff.patch
   ```
3. In Settings → Patchmanager, apply **OpenConnect VPN: User group field (bigbob.fun)**.
4. Close and reopen the Settings app.

To remove it, unapply the patch in Patchmanager. A value already saved stays in the profile.

## Limits

- Only tested on the Jolla Phone (2026), Sailfish OS 5.2.0.22; applies unchanged to 5.2.0.23. The patch declares only these versions as compatible.
- Tested with a GlobalProtect profile (`gateway`); not tested against an AnyConnect headend.

## Licence

My changes are released under the BSD 3-Clause licence. The context lines inside `unified_diff.patch` come from Jolla's file and remain under its original licence (jolla-settings-networking-plugin-vpn-openconnect: proprietary, © Jolla Ltd.).

---

(Written with help from Claude Code; tested and checked by me.)
