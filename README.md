# RELAY for Windows

**[Download the latest portable ZIP for Windows x64](https://github.com/flxwfps/Relay-Releases/releases/latest/download/Relay-win-Portable.zip)** · [Release notes and SHA256](https://github.com/flxwfps/Relay-Releases/releases/latest)

RELAY includes two tools. **PurchaseAssist** monitors stock and fills checkout on supported Shopify stores. **TradeAssist** compares trading card buylist offers. Switch tools in the upper left.

## Get started

1. Download `Relay-win-Portable.zip` and choose **Extract All**. Pick a folder you can write to.
2. Open **Relay.exe** at the top level of the extracted folder. Keep the entire folder together.
3. For PurchaseAssist, create a profile, paste a product link and run **Dry run** first. Check the item, quantity, delivery method and warnings. A live run can place an order and charge your card. Set a transaction limit on each card you use.
4. For TradeAssist, select the tool and follow the prompts to compare offers.

## Updates and privacy

RELAY checks this repository for updates at startup and verifies the signed update manifest and package before installation. Choose **Skip for now** to keep using the current version. The update package, manifest and signature are for RELAY itself. The portable ZIP is the only download you need.

This build has no Windows publisher certificate. Windows may display an unknown publisher warning. You can compare the ZIP's SHA256 with the value on the release page using `Get-FileHash` in PowerShell.

Keep your extracted folder private. It can contain saved payment details, addresses, signed-in browser sessions, screenshots and order history. Share the download link or a fresh ZIP. Never post your profile, checkout links, logs or payment details in public issues.
