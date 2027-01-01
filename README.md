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

You can also use **Settings → Updates** inside the desktop app when a new version is available.

## License

Purchase a plan (trial, monthly, or yearly) on [products.asiandevs.com/myna-pos/#plans](https://products.asiandevs.com/myna-pos/#plans). Activate with the **license key** from your purchase email.

## Support

Myna POS is developed by **[Asiandevs Pvt.Ltd](https://asiandevs.com/)**

Questions about the product: [support@asiandevs.com](mailto:support@asiandevs.com)

**What changed in each version?** Open [Releases](https://github.com/nekores/myna-pos-download/releases) and read the notes on the version you install.

This repository is for downloads only. Source code is not published here.
