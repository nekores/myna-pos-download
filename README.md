# Myna POS

Point of Sale for the counter: sales, inventory, purchases, customers, and finance. This repository holds the installers. Download the latest release, install it, and open **Myna POS**.

**[Download the latest release](https://github.com/nekores/myna-pos-download/releases/latest)**

Website: [products.asiandevs.com/myna-pos](https://products.asiandevs.com/myna-pos/)  
Guide: [products.asiandevs.com/documentation/docs](https://products.asiandevs.com/documentation/docs/)

## Which file to download

Open the latest release and pick the file for your computer.

| Computer | File | What to do |
| --- | --- | --- |
| Mac with Apple silicon (M1, M2, M3, M4) | `Myna POS-1.0.0-arm64.dmg` | Open the disk image and drag **Myna POS** into Applications |
| Mac with Intel | `Myna POS-1.0.0-x64.dmg` | Open the disk image and drag **Myna POS** into Applications |
| Windows | `Myna POS-Setup-1.0.0.exe` | Run the installer |
| Windows, no install | `Myna POS-1.0.0-portable.exe` | Run the file. It does not add Start menu shortcuts |
| Linux | `Myna POS-1.0.0AppImage` or the `.deb` package | Run the AppImage, or install the `.deb` |

On a Mac, choose **About This Mac** and look at **Chip**. Apple silicon needs the `arm64` file. Intel needs the `x64` file.

The `.zip` files next to the Mac installers are for in-app updates. Install from the `.dmg`.

## Install

**Mac**

1. Download the `.dmg` for your chip.
2. Open it and drag **Myna POS** into **Applications**.
3. Open **Myna POS** from Applications.
4. If macOS says the app cannot be opened, right-click the app in Applications, choose **Open**, then **Open** again.

Keep the app in Applications. Updates install into that copy.

**Windows**

1. Download `Myna POS-Setup-1.0.0.exe`.
2. Run it and follow the installer.
3. Open **Myna POS** from the Start menu or desktop shortcut.

If Windows SmartScreen appears, choose **More info**, then **Run anyway**.

## First launch

Myna POS stores its data in PostgreSQL. On first launch, the app asks for the database connection. It creates the tables it needs.

## Updates

The installed app checks this repository for a newer release and can download it. If macOS will not apply an update automatically, quit Myna POS completely, download the latest `.dmg` from [Releases](https://github.com/nekores/myna-pos-download/releases/latest), and install it over the copy in Applications. Then open the app from Applications.

## License

Purchase a plan (trial, monthly, or yearly) on [products.asiandevs.com/myna-pos/#plans](https://products.asiandevs.com/myna-pos/#plans). Activate with the **license key** from your purchase email.

## Support

Myna POS is developed by **[Asiandevs Pvt.Ltd](https://asiandevs.com/)**

Questions about the product: [support@asiandevs.com](mailto:support@asiandevs.com)

This repository is for downloads only. Source code is not published here.

## Release notes (v1.0.0)

First public release of **Myna POS** — point of sale and shop management for Windows and Mac.

## New

- **Windows and Mac installers.** Desktop app for Windows 10/11 and Mac (Apple silicon and Intel). In-app updates when installed correctly (Mac: keep the app in **Applications**).
- **Counter POS.** Barcode scanning, held carts, walk-in and registered customers, bank settlements, credit sales, store credit, returns and exchanges.
- **Inventory and purchasing.** Products, import, stock adjustments, vendor bills, returns, and supplier payments.
- **Customers and membership.** Credit limits, ledger, collections, membership plans, member pricing, and promotions.
- **Finance and payroll.** Double-entry GL, expenses, banks, counter collection, loans, payroll, settlements, and reports (PDF/CSV/Excel).
- **Attendance roster and JSS.** Shifts, leave, shop holidays, and monthly staff score when the module is enabled.
- **Customer communications.** SMTP email alerts, Email Engine campaigns, branded templates, and optional SMS when configured.
- **Licensing.** Paddle plans (trial, monthly, yearly) via the merchant license server; activate with your `AL-…` key from the purchase email.
- **Documentation.** User guide at [products.asiandevs.com/documentation](https://products.asiandevs.com/documentation/).

## Good to know

- **License required.** Myna POS is paid software: subscribe on the [plan page](https://products.asiandevs.com/myna-pos/#plans), then activate with the key from your email.
- **Data stays in your shop.** Sales and inventory live in PostgreSQL on your network; routine checkout works offline once the database is set up.

## Update

Quit **Myna POS** completely before installing over an older copy (Mac: **Myna POS → Quit** or **⌘Q**; Windows: exit from the tray menu).

- **Mac:** Download the `.dmg` for your chip (**arm64** for Apple silicon, **x64** for Intel), open it, drag **Myna POS** into **Applications**, then open the app from **Applications** only—not from the DMG or Downloads.
- **Windows:** Run `Myna POS-Setup-1.0.0.exe` from the assets below and follow the installer.

The desktop app can also download updates from **Settings → Updates** when a new release is available. On Mac, automatic updates require **Myna POS** to live in **Applications**.

## New to Myna POS?

1. Pick the installer for your computer in **Assets** below (see the [download README](https://github.com/nekores/myna-pos-download#which-file-to-download)).
2. Install and open **Myna POS**. On first launch, complete **database setup** (PostgreSQL on your main shop PC or this computer).
3. Sign in as **Administrator** or **Manager**, then **activate your license** with the key from your [plan purchase](https://products.asiandevs.com/myna-pos/#plans).

**User guide:** [products.asiandevs.com/documentation/docs](https://products.asiandevs.com/documentation/docs/) · **Support:** [support@asiandevs.com](mailto:support@asiandevs.com)

Tested on **Windows 10/11** and **macOS 13+**. Installers in this release: Mac `.dmg` + update `.zip`, Windows `Myna POS-Setup-1.0.0.exe` + portable if published.

