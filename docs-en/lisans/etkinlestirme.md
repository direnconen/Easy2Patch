# Activating the license

[Türkçe](../../docs/lisans/etkinlestirme.md)

## License information

The **License information** card on the left side of the page summarizes the active license:

![License page](../../docs/.gitbook/assets/lisans.png)

| Field | Meaning |
|---|---|
| License type | The license type in large letters (**Free**, **Standard**, **Advanced**, **Enterprise**, **Demo** or **Unlicensed**) and its state: **Enabled** or **Expired**. Demo licenses also carry the **Demo** tag. |
| **Customer e-mail** | E-mail address of the Easy2Patch account the license is bound to. |
| **License type** | The license type determines the available features ([Features shown by license](lisansa-gore-ozellikler.md)). |
| **Expiry date** | Expiry date of the license and the days left; **Perpetual** for perpetual licenses. Renew before it expires. |
| **Client count** | Licensed client count and the devices in use ("… in use"). |
| **Machine ID** | ID of this Easy2Patch server; the license is bound to this machine. You can copy it to the clipboard with **Copy** and share it with the support team. |

If a licensed client count is defined, the **License usage** bar ("N / M devices") is shown below it: in normal color below 90%, yellow at 90% and above, red with the warning "The licensed client count is exceeded" if the licensed count is exceeded. The used number is the number of **distinct managed devices** in the inventory.

If the license is **Free** or undefined, the warning "Unlicensed: view only" appears at the top of the card.

## Online activation

1. In the **Online license** section on the right side of the page, type the e-mail address of your Easy2Patch license account into the **Username (e-mail)** field and your account password into the **Password** field.
2. Click **Activate license**.
3. If it succeeds, the message "License activated: <type>" appears and the card is updated. The license is bound to this machine.

When the license type changes, the menus and screens are rearranged according to the new license and the **catalog is re-synced** ("When the license type changes the catalog is re-synced.").

If you have no account, use the **No account yet? Register now** link ([Registration, e-mail verification and demo](kayit-ve-demo.md)).

## Re-checking online

The **Re-check online** button at the top right of the card gets the license details from the license service again ("License details refreshed"). Use it when you renew your license, increase your client count or change the type.

## Error messages

| Message | Cause and solution |
|---|---|
| Wrong username or password, or the license is invalid | Check the account details; make sure your license is valid. |
| The license server cannot be reached | The server has no internet access or the proxy setting is missing ([Proxy](../ayarlar/genel-ayarlar/proxy.md)). |
| You are not allowed to perform this action | The Administrator or Root role is required for license operations. |

> [!WARNING]
> If the license expires, Easy2Patch runs no channel; only License, About and the general settings needed to renew the license stay open. Enable the "License expiring soon" alert rule to be informed in advance ([Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)).
