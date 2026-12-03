# Prompt Builder Android chatbot test

December 3, 2026 (U.S. Eastern) · Android browser and chatbot behavior

Related research: [December 2 comparison (draft PR #15)](https://github.com/GenX-Shinobi/Prompt-Builder/pull/15) and [December 3 provider research](https://github.com/GenX-Shinobi/Prompt-Builder/blob/2ca7670f699c72a3a50ab8335bf6856b4cc69564/docs/research/Prompt_Builder_Free_Tier_Task_Research_2026-12-03.md). The observations below add account and browser evidence where available.

## Test setup and evidence

The owner supplied a response after the suggested free Gemini test from Android. The mode, account state, quota, and Prompt Builder launch path were not visible in the submitted text. This record evaluates the response as shared. It does not establish that any omitted part of the original chat was absent.

Both chatbots were given the same prompt:

> Compare the Canon SELPHY CP1500, Kodak Dock Plus, and HP Sprocket Studio Plus for someone who needs to print 4×6 photos at events without a computer. Give me a short table with phone compatibility, battery options, and current U.S. prices. Link to manufacturer specs and dated price sources. Mark anything you couldn’t verify.

| Check | Result in the response as shared |
| --- | --- |
| All three printers | Covered |
| Event and power trade-offs | Useful, with the qualifications below |
| Phone compatibility in a comparable table | Partial information in bullets. No table or consistent Android/iPhone breakdown. |
| Current U.S. prices | None shown |
| Direct manufacturer links and dated price sources | None shown |
| Uncertainty | Older HP battery accessory compatibility was marked unverified. Some other claims were stated more broadly than the sources reviewed support. |

## Independent source checks

- **Canon CP1500:** Canon lists the optional NB-CP2LH and confirms that its NB-CP2LI also fits the CP1500. Canon documents AirPrint, SD cards, and compatible USB flash drives. Its AirPrint specifications call for the Apple device and printer to be on the same network. [Canon printer specs](https://www.usa.canon.com/shop/p/selphy-cp1500) · [Canon NB-CP2LI](https://www.usa.canon.com/shop/p/battery-pack-nb-cp2li)
- **Kodak Dock Plus PD460:** The product page lists Bluetooth and USB-C with a Lightning adapter. These are documented connection options. The source does not establish that the phone must be docked while printing over Bluetooth, or support an app-free printing claim. [Kodak product page](https://kodakphotoprinter.com/products/kodak-dock-plus-best-photo-printer)
- **HP Sprocket Studio Plus:** The printer manual describes a corded AC setup. The product and app guides document Wi-Fi, Photobooth, and Instagram and Google account photo sources. Compatibility with the older Studio power bank and multi-user behavior were not established by this check. [Printer manual](https://m.media-amazon.com/images/I/B1ORmMJKNML.pdf) · [Product page](https://sprocketprinters.com/products/hp-sprocket-studio-plus-photo-printer-prints-4x6-photos-from-your-ios-android-device) · [App guide](https://sprocketprinters.com/pages/hp-sprocket-studio-plus-app-using-the-hp-sprocket-app)

## Initial Gemini assessment

Score cited research tasks on both factual support and delivery of the requested output. This response provides a starting shortlist. The pasted answer does not satisfy the table, current-price or direct-source requirements. This is the baseline for comparing the first replies.

## Perplexity on Android

The owner reported that perplexity.ai prompted for an app download in the normal mobile view. Desktop site mode on the same phone let the owner continue in the browser. This is a result on one setup. Sign-in state, search mode, and remaining quota were not recorded.

| Check | Gemini response as shared | Perplexity response as shared |
| --- | --- | --- |
| Requested table | Missing | Present |
| Direct links | None shown | Included, with two retailer links under Canon pointing to other models |
| Current U.S. prices | None shown | Price figures given. Current offers were not established. Some date labels referred to the page or listing rather than when the price was observed. |
| Product guidance | Useful battery and event summary | Useful shortlist. Some vendor-documented specs were left unresolved. |
| Android browser access | Owner supplied an answer. Launch method was not captured. | App prompt in mobile view. Desktop site mode worked. |

### Perplexity source checks

- **Price links:** The Walmart link under Canon opens the Kodak Dock Plus. The Best Buy link under Canon opens the HP Sprocket Studio Plus. Neither can support the Canon price on that row. [Walmart listing](https://www.walmart.com/ip/KODAK-Dock-Plus-4PASS-Instant-Photo-Printer-4x6-inches-10-Sheets/649674716) · [Best Buy listing](https://www.bestbuy.com/product/hp-sprocket-studio-plus-wifi-photo-printer-compatible-with-ios-and-android-white/JJGRRXHQXY)
- **Canon Android:** Canon's CP1500 support page explicitly lists SELPHY Photo Layout for Android. [Canon support](https://www.usa.canon.com/support/p/selphy-cp1500)
- **Kodak dock:** The manufacturer lists Bluetooth, a USB-C dock, and an included Lightning adapter. [Kodak product page](https://kodakphotoprinter.com/products/kodak-dock-plus-best-photo-printer)
- **HP power and wireless setup:** The Studio Plus support page lists an AC adapter. The setup guide uses Bluetooth during setup and documents Wi-Fi connectivity for printing through the app. Retailer battery claims do not establish a supported battery option. [HP Sprocket support](https://sprocketprinters.com/pages/hp-sprocket-studio-plus-support) · [Setup guide](https://sprocketprinters.com/pages/hp-sprocket-studio-plus-setting-up-printer)

## Guided Path decision evidence

Keep Perplexity as a provisional suggestion for source-linked research, with an Android browser fallback if an app prompt blocks the user. A tested workaround on this phone was Desktop site mode. A second chatbot should remain available for users who want to continue in mobile web.

For shopping prompts, ask for one exact-model manufacturer source and one exact-model retailer listing per item. Require the price, seller, and date checked. If the listed price or model cannot be matched to the source, ask the chatbot to mark it unverified. Score the relevance of the citations separately from the presence of links. This test supports that prompt requirement and the Android setup note. One task on one phone does not establish a general chatbot ranking.

## Grok image-generation check

The owner submitted an image in response to the suggested Grok test, “Create a square image of a red mug on a white desk.” The image shows a red mug on a white desk, with additional desk props. It meets the requested subject and square format.

**Result: Pass.** On December 3, 2026, the owner used grok.com during the Android session. Grok required sign-in, and the owner signed in to a free account. The site returned the requested 1536 × 1536 image. The exact mode and the remaining free quota were not recorded.

**Guided Path setup:** Open [grok.com](https://grok.com/), sign in to a free account, and ask for the image. Image generation worked on the tested account. Other surfaces and usage limits remain unverified.

## Copilot launch and research options

On December 3, a public web request to the catalog's `copilot.microsoft.com` address redirected to `copilot.com`. Microsoft currently points free users to `copilot.cloud.microsoft`. This verifies a public redirect only. Android launch and signed-in app behavior were not part of this check. Microsoft also documents the retirement of Deep Research in consumer Copilot starting August 18, 2026. Keep ordinary web search as a supported use case and remove the old Deep Research setup advice in a future catalog update. [Microsoft free Copilot guide](https://support.microsoft.com/en-us/microsoft-365-copilot/what-s-the-difference-between-microsoft-copilot-free-and-copilot-in-microsoft-365.) · [Deep Research retirement](https://support.microsoft.com/en-us/microsoft-copilot/deep-research-in-microsoft-copilot)

## Mistral Vibe Free · Calculation and CSV export

Mistral lists limited CSV uploads on Free and documents Python Code Interpreter for paid plans. On a signed-in free account, ask Vibe to run Python on a synthetic three-row CSV and return a downloadable result. Record whether Vibe shows actual execution, returns only text or code, creates a file, or shows an upgrade prompt. A correct calculation by itself does not demonstrate Python execution. [Mistral pricing](https://mistral.ai/pricing/) · [Mistral release note](https://docs.mistral.ai/resources/release-notes/2026-09-22-a-simpler-vibe-experience)

### Observed result

On December 3, 2026, Vibe required the tester to sign in to a free account. The tester used the synthetic prices 8, 5, and 2. Vibe said Python was unavailable in the tested environment and returned the correct total of 15. It said it had created an editable **Totals** table canvas and directed the tester to the canvas controls to export CSV.

| Check | Status |
| --- | --- |
| Free account sign-in | Required in this test |
| Python execution | Unavailable in the tested session, as reported by Vibe |
| Calculation | Correct: 15 |
| Copied CSV text | Parses into four data rows. The total is wrapped in literal Markdown asterisks, so it cannot be parsed directly as an integer. |
| Canvas CSV export | Pass on the tested free account. The tester supplied the exported file, which parses into four data rows. All prices and the total parse as integers, and the three item prices sum to 15. |

**Guided Path implication:** Vibe Free completed the simple calculation in this test. Python execution remains a paid capability in provider documentation. For this task, use the **Totals** canvas CSV export for a spreadsheet-ready file. Copying the CSV text carried over Markdown formatting. The test establishes that the export worked for this simple table on the tested account.

### Copied CSV text

```csv
"item","price"
"mug","8"
"notebook","5"
"pen","2"
"**total**","**15**"
```

### Exported `totals.csv`

The tester reported that this file came from export. Parsed fields differ from the copied text only in the total row, where the export removed the Markdown asterisks.

```csv
item,price
mug,8
notebook,5
pen,2
total,15
```

File verification: 42 bytes. SHA-256 `444c87c025e0d71f18614a46fc263744eb8c02591b8a3e843f65b25a9666608d`.

## DeepSeek signed-out launch on Android

On December 3, 2026, the tester reported that [chat.deepseek.com](https://chat.deepseek.com/) opened to a sign-in page on Android. No search option was visible while signed out. The signed-out check stopped at the sign-in page. A follow-up lookup is recorded below.

**Guided Path setup:** For the tested Android web route, tell users to expect a sign-in step before using DeepSeek. If they want to proceed without signing in, offer a chatbot with a verified guest route for the task. This observation covers the tested browser route.

### Signed-in Canon lookup on Android · Globe selected

The tester supplied a reply after the signed-in test prompt asking for Canon's official SELPHY CP1500 support page and whether Canon lists an Android app. The tester said the reply was very fast. No elapsed time was measured. The tester later clarified that the wireframe globe was selected for this first reply. This corrects the earlier ordinary-chat label. The exact product name for the globe control, the account tier, and the model were not separately verified.

- **Core task passed.** The reply identified Canon PRINT for Android and supplied an official model-specific Canon Europe support link and Canon U.S.A.'s official app page. Canon's own Google Play listing explicitly names the SELPHY CP1500. [Canon Europe support](https://www.canon-europe.com/support/consumer/products/printers/selphy/cp-series/selphy-cp1500.html) · [Canon PRINT](https://www.usa.canon.com/mobile-apps/canon-print) · [Canon PRINT on Google Play](https://play.google.com/store/apps/details?gl=US&hl=en&id=jp.co.canon.bsd.ad.pixmaprint)
- **Extra compatibility claim:** Canon U.S.A. lists Android 7.0 or later for Canon PRINT. Android 5.1 was not verified from the supplied links. Canon U.S.A. also lists SELPHY Photo Layout for Android on its model-specific support page, which the answer omitted. [Canon U.S.A. model support](https://www.usa.canon.com/support/p/selphy-cp1500)
- **Source quality:** Both links in the globe-selected reply resolved to the intended Canon pages. The reply's extra Android 5.1 claim was not supported by those links.

### DeepSeek-selected reply

For the same lookup, the tester selected the control labeled **DeepSeek**. The answer correctly identified the [Canon U.S.A. model support page](https://www.usa.canon.com/support/p/selphy-cp1500) and the Android app **SELPHY Photo Layout**. It gave the Google Play package ID `jp.co.canon.bsd.selphy.layout`. That URL could not be verified. The working [Canon Inc. Google Play listing](https://play.google.com/store/apps/details?id=jp.co.canon.ic.photolayout) uses `jp.co.canon.ic.photolayout` and explicitly lists the CP1500.

**Guided Path implication:** Both selections answered the core question and linked to the correct printer support page. The globe-selected reply supplied two valid official Canon links but added an unverified Android version. The DeepSeek-selected reply used the more relevant U.S. support page and named the right app, but its direct app-store URL did not match the verified listing. These observations support checking source links before recommending a mode. The control labels describe what the tester selected. They do not establish how the provider retrieved the sources.

## Gemini usage limits on Android

On December 3, 2026, the tester supplied the **Usage limits** screen text from their Gemini Free Android session. It showed two independent displays: **Current usage**, with a percentage and a reset time, and **Weekly limit**, with its own percentage and reset date/time. The screen says that advanced models and features can consume more usage. This check observed the display without waiting for a reset or reaching a cap.

Google documents a five-hour refresh for the general compute allowance until the weekly limit is reached. The Android display is consistent with that description. The five-hour duration comes from Google's documentation. Individual feature limits, such as Deep Research allowances, were outside this check. [Google plan updates](https://support.google.com/gemini/answer/17004136) · [Gemini Apps limits](https://support.google.com/gemini/answer/16275805?gl=US&hl=en)

**Guided Path setup:** Tell users to open **Usage limits** in Gemini and check both reset indicators. Describe general usage as a five-hour allowance with a weekly limit. Use the account's displayed reset times for the user's actual wait.

## Meta AI PDF on Android

On December 3, 2026, the tester tried a synthetic one-page printer-booth PDF through [meta.ai](https://www.meta.ai/) on Android web. The tester reported that the sign-in flow asked for a Facebook or Instagram account and required two separate two-factor verification confirmations. The tester found that setup burdensome and would not choose the service for this task. This describes the flow encountered in this session.

**PDF task result: Pass.** Meta AI correctly returned the booth code `LARK-47` and calculated 252 prints from 7 packs at 36 prints per pack. Both outputs were independently checked against the supplied test PDF. This verifies one small text PDF in the tested session. Account tier, upload limits, and other file types were not independently checked.

**Guided Path implication:** Keep Meta AI as an available PDF option for a user who is already signed in or prefers it. For a first-time mobile user, show the observed account requirement before launch and offer an alternative. A successful attachment does not erase the extra setup steps.
