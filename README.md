# AZ Bill — Azure & Microsoft 365 billing for Windows

**Freeware.** Free to download and use, no account, no subscription, no telemetry.

AZ Bill gives a 360° view of your Microsoft cloud spend in one Windows app:

- **Invoices** — MCA (Azure) and MOSA (Microsoft 365) invoices with net, tax, paid and balance
- **Payments** — record bank payments and reconcile them against invoices
- **Azure usage** — daily cost by service and resource group (Cost Management)
- **AI & other costs** — track Copilot, ChatGPT and other subscriptions alongside Microsoft bills
- **Licenses** — seats bought vs used, who has which licence, Active/Disabled state, over-assigned SKUs
- **Forecast** — next month's bill from your billing history
- **Overview** — monthly bill, 12-month trend and a "Needs attention" list

Everything runs on your PC: the billing engine is built in and your data is stored locally
(`%APPDATA%\AZ Bill`). AZ Bill talks only to Microsoft Azure / Microsoft Graph APIs, using your own
app registration. Not sure yet? Click **Load sample data** on first start to explore with a fictional company.

![Overview](screenshots/overview.png)

## Download

Get the latest version from **[Releases](https://github.com/Amit1379/AZBill-releases/releases/latest)**:

| File | Use |
|------|-----|
| `AZ-Bill-Setup-1.0.1.exe` | Windows 10/11 (64-bit) installer — installs for the current user, no admin rights |
| `AZ-Bill-1.0.1.msix` | Microsoft Store package (signed by the Store on release; not installable directly) |

The installer is not code-signed yet, so Windows SmartScreen may show "Windows protected your PC".
Click **More info → Run anyway**.

## Setup

1. Install and open AZ Bill.
2. **Settings** → enter your Azure app registration (tenant ID, client ID, client secret).
   It needs billing account reader on your billing account(s), Cost Management Reader on your
   subscription(s), and Microsoft Graph read access to organization and licence assignments.
3. Click **Sync**.

## Screenshots

| Invoices | Licenses |
|---|---|
| ![Invoices](screenshots/invoices.png) | ![Licenses](screenshots/licenses.png) |

## Licence

AZ Bill is freeware: free for personal and commercial use. It is provided "as is", without warranty
of any kind. Redistribution of the installer is allowed unmodified. Microsoft, Azure and Microsoft 365
are trademarks of Microsoft Corporation; AZ Bill is not affiliated with Microsoft.
