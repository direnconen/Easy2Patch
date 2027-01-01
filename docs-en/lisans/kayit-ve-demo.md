# Registration, e-mail verification and demo

[Türkçe](../../docs/lisans/kayit-ve-demo.md)

If you have no Easy2Patch license account, you can register from the **License** page, verify your e-mail address and request a demo license for this server. The registration details are sent to the license service.

The flow has four steps: **1)** registration, **2)** e-mail verification code, **3)** demo request, **4)** license key. The license key is not generated at registration; it is sent by e-mail after your demo request is approved and the license is assigned by the administrator. When the key arrives, you enter it in step 4.

## 1. Creating a license account

The **No account yet? Register now** link opens the **Create a license account (Step 1 of 4)** window:

| Field | Description |
|---|---|
| **E-mail** | E-mail address of the license account; the verification code and license key are sent to this address. |
| **Full name / Organization** | Person or organization the license is issued to. |
| **Password (8+ characters)** / **Password (repeat)** | Password of the license account; you sign in with it when activating the license. |
| **I am already registered** | Tick it if you registered with this e-mail address before. |
| **Customer type** | **Company** or **Person**. |
| **Client count** | Number of managed devices (clients) to license. Usage is calculated from the distinct managed devices in the inventory. |
| **Phone** | For contact (optional). |
| **Notes** | A note you want to give the license team (optional). |

Click **Submit registration**. If registration succeeds, the message "The verification code was sent to …. The license key is sent by e-mail after your demo request is approved." appears and the code window opens.

If registration fails, the code window does not open; the registration window stays open and states the reason (for example "The license server cannot be reached"). Check the details or the connection and try again. If the e-mail address is already registered, no new registration is made; an information message appears. Sign in with your license account in the field above, or, if you have not entered the verification code yet, continue from the **E-mail verification** step.

## 2. E-mail verification

The **E-mail verification (Step 2 of 4)** window shows the address the verification code was sent to. Enter the **Verification code** and click **Verify**. If the code is invalid, it reads "The verification code is invalid"; check the code in the e-mail again.

If you closed the window, the **E-mail verification** button is shown on the **License** page as long as the registration is unfinished.

## 3. Demo request

After you verify your e-mail, the **Request demo** button appears on the **License** page. The **Demo request (Step 3 of 4)** window shows your e-mail address and the machine ID. Click **Request demo**.

The message "Demo request received. The license key arrives by e-mail after approval; enter it here when it does." appears.

| Message | Meaning |
|---|---|
| A demo request was already submitted for this machine | A demo was requested for the same machine before. |
| A demo license is already active on this machine | The demo right has been used on this machine. |

## 4. License key confirmation

After your demo request is approved and the license is assigned by the administrator, the key arrives in your e-mail. To confirm the key, use the **License key confirmation** button on the **License** page (the window title reads Step 4 of 4). Enter the key in the form `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` in the **License key** field and click **Confirm**. If it succeeds, it reads "License key confirmed; license details refreshed."

| Message | Meaning |
|---|---|
| Invalid license key format | Enter the key completely, in the form in the e-mail. |
| A license key has already been created from this machine | A key was already generated for this machine; contact the support team. |

After the key is confirmed, the license type and expiry date appear on the **License information** card; the screens are arranged according to the license and the catalog is re-synced.
