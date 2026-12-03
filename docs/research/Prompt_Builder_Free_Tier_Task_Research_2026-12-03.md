# Prompt Builder free-tier task research

**Checked:** 2026-12-03 (U.S. Eastern), unless a row gives another date.
**Scope:** the free U.S. consumer tier of the nine chatbots in `catalog.json` (`rev 1`, `updated 2026-11-20`), in each provider's own web and mobile apps.
**Builds on:** `catalog.json` on `main` and the draft comparison in PR #15 (`docs/research/Prompt_Builder_Free_Chatbot_Capabilities_2026-12-02.md`). This file does not change either one.

## Evidence labels

| Label | Meaning |
| --- | --- |
| **Provider doc** | An official provider page: help center, pricing page, release note, or newsroom post. |
| **Third-party** | A press report, review, or guide. Used only to flag a conflict or a gap, never as the sole basis for a recommendation. |
| **Firsthand test** | Run by a person or agent on a real account. Each one records device, account tier, mode, and observed result. |
| **Untested** | No firsthand check was made. |

**Firsthand tests in this file: none.** Every capability below is **untested**. This session had no signed-in free account for any provider, and entering account credentials was outside its permissions. Tests still to run are listed in the [test plan](#firsthand-test-plan).

**Status flags:** ✅ documented by the provider · ⚠️ conflicting sources · ❓ uncertain or unpublished · 💲 paid only.

## Findings that would change a Guided Path recommendation

These are compared with the "How this can inform Prompt Builder" table in PR #15 and the `free` and `BOT_NOTES` text in `catalog.json`.

1. **Copilot should not be offered for research reports.** Microsoft retired Deep Research in the consumer Copilot app on August 18, 2026. Only Microsoft 365 Premium keeps a replacement (Researcher). `BOT_NOTES` still points to "a separate Deep Research option," and the catalog `free` text gives it a small allowance. [ms-deep] [ms-change]
2. **Copilot's launch address has changed.** Microsoft documents the free app at `copilot.cloud.microsoft`. The catalog launches `https://copilot.microsoft.com`. Microsoft says the old address will redirect, but a September report said the redirect had not happened yet. Whether it works today is **untested**. [ms-free] [ow-merge]
3. **Mistral's code interpreter is paid now.** Mistral's September 22, 2026 release note puts Code Interpreter on paid plans. Deep Research became a Skill, and a fast/think toggle replaced separate modes. `BOT_NOTES` presents the code interpreter as a free switch. Don't route data-analysis tasks to Mistral on Free. [mis-rn0922] [mis-vibe]
4. **Perplexity Research is too scarce to be a default.** The provider's plan table gives Free **1 Research query a month** and **3 Pro Searches a day**. Pro Search and file uploads need a signed-in account, while basic search works signed out. PR #15 suggests "Perplexity Research when quota remains." Use cited basic search as the default and Research only as an explicit opt-in. [ppx-plan] [ppx-acct]
5. **Grok image generation on Free is conflicting.** grok.com/pricing lists image generation as "Limited" on Free and video as paid. Several 2026 third-party guides say Imagine has been paid-only since early 2026. PR #15 lists Grok for image tasks. Hold it back until a free-account test settles this. [grok-pricing] [tp-grok]
6. **Gemini usage is now a 5-hour and weekly pool, not a daily cap.** Google's limits page describes compute-based limits that refresh every 5 hours up to a weekly limit. The Deep Research page still mentions a daily limit. Deep Research needs sign-in and age 18 or over. Recommendation text that says "daily caps" (catalog `free`, `brief`) is out of date or at least uncertain. [gem-limits] [gem-deep]
7. **Gemini's free context is 32K tokens.** Long pastes and files use it up quickly. A long-document task is a better fit for DeepSeek or Claude on Free. DeepSeek says 1M context is the default across its official services. Claude's free context is unpublished and varies with demand. [gem-limits] [ds-v4] [cla-ctx]
8. **Meta One is no longer "limited testing."** Meta announced on September 15, 2026 that Meta One plans are available globally. Availability and benefits still vary by region and account. The core Meta AI assistant stays free. The catalog `brief` and `BOT_NOTES` say "limited testing." This doesn't change routing, but the wording is stale. [meta-one]
9. **ChatGPT's free Deep Research count is unpublished.** The pricing page says only "limited." The figure of 5 a month comes from 2025 press coverage and isn't confirmed for 2026. Present it as a small allowance shown in the product, not a number. [oai-plans] [tp-oai-dr]

## Per-chatbot records

Each record lists the supported tasks, where to find the feature, requirements, and limits. In "Where to find it," an unmarked entry comes from the cited provider doc. An entry marked † comes from `catalog.json` `BOT_NOTES` or a third-party source and is unverified. "—" means no source gave a location. Labels can differ by platform and rollout.

### ChatGPT (OpenAI) · `https://chatgpt.com`

| Task | Feature or mode | Where to find it | Status |
| --- | --- | --- | --- |
| Drafting, summarizing, coding help | Text chat (GPT-5.6 Luna) | Default chat | ✅ Unlimited everyday text chat, subject to abuse safeguards [oai-free] |
| Step-by-step reasoning | Think | **+** menu on mobile. Rolling out on web | ✅ [oai-free] |
| Current facts | Web search | — | ✅ [oai-free] |
| Analyze a file, image, or data | Uploads and data analysis | — | ✅ Separate small limits [oai-free] [oai-plans] |
| Research report | Deep research | — | ✅ "Limited." ❓ Count unpublished [oai-plans] |
| Create an image | Image generation | — | ✅ Limited [oai-plans] |
| Voice | Voice chat | — | ✅ Limited. Voice with video is paid 💲 [oai-plans] |
| Coding agent | Codex | — | ✅ "Limited Codex access" [oai-plans] |
| Custom assistants | Use existing GPTs | — | ✅ Daily limit. Creating GPTs isn't available on personal accounts [oai-free] |

- **Sign-in and platforms:** The provider pages reviewed don't state whether signing in is required for each feature. Web, iOS, Android, and desktop. Free gets 512 MB of Library storage. Ads may appear in some countries. [oai-free]
- **Limits:** No published numbers. Instant context window on Free is 27K, about 12 pages of input. Scheduled tasks, interactive charts, and the Sol and Astra models are paid 💲. [oai-plans]
- **Catalog check:** Matches the catalog `free` text. "Voice and Codex have small quotas" is consistent with "Limited."

### Gemini (Google) · `https://gemini.google.com`

| Task | Feature or mode | Where to find it | Status |
| --- | --- | --- | --- |
| Drafting, coding help | Chat (Flash-Lite, Flash, Pro all listed for Free) | — | ✅ [gem-limits] |
| Research report | Deep Research (Thinking-model reports) | **Add Files** in text box → **Deep Research** | ✅ Sign-in and 18+ required. ⚠️ "daily limit" vs. 5-hour/weekly pool [gem-deep] [gem-limits] |
| Analyze a file | File upload | — | ✅ Sign-in required. Up to 10 files/prompt, 100 MB each (2 GB video), 5 min video, 10 min audio on Free [gem-files] |
| Edit writing or code with preview | Canvas | — | ✅ [gem-limits] |
| Slides, quizzes, audio overviews | Slide generation, Quizzes and flashcards, Audio overviews | — | ✅ [gem-limits] |
| Create an image | Nano Banana 2 | — | ✅. "Redo with Nano Banana Pro" is paid 💲 [gem-limits] |
| Music | Music generation | — | ✅ [gem-limits] |
| Video, scheduled actions, Daily brief | — | — | 💲 [gem-limits] |

- **Sign-in and platforms:** Signed-in Google account for uploads and Deep Research. Web, Android, iOS. [gem-files] [gem-deep]
- **Limits:** 32K-token context on Free (1M on AI Pro and Ultra). Compute-based limits that refresh every 5 hours until a weekly limit. No published prompt counts. Check current usage under **Settings → Usage Limits**. [gem-limits]
- **Catalog check:** ⚠️ "Daily caps" conflicts with the 5-hour and weekly model. ✅ "Video generation is paid" still holds.

### Claude (Anthropic) · `https://claude.ai`

| Task | Feature or mode | Where to find it | Status |
| --- | --- | --- | --- |
| Long-form writing, analysis, code help | Chat (Sonnet, Haiku) | — | ✅ [cla-plan] |
| Current facts | Web search | **+** menu † | ✅ [cla-plan] |
| Analyze a file | Uploads | — | ✅ Larger files use the limit faster [cla-plan] |
| Make files or previews | File creation with code execution, Artifacts, Docs, Slides | — | ✅ [cla-plan] |
| Connected apps, memory, projects | Connectors, memory, up to 5 projects | — | ✅ [cla-plan] |
| Design | Claude Design | — | ✅ Listed on Free [cla-plan] |
| Voice | Voice mode | — | ✅ [cla-plan] |
| Research report | Research | — | 💲 [cla-plan] |
| Coding agent | Claude Code | — | 💲 [cla-plan] |

- **Sign-in and platforms:** Free account required. Web, desktop, iOS, Android.
- **Limits:** The pricing page lists limits per 5 hours and per week. The free-usage help article mentions only the 5-hour session limit, says other limits may be added, and says limits vary with demand. ⚠️ Treat the weekly cap as current, per the pricing page. No published message counts. Opus is paid 💲. [cla-plan] [cla-free]
- **Catalog check:** ✅ Matches. Free models are Sonnet and Haiku.

### Perplexity · `https://www.perplexity.ai`

| Task | Feature or mode | Where to find it | Status |
| --- | --- | --- | --- |
| Current facts with citations | Basic search | Default search box † | ✅ "Practically unlimited." Works signed out [ppx-plan] [ppx-acct] |
| Deeper multi-step search | Pro Search | Search mode menu † | ✅ 3/day, sign-in required [ppx-plan] [ppx-acct] |
| Research report | Research | Search mode menu † | ✅ 1/month [ppx-plan] |
| Analyze a file | Basic file upload | — | ✅ Limited. The account page says up to 3 files a day after sign-in [ppx-plan] [ppx-acct] |
| Create an image, choose a model, Comet Assistant | — | — | 💲 Not on Free [ppx-plan] |

- **Sign-in and platforms:** Basic search works without an account. Pro Search, uploads, and saved sessions need sign-in. Web, iOS, Android.
- **Catalog check:** ⚠️ The catalog says "reports say 3 to 5" Pro Searches. The provider table now says 3/day, and Research is 1/month. Status can move from `conflicting` to `doc` for these two figures.

### Grok (xAI) · `https://grok.com`

| Task | Feature or mode | Where to find it | Status |
| --- | --- | --- | --- |
| Chat, writing, coding | Chat | — | ✅ "Limited Chat requests" [grok-pricing] |
| Voice | Voice | — | ✅ Free-tier limit, separate from the paid weekly pool [grok-faq] |
| Analyze files | File uploads | — | ✅ Documented for web, iOS, Android. ❓ The doc doesn't say whether Free has lower limits [grok-faq] |
| Coding agent | Grok Build | — | ✅ "Limited Grok Build agent requests" [grok-pricing] |
| Create an image | Imagine (images) | — | ⚠️ "Limited" on Free per pricing vs. paid-only in third-party reports [grok-pricing] [tp-grok] |
| Video, API, cloud agents | — | — | 💲 [grok-pricing] |
| Current posts on X | Real-time X search | — | ❓ Described generally. No current free-tier doc [grok-web] |

- **Sign-in and platforms:** Sign-in syncs conversations across grok.com, iOS, and Android. Whether signed-out use is allowed isn't documented in the pages reviewed. Grok inside X is a separate service with its own access. [grok-overview] [grok-faq]
- **Limits:** No published numbers. Paid plans moved to a shared weekly pool from June 2026. Free Chat and Voice limits reset on their own schedule. The FAQ was last updated November 23, 2026. Plan names on the pricing page are now Plus, Premium, Super, Ultra, Teams, and Enterprise. [grok-faq] [grok-pricing]
- **Catalog check:** ❓ The catalog's "DeeperSearch" and "Tasks" aren't mentioned on the current pricing or FAQ pages. ⚠️ Imagine availability on Free is unresolved.

### Microsoft Copilot · `https://copilot.cloud.microsoft` (catalog: `copilot.microsoft.com`)

| Task | Feature or mode | Where to find it | Status |
| --- | --- | --- | --- |
| Chat, quick answers | Smart (default), Quick response | Mode selector under the prompt | ✅ [ms-modes] |
| Step-by-step reasoning | Think Deeper | Mode selector | ✅ "Not limited." Microsoft 365 subscribers get priority when capacity is tight [ms-modes] |
| Current facts with citations | Search mode | Mode selector | ✅ Some modes may require sign-in [ms-modes] |
| Analyze a file | File upload | — | ✅ Free, subject to capacity. Files move to OneDrive [ms-change] |
| Create an image | Image creation | — | ⚠️ Overview says Copilot creates images. Sign-in section lists it as a sign-in benefit [ms-free] |
| Research report | Deep Research | — | ❌ Retired August 18, 2026. Researcher needs Microsoft 365 Premium 💲 [ms-deep] |
| Podcasts, Group chat | — | — | ❌ Retired August 18, 2026 [ms-change] |
| Tasks / Cowork | Cowork (Preview) | — | 💲 Premium or Pro required to run tasks [ms-change] |

- **Sign-in and platforms:** Sign-in isn't required. A personal Microsoft account adds history, longer conversations, image creation, and voice. Web, Windows, macOS, iOS, Android, Edge. Sign in to the updated app by December 31, 2026 to keep existing chats. Removed from Samsung and LG TVs on December 1, 2026. [ms-free] [ms-change]
- **Limits:** No published numbers.
- **Catalog check:** ❌ The Deep Research reference is outdated. ⚠️ The launch URL needs a redirect test. ✅ Think Deeper is unlimited.

### DeepSeek · `https://chat.deepseek.com`

| Task | Feature or mode | Where to find it | Status |
| --- | --- | --- | --- |
| Quick chat | Instant Mode (V4-Flash) | Mode picker at chat.deepseek.com † | ✅ [ds-v4] |
| Hard reasoning, coding, maths | Expert Mode (V4-Pro) | "Expert Mode" in app/web | ✅ [ds-v4] [ds-pro] |
| Long pastes | 1M-token context | — | ✅ "Default across all official DeepSeek services" [ds-v4] |
| Current facts | Search toggle | Under the message box † | ✅ Named as an app capability [ds-tools] |
| Analyze a file | File input | — | ✅ App capability [ds-tools]. ⚠️ An April 2026 report said Expert Mode didn't accept uploads at launch [tp-ds] |
| Create an image | — | — | ❌ Not offered |

- **Sign-in and platforms:** ⚠️ Third-party guides disagree on whether an account is required. Web, iOS, Android.
- **Limits:** No consumer quota or paid chat plan is published. Expert Mode may queue at peak times (third-party). API pricing is separate and doesn't apply to the chat app. [ds-tools]
- **Catalog check:** ✅ Matches. `BOT_NOTES` already names Instant and Expert. The DeepThink toggle is described only by third parties since V4 ❓. The catalog paste budget (30,000) is conservative compared with the 1M-token context.

### Meta AI · `https://www.meta.ai`

| Task | Feature or mode | Where to find it | Status |
| --- | --- | --- | --- |
| Everyday questions | Instant | — | ✅ [meta-spark] |
| Harder questions | Thinking | — | ✅ [meta-spark] |
| Understand a photo | Photo and camera input | — | ✅ [meta-spark] |
| Draft an editable document | Create → Canvas | meta.ai composer | ✅ Sign-in with a Meta, Facebook, or Instagram account. Not available to everyone [meta-docs] |
| Create an image | Imagine | `@Meta AI` in group chats † | ✅ More generation on paid Meta One 💲 [meta-one] |
| Voice | Voice conversations | Meta AI app | ✅ Added May 12, 2026 [meta-spark] |
| Upload a document or PDF | — | — | ❓ Only third-party sources describe it, as partial rollout |

- **Sign-in and platforms:** meta.ai, the Meta AI app, WhatsApp, Instagram, Facebook, Messenger, and Threads. Features vary by app and region. [meta-spark] [meta-docs]
- **Limits:** No published numbers. Meta One Core ($7.99) and Premium ($19.99) add image and video usage. Globally available since September 15, 2026. [meta-one]
- **Catalog check:** ⚠️ "Limited testing" is stale.

### Mistral Vibe (formerly Le Chat) · `https://chat.mistral.ai`

| Task | Feature or mode | Where to find it | Status |
| --- | --- | --- | --- |
| Chat, drafting | Vibe (fast) | Fast/think toggle | ✅ Limited messages [mis-pricing] [mis-vibe] |
| Deeper reasoning | Think | Fast/think toggle | ✅ "More extended thinking" on Pro implies some on Free ❓ [mis-vibe] [mis-pricing] |
| Current facts | Web search | — | ✅ Limited [mis-pricing] |
| Research report | Deep Research (Skill) | Skills | ✅ Pro gets "more" reports. ❓ Free amount unpublished [mis-rn0922] [mis-pricing] |
| Analyze a document | Library and document upload | — | ✅ Limited [mis-pricing] |
| Create or edit an image | Image generation | — | ✅ Basic [mis-pricing] |
| Connected apps, recurring jobs | Connectors (100+), up to 5 scheduled tasks | — | ✅ [mis-pricing] |
| Coding agent | Vibe Code (CLI) | Terminal (CLI) | ✅ "Limited coding sessions" [mis-pricing] |
| Run Python on data | Code Interpreter | — | 💲 Paid plans [mis-rn0922] |
| Spreadsheets and slides | — | — | 💲 Pro [mis-pricing] |

- **Sign-in and platforms:** Free account. Web, iOS, Android, CLI. The address is unchanged after the rename. [mis-rename]
- **Limits:** Unpublished. Pro is $14.99/month with up to 6x messages and 5x web searches.
- **Catalog check:** ❌ The code interpreter isn't free. ⚠️ The "Canvas is listed with Pro" note isn't on the current pricing page. A third-party review agrees Canvas is paid.

## Firsthand test plan

None of these have been run. Use a signed-in U.S. **free** personal account. Record each result in this format:

| Date | Chatbot | Device and browser/app | Account tier | Mode or feature label seen | Input | Observed result | Quota or upgrade message |
| --- | --- | --- | --- | --- | --- | --- | --- |
| _untested_ | | | | | | | |

Priority checks, in order of their effect on Guided Path:

1. Copilot: does `https://copilot.microsoft.com` still open the free app or redirect to `copilot.cloud.microsoft`? Is Deep Research absent from the mode menu?
2. Grok (signed in, Free): ask for a square image of a red mug. Record whether an image appears or an upgrade prompt shows.
3. Mistral (Free): ask it to run Python on a three-row CSV. Record whether code runs or an upgrade prompt shows.
4. Perplexity: signed out, then signed in. Record whether Pro Search and Research appear and what counters show.
5. Gemini: check **Settings → Usage Limits** and record how the free limit is shown (5-hour or daily).
6. DeepSeek: signed out at chat.deepseek.com. Can you chat? In Expert Mode, does a PDF attach?
7. Meta AI (meta.ai, signed in): is a document or PDF attach option present?

## Sources

All checked 2026-12-03 unless noted.

| Key | Source | Type |
| --- | --- | --- |
| oai-free | [ChatGPT Free Tier FAQ](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq) | Provider doc |
| oai-plans | [ChatGPT pricing](https://chatgpt.com/pricing/) | Provider doc |
| gem-limits | [Gemini Apps limits and upgrades](https://support.google.com/gemini/answer/16275805?gl=US&hl=en) | Provider doc |
| gem-deep | [Use Deep Research in Gemini Apps](https://support.google.com/gemini/answer/15719111?hl=en) | Provider doc |
| gem-files | [Upload and analyze files in Gemini Apps](https://support.google.com/gemini/answer/14903178?hl=en) | Provider doc |
| cla-plan | [Claude pricing](https://claude.com/pricing) | Provider doc |
| cla-free | [About free Claude usage](https://support.claude.com/en/articles/8602283-about-free-claude-usage) | Provider doc |
| cla-ctx | [How large is Claude's context window?](https://support.claude.com/en/articles/7996848-how-large-is-claude-s-context-window) | Provider doc |
| ppx-plan | [Which Perplexity plan is right for you?](https://www.perplexity.ai/help-center/en/articles/11187416-which-perplexity-subscription-plan-is-right-for-you) | Provider doc |
| ppx-acct | [Perplexity account management and security](https://www.perplexity.ai/help-center/en/articles/10352998-account-management-and-security) | Provider doc |
| grok-pricing | [Grok pricing](https://grok.com/pricing) | Provider doc |
| grok-faq | [Grok FAQ (updated 2026-11-23)](https://docs.grok.com/grok/faq) | Provider doc |
| grok-overview | [Grok overview](https://docs.x.ai/grok/overview) | Provider doc |
| grok-web | [Grok product page](https://x.ai/grok) | Provider doc |
| ms-free | [Copilot (free) vs Copilot in Microsoft 365](https://support.microsoft.com/en-us/microsoft-365-copilot/what-s-the-difference-between-microsoft-copilot-free-and-copilot-in-microsoft-365.) | Provider doc |
| ms-change | [Copilot app updates](https://support.microsoft.com/en-us/microsoft-365-copilot/learning/changes-microsoft-copilot-app) | Provider doc |
| ms-deep | [Deep Research in Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-copilot/deep-research-in-microsoft-copilot) | Provider doc |
| ms-modes | [Conversation modes in Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-copilot/conversation-modes-in-microsoft-copilot) | Provider doc |
| ds-v4 | [DeepSeek V4 Preview release (2026-04-24)](https://api-docs.deepseek.com/news/news260424) | Provider doc |
| ds-pro | [DeepSeek V4-Pro GA (2026-08-13)](https://api-docs.deepseek.com/news/news260813) | Provider doc |
| ds-tools | [DeepSeek app capabilities in the API (2026-11-13)](https://api-docs.deepseek.com/news/news261113/) | Provider doc |
| meta-one | [Introducing Meta One (2026-09-15)](https://about.fb.com/news/2026/09/introducing-meta-one-subscription-service-more-features-ai/) | Provider doc |
| meta-spark | [Introducing Muse Spark (updated 2026-05-12)](https://about.fb.com/news/2026/04/introducing-muse-spark-meta-superintelligence-labs/) | Provider doc |
| meta-docs | [Create text documents with Meta AI](https://www.meta.com/help/artificial-intelligence/1319682792536795/) | Provider doc |
| mis-pricing | [Mistral pricing](https://mistral.ai/pricing/) | Provider doc |
| mis-rename | [Le Chat is now Vibe](https://help.mistral.ai/en/articles/682992-le-chat-is-now-vibe) | Provider doc |
| mis-vibe | [Vibe overview](https://docs.mistral.ai/vibe/overview) | Provider doc |
| mis-rn0922 | [A simpler Vibe experience (2026-09-22)](https://docs.mistral.ai/resources/release-note/2026-09-22-a-simpler-vibe-experience) | Provider doc |
| ow-merge | [Office Watch: Two Copilot apps become one](https://office-watch.com/2026/copilot-apps-merge/) | Third-party |
| tp-grok | [Fello AI: Is Grok AI free?](https://felloai.com/es/is-grok-ai-free/) · [Apidog: How to use Grok for free](https://apidog.com/blog/how-to-use-grok-for-free/) | Third-party |
| tp-oai-dr | [TechRadar: Free ChatGPT users get Deep Research (2025)](https://www.techradar.com/computing/artificial-intelligence/free-chatgpt-users-are-finally-getting-deep-research-access-from-today-but-there-are-restrictions) | Third-party |
| tp-ds | [AIBase: DeepSeek launches Expert Mode (2026-04)](https://news.aibase.com/news/26907) | Third-party |

The OpenAI Deep Research help article linked in PR #15 could not be fetched on 2026-12-03 (client error). Its content isn't used here.
