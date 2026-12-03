# Prompt Builder free chatbot capabilities

**Checked December 2, 2026 (U.S. Eastern).** This is a documentation snapshot of the nine consumer chatbots in the Prompt Builder v5.x project notes. It covers free personal use in the providers’ own web and mobile apps. Access can vary by sign-in state, region, device, rollout, and remaining quota. I used provider docs, pricing, and release notes. I did not run signed-in free-account tests or confirm the launch URLs in the current repository checkout. The links below are provider destinations.

## Quick comparison

All nine support ordinary text chat for tasks such as drafting, summarizing pasted text, brainstorming, and getting code help. The table highlights tools beyond text chat.

| Chatbot | Web and research | Files and output | Media and other tools | Free-tier boundary that matters |
| --- | --- | --- | --- | --- |
| [ChatGPT](https://chatgpt.com/) | Web search and limited Deep Research | File and image uploads, data analysis | Image generation, limited voice, existing GPTs | Uploads, data analysis, and images have separate limits. Deep Research has an in-product counter. [Free FAQ][oai-free] · [Plans][oai-plans] · [Deep Research][oai-deep] |
| [Gemini](https://gemini.google.com/) | Google Search through Deep Research, with limited free availability | File analysis, Canvas for writing and code, slide generation | Image and music generation, audio overviews, quizzes and flashcards | Google lists 32K tokens of context on the free plan. Long chats and files can consume the available context and usage quickly. Video generation and scheduled actions require a paid AI plan. [Limits][gem-limits] · [Uploads][gem-files] · [Deep Research][gem-deep] |
| [Claude](https://claude.ai/) | Web search and URL fetching | Document and image uploads, in-chat code execution, Artifacts, downloadable documents, spreadsheets, slides, and PDFs | Anthropic also lists memory, app connections, and Claude Design on Free | Five-hour and weekly usage caps. Web search and URL fetching consume that allowance. Dedicated Research and Claude Code require a paid plan. [Plans][cla-plan] · [Search][cla-search] · [Files][cla-files] · [Research][cla-deep] |
| [Perplexity](https://www.perplexity.ai/) | Cited basic search, plus **3 Pro Searches/day** and **1 Research query/month** in its detailed plan table | Limited basic uploads | Model selected automatically on Free | The plan table lists image generation, file and app creation, and advanced model selection as paid. [Plan comparison][ppx-plan] |
| [Grok](https://grok.com/) | Real-time web and public X search, reasoning | Chat supports file and PDF analysis. The docs do not give a stable free attachment quota | Limited image generation and free voice access with caps | Pricing lists video generation outside Free. Grok on X and standalone Grok can have different access, so check the destination separately. [Pricing][grok-pricing] · [Features][grok-web] · [FAQ][grok-faq] · [Grok on X][grok-x] |
| [Microsoft Copilot](https://copilot.cloud.microsoft/) | Real-time web answers and Edge page summaries | Limited file and image uploads for analysis | Signing in with a personal account unlocks history, image creation, longer conversations, and voice. Image editing is documented | Consumer Deep Research retired August 18, 2026. The free personal Copilot app and Copilot inside Microsoft 365 apps have different entitlements. [Free Copilot][ms-free] · [App changes][ms-change] · [Deep Research retirement][ms-deep] · [Images][ms-images] |
| [DeepSeek](https://chat.deepseek.com/) | Web search and reasoning in the free official assistant | Photo and file attachments are documented for the official app. Check file formats and upload behavior in the target browser | The consumer app supports voice-related features. Check availability on the target platform | DeepSeek does not publish a stable consumer quota table in the sources reviewed. Its API documentation lists separate tool charges. [Official app announcement][ds-app] · [App listing][ds-ios] · [App tools and API distinction][ds-tools] |
| [Meta AI](https://www.meta.ai/) | Web search and everyday answers. Meta documents Instant and Thinking modes for supported surfaces | Photo understanding. Meta previously described web document upload and PDF export as tests, so verify current access before promising either | Image creation and editing, plus voice on supported surfaces. Video tools vary by surface, rollout, and allowance | Meta says the core assistant stays free and paid plans add higher media usage. The separate Muse personal agent has its own availability. [Core and subscriptions][meta-free] · [Web and voice][meta-app] · [Thinking and photos][meta-spark] · [Images][meta-image] · [Muse agent][meta-agent] |
| [Mistral Vibe (formerly Le Chat)](https://chat.mistral.ai/) | Limited web search | Limited document and image uploads and coding sessions | Basic image generation and editing. Pricing also lists connectors and up to five scheduled tasks under Free | Mistral positions longer-running agent work and all-day coding under Pro. The existing Le Chat address still opens Vibe. [Pricing][mis-pricing] · [Product][mis-product] · [Rename][mis-rename] |

## How this can inform Prompt Builder

| User goal | Free-first starting point | What a Prompt Builder preset can do |
| --- | --- | --- |
| Find current facts with sources | Perplexity basic search, or web search in the user’s preferred chatbot | Ask for direct source links, dates, and a short explanation of any conflicting sources. |
| Compare several sources in a report | Gemini or ChatGPT Deep Research, or Perplexity Research when quota remains | Supply the research brief and scope. If the research mode is unavailable, use regular search and ask for a smaller, cited comparison. |
| Analyze a file or screenshot | ChatGPT, Gemini, Claude, and other providers with documented uploads | Tell the user which file to attach in the provider’s app. For a text fallback, ask them to paste the relevant excerpt or a few CSV rows. |
| Review code or preview a single-file HTML draft | Any chatbot for text review. Claude Artifacts or Gemini Canvas for a preview when available | Ask for one complete HTML file and the checks to run. If a preview tool is unavailable, ask for the full HTML in a single code block. |
| Generate or edit an image | ChatGPT, Gemini, Grok, Copilot, Meta AI, or Mistral Vibe, subject to availability | Pass the scene, aspect ratio, and constraints. Tell the user to select the provider’s image tool where needed. |
| Look up what people are saying on X | Grok | Ask for public X links and timestamps. Request independent sources for factual claims. |

Keep the default workflow as **copy prompt → launch provider → paste**. Optional instructions can tell users when to enable Search, choose a research mode, or attach a file in the provider’s UI. The same saved prompt can still work as text in another chatbot. Treat model names and quotas as dated reference information, especially if the catalog is used in the offline single-file app. If the current Mistral label still says “Le Chat,” check the label in the app before changing it. Mistral confirms the provider address stays the same.

## Verification before using this in a release

Use a signed-in U.S. personal account on the free plan. Record the provider, destination, desktop or Android, date, feature and mode label, result, and any quota or upgrade message. Repeat guest access checks separately if the launch flow depends on them. Record whether the feature was available and whether it actually completed the task. A paid session can be useful for comparison, but it cannot establish free access.

| Check | Input | What to capture |
| --- | --- | --- |
| Copy & Launch | A short multiline prompt with a distinctive first and last line | Destination, clipboard contents, and whether all lines survived. |
| Search | “Find the provider’s official free-plan page. Give the URL and one stated limit.” | A primary-source link that opens and supports the claim. |
| File input | A synthetic one-page PDF or three-row CSV with a known answer | Whether the file attached and the answer matches. Record mobile and desktop separately. |
| Output | “Make a one-page HTML checklist with three items.” | Plain code, interactive preview, or downloadable file, depending on the provider. |
| Image | “Create a square image of a red mug on a white desk.” | Whether an image was returned and whether the UI showed a quota or upgrade requirement. |
| Research | Use the same short comparison brief in the provider’s named research mode | Whether the mode appeared, ran, supplied sources, or reported an allowance. |

## Source notes

- Perplexity’s marketing overview emphasizes paid uploads, but its detailed plan comparison explicitly includes limited basic uploads on Standard. The same comparison supplies the Pro Search and Research quotas used above. [Overview][ppx-overview] · [Plan comparison][ppx-plan]
- For DeepSeek, the app announcement and store listing establish the free consumer product. The November 2026 provider announcement identifies search, files, links, and voice as app capabilities now exposed through separately billed API tools. It does not establish identical features on every consumer device. [App announcement][ds-app] · [Official app listing][ds-ios] · [November announcement][ds-tools]
- Meta’s announcements cover multiple products and rollouts. Use the Meta AI web destination to verify what a Prompt Builder user sees before adding a feature-specific instruction. [Meta AI app][meta-app] · [Meta One][meta-free] · [Muse announcement][meta-agent]

[oai-free]: https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq
[oai-plans]: https://chatgpt.com/pricing/
[oai-deep]: https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt
[gem-limits]: https://support.google.com/gemini/answer/16275805?gl=US&hl=en
[gem-files]: https://support.google.com/gemini/answer/14903178?hl=en
[gem-deep]: https://support.google.com/gemini/answer/15719111?hl=en
[cla-plan]: https://claude.com/pricing
[cla-search]: https://support.claude.com/en/articles/10684626-enable-and-use-web-search
[cla-files]: https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude
[cla-deep]: https://support.claude.com/en/articles/11088861-use-research-on-claude
[ppx-plan]: https://www.perplexity.ai/help-center/en/articles/11187416-which-perplexity-subscription-plan-is-right-for-you
[ppx-overview]: https://www.perplexity.ai/hub
[grok-pricing]: https://grok.com/pricing
[grok-web]: https://x.ai/grok
[grok-faq]: https://docs.grok.com/grok/faq
[grok-x]: https://help.x.com/en/using-x/about-grok
[ms-free]: https://support.microsoft.com/en-us/microsoft-365-copilot/what-s-the-difference-between-microsoft-copilot-free-and-copilot-in-microsoft-365.
[ms-change]: https://support.microsoft.com/en-us/microsoft-365-copilot/learning/changes-microsoft-copilot-app
[ms-deep]: https://support.microsoft.com/en-us/microsoft-copilot/deep-research-in-microsoft-copilot
[ms-images]: https://support.microsoft.com/en-us/microsoft-copilot/using-image-generation-in-microsoft-copilot
[ds-app]: https://api-docs.deepseek.com/news/news250115/
[ds-ios]: https://apps.apple.com/us/app/deepseek-ai-assistant/id6737597349
[ds-tools]: https://api-docs.deepseek.com/news/news261113/
[meta-free]: https://about.fb.com/news/2026/09/introducing-meta-one-subscription-service-more-features-ai/
[meta-app]: https://about.fb.com/news/2025/04/introducing-meta-ai-app-new-way-access-ai-assistant/
[meta-spark]: https://about.fb.com/news/2026/04/introducing-muse-spark-meta-superintelligence-labs/
[meta-image]: https://about.fb.com/news/2026/07/introducing-muse-image-meta-ai/
[meta-agent]: https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/
[mis-pricing]: https://mistral.ai/pricing/
[mis-product]: https://mistral.ai/products/vibe/
[mis-rename]: https://help.mistral.ai/en/articles/682992-le-chat-is-now-vibe
