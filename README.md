# buy safepal s1: Price, Security, Setup and Whether This Air-Gapped Wallet Is Right for You

If you want a low-cost hardware wallet that keeps private keys offline and signs transactions with QR codes rather than Bluetooth or a USB data connection, the SafePal S1 deserves a place on your shortlist. Its official price is **$49.99 before VAT, import duties and shipping**, and it works with the SafePal mobile app and browser extension.

The short version: buy the S1 if you want affordable QR-based signing for a broad range of coins and are comfortable managing crypto through SafePal’s app. Look at a different device if you need Bluetooth convenience, a Bitcoin-only wallet, or the deepest possible independent auditability.

[👉 Buy the SafePal S1 from the official SafePal store](https://www.safepal.com/store/s1?ref=mjg0mjj)

*Disclosure: if you order through a link in this article, I may receive a commission from SafePal. It does not increase your price. I recommend buying from SafePal directly rather than from an unfamiliar marketplace seller, especially for a security device.*

## SafePal models and prices at a glance

These are one-time hardware purchases, not subscriptions. SafePal’s app is free; taxes, shipping and third-party service fees can still apply.

| Model | Official price | Connection and signing | Main difference | Purchase |
| --- | ---: | --- | --- | --- |
| **SafePal S1** | **$49.99** | QR codes; no Bluetooth, Wi-Fi, NFC or USB data | Cheapest SafePal model and fully air-gapped | [ Buy SafePal S1](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| SafePal X1 | $69.99 | Bluetooth | More convenient wireless workflow, but not air-gapped | [ Check SafePal X1 on the official store](https://www.safepal.com/en/store/x1?ref=mjg0mjj) |
| SafePal S1 Pro | $89.99 | QR codes; air-gapped | Same general approach as S1, with a more premium aluminum-alloy body and upgraded physical design | [ Check SafePal S1 Pro on the official store](https://www.safepal.com/en/store/s1pro?ref=mjg0mjj) |

For most budget-focused buyers, the S1 is the value choice. Paying $40 more for the S1 Pro does not change the basic security workflow: both devices keep keys offline and sign by scanning QR codes. The X1 costs less than the S1 Pro but uses Bluetooth, which is a different security trade-off rather than simply an upgrade.

## What you get for $49.99

The S1 is about the size of a credit card and has a **1.3-inch IPS color screen**, a physical directional controller and a built-in camera for reading QR codes. Its battery is **400 mAh**; SafePal estimates up to 20 days of use when it is used for about 10 minutes per day. In normal cold-storage use, you will not need to charge it often.

The USB connection is for charging and supported device maintenance, not for signing transactions. SafePal explicitly lists no Bluetooth, Wi-Fi or NFC.

Inside the retail box, you should find:

- One SafePal S1 hardware wallet
- One USB charging cable
- Three mnemonic or recovery-phrase cards
- One cleaning cloth
- Two sticker sheets
- A user manual and an app-download card

SafePal provides a **one-year warranty** for hardware wallet products, starting from the activation date. Keep your order details and check the activation process when the device arrives.

The device supports firmware upgrades. Asset support is not limited to a small number of preinstalled coin apps: the SafePal app is described as managing **10,000+ cryptocurrencies across more than 200 blockchains**, including Bitcoin, Ethereum, BNB, Solana and tokens on supported networks. You manage the portfolio in the app, while the S1 authorizes transactions.

## How air-gapped signing actually works

“Air-gapped” means there is no direct wired or wireless data connection carrying transactions between your phone and the hardware wallet. The communication happens through QR codes displayed on screens and read by cameras.

A typical outgoing payment looks like this:

1. You enter the recipient and amount in the SafePal app.
2. The app displays a transaction QR code.
3. You scan that code with the S1’s camera.
4. You check the recipient address, amount and network fee on the S1’s own screen.
5. You approve the transaction on the S1.
6. The S1 displays a signed QR code, which your phone scans.
7. The SafePal app broadcasts the signed transaction to the blockchain.

Your private keys stay on the S1. The phone prepares and broadcasts transactions but does not need to receive the private keys to complete that process.

That last check on the S1 screen matters. Do not approve solely because you expected to make a payment. Confirm that the address and amount shown on the hardware wallet match what you intended. If your phone or computer were compromised, this device-screen verification is one of the main protections you are paying for.

The S1 also works with SafePal’s browser extension for supported browser-based activity. Transactions still require hardware authorization on the S1 rather than turning the wallet into an ordinary hot wallet.

## Is the SafePal S1 safe? The strengths and the caveats

The S1 combines several useful security features with a low price, but it is not accurate to describe any wallet as risk-free.

### What it does well

**Private keys are generated and kept offline.** SafePal lists a true random number generator for key generation, multiple security sensors, PIN protection and an anti-tampering mechanism designed to protect stored data if physical tampering is detected. Reseller specifications also describe a **CC EAL6+ secure element**.

**Physical tampering is part of the design threat model.** The self-destruct or key-erasure protection is intended to make a stolen device less useful. It does not protect you if you give away your recovery phrase or approve a malicious transaction yourself.

**Some critical code is open to inspection.** SafePal says essential code for private-key generation and other important functions is open source so independent parties can audit it. That is better than having nothing available for review, but it should not be confused with the entire firmware and every signing component being open source.

**Firmware is still maintained.** SafePal has continued shipping S1 updates, including version V1.0.79 on April 22, 2026 and later releases listed for October 2026. Because firmware can change after any review is published, check SafePal’s official S1 firmware page for the newest release rather than relying on a version number in an article. Only download firmware through SafePal’s official upgrade page.

### What you should know before trusting it with a large portfolio

In 2021, Kraken Security Labs reported a firmware-downgrade issue and weaknesses in tamper detection. The research required physical access to the device. SafePal disputed parts of the interpretation, said no user funds were stolen and released firmware **V1.0.24** to address the downgrade issue. This is historical and should not be treated as evidence that every current unit has the original flaw. It is also a reason not to buy a second-hand or tamper-evident device from an unknown seller.

Independent reviews also point out that SafePal does not publish every detail reviewers would want for deep third-party verification. In particular, reviewers have noted that it does not publicly name the chip model in all materials and does not release all key-management and signing code. Bitcoin.com’s November 2026 review also noted that no new independent device test had been published since 2021.

My practical conclusion is straightforward: the S1’s security architecture is sensible for a $49.99 device, and its QR workflow avoids Bluetooth and USB-data attack surfaces. It is a reasonable choice for small to medium portfolios. If you are securing a life-changing sum, consider diversifying storage, using a multisignature setup or choosing a device with a longer and deeper public-audit record. A single inexpensive device should not be the only layer in a very large security plan.

## The 2026 customer-data incident matters, but it was not a seed-phrase leak

On August 16, 2026, SafePal disclosed that an authorization flaw in an order-tracking plugin on its store allowed order information to be viewed by unauthorized parties.

The affected orders dated from **March 2, 2025 through April 11, 2026**. SafePal said approximately **39,798 customers** had names, email addresses, shipping addresses, phone numbers and purchase details exposed. It said recovery phrases, private keys, card numbers and payment data were not included.

That distinction is important, but the incident still creates real risk. Criminals can use accurate order details to make phishing messages look legitimate. SafePal later warned about phishing, including printed letters containing QR codes.

Buy from the official store, but do not assume that being an official customer makes every message mentioning SafePal genuine. SafePal will not ask for your recovery phrase. Treat unexpected emails, support messages, letters and QR codes with skepticism, and do not scan a code merely because it uses SafePal branding or your real shipping information.

## S1, S1 Pro or X1: which one should you buy?

Choose the **S1** if price and air-gapped signing come first. Its QR workflow is slightly less convenient than Bluetooth, but it is the core reason to buy this model rather than a more wireless device.

Choose the **S1 Pro** if you prefer its more premium physical construction and are willing to pay $40 extra for body and design improvements rather than a fundamentally different signing method. Its official launch material lists an aluminum-alloy body, a central camera position, a textured exterior and a 500 mAh battery. Battery-capacity figures have been reported inconsistently in comparison tables, so do not buy it primarily on the assumption of dramatically longer battery life.

Choose the **X1** if Bluetooth convenience matters more to you than keeping signing fully air-gapped. It is not the right substitute for an S1 buyer specifically seeking QR-only transactions.

Against hardware wallets from Ledger or Trezor, the S1’s strongest argument is price plus broad app-led functionality. Those competitors may suit you better if you prioritize a particular established software ecosystem, a Bitcoin-only configuration or a different model of public verification. The fairest comparison is not “which brand is best,” but which connection method, app ecosystem and audit approach you personally trust.

## Setup: do these steps in order

1. **Buy from an official channel.** Use SafePal’s official store or a reseller you can verify on SafePal’s own reseller directory. A suspiciously cheap listing on a marketplace is not a bargain if the device or packaging has been interfered with. Avoid second-hand units entirely.
2. **Inspect the package.** Confirm that the box is factory sealed and shows no sign of opening or resealing. If anything looks wrong, stop and contact the seller rather than initializing it.
3. **Install the app from an official store.** Use Apple’s App Store or Google Play and verify the publisher. Do not install an APK or app link sent through social media.
4. **Charge the S1 and initialize it on the device.** Create a new wallet unless you are deliberately restoring an existing wallet on a trusted device.
5. **Write down the recovery phrase offline.** Use the supplied cards or another secure offline method. Never photograph it, store it in cloud notes or type it into a website, email, form or support chat.
6. **Set a strong PIN and consider a passphrase.** Understand that a passphrase creates an additional recovery requirement. If you forget it, your written recovery phrase alone may not reproduce the same wallet.
7. **Verify your recovery backup before depositing a large amount.** Follow SafePal’s official backup-verification guidance. Keep the phrase in a location protected from fire, water, theft and casual discovery.
8. **Run a small test transaction.** Send a small amount first, confirm that you can receive and spend it, and only then transfer the rest.

If you lose or break the S1, your crypto is not stored inside the plastic body. It remains on its blockchain. You can regain access with another compatible wallet by securely entering your recovery phrase, which is also why that phrase must remain secret and backed up. Anyone who obtains it can take the assets without possessing your S1.

## The costs that are not on the $49.99 price tag

Before checking out, look at the final order total for shipping, VAT and import duty. A quoted device price is not necessarily your landed cost.

You also do not pay SafePal a monthly subscription to hold your own cryptocurrency. Network fees still apply when blockchains require them, and third-party services inside the app set their own charges.

Reviewers report a **0.2% SafePal fee on each swap and bridge order** in the app, in addition to network and provider fees. Buying and selling crypto through third-party providers can involve those providers’ rates and commissions. These fees are separate from the hardware purchase and are not necessary for simply receiving or holding crypto. Check the quote shown before confirming any swap, bridge, purchase or sale.

## A few final checks before you order

The S1 makes sense if you want offline key storage, QR signing and broad asset support without spending $100 or more. Its limitations are the app-centered workflow, the extra seconds required for QR scanning and the fact that its security record includes both a resolved 2021 research dispute and a 2026 customer-order-data leak.

For most people searching to buy one at $49.99, the price is compelling enough to justify choosing it—provided you buy factory sealed from an official channel, update firmware only from SafePal, and protect the recovery phrase better than the device itself.

[👉 Order the factory-sealed SafePal S1 from SafePal’s official store](https://www.safepal.com/store/s1?ref=mjg0mjj)
