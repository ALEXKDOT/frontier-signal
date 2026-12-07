# December 7, 2026 catalog research: Anthropic, Google and Meta

Actual source-check date: **2026-12-07**. Baseline: the November 30 catalog in `dist/data/models.json`. This is an automated source reconciliation, not human review. Production data was not edited by this research task.

Replacement company objects: `/private/tmp/frontier-companies-1207.json` (JSON array, Anthropic/Google/Meta only). Final counts: **Anthropic 20**, **Google 96**, **Meta 37**; current offerings excluding retired/announced entries: **20 / 89 / 36**. No featured-pair change is warranted: Fable 5.2 / Opus 5.5, Carbon / Hydrogen, and Wonder Full / Ember remain supported by official positioning.

## Anthropic check

- The [Claude release notes](https://platform.claude.com/docs/en/release-notes/overview) now explicitly confirm Sonnet 4.5's November 30 shutdown on the Claude API. However, the [lifecycle page](https://platform.claude.com/docs/en/about-claude/model-deprecations) and [Bedrock runtime model table](https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy) confirm continued deprecated Bedrock availability. Retain `retiring`; explain the platform distinction rather than hiding an offered model.
- [AWS's legacy lifecycle table](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html) gives Sonnet 4.5 EOL as April 8, 2027 in listed commercial regions and April 27 in GovCloud. Opus 4.5's Bedrock EOL is May 23, 2027, distinct from the January 22 Claude API deadline. Remove the two cards' single `retirementAt` fields and retain the schedules in their purposes so a date cannot imply global withdrawal. AWS legacy access is for existing users; region and inactivity conditions apply.
- Add **Claude Opus 4.1** as a historical coverage correction. It remains offered to existing Bedrock users in the supported US regions until January 8, 2027, despite its August 5, 2026 Claude API retirement. Its actual August 5, 2025 launch is established by the release notes, not inferred from its snapshot suffix.
- No new named Claude generation was verified. All previous active/restricted entries remain in the replacement objects. Mythos Preview remains deprecated without an announced final date. The November 30 removal of Opus 4.8 fast mode is a configuration change; Opus 4.8 itself remains offered, so it is not a retirement or a new version.

## Google check

### New releases

- **Gemini 4 Live** and **Gemini 4 Live Translate** launched December 2, 2026, established in the [API release notes](https://aistudio.google.com/docs/changelog) and the individual [Live](https://aistudio.google.com/docs/models/gemini-4-live) and [Live Translate](https://aistudio.google.com/docs/models/gemini-4-live-translate) cards. Live's thinking levels are configurations of one endpoint. Earlier 3.8 Live, 3.8 Live Extended Thinking and 3.5 Live Translate remain listed; no shutdown date is announced for them.
- **CellGemma** open weights launched December 1, established by the [Gemma releases page](https://gemma.ai/models/releases/) and [launch announcement](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/). The [model card](https://gemma.ai/models/cellgemma/model-card/) identifies its Gemma 4 E4B base and cellular-response prediction purpose. The entry describes scientific use without treating benchmark or treatment claims as clinical validation.
- **MedGemma 2** open weights launched December 3, established by the [Google Research launch announcement](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/). Group E4B and 26B MoE under one specialized family card, consistent with earlier MedGemma cards; the quantized E4B package is not a separate model. The [model card](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card) distinguishes native audio on E4B. [MedGemma's overview](https://developers.google.com/health-ai-developer-foundations/medgemma) explicitly retains versions 1 and 1.5.

### Lifecycle changes

- The [Google lifecycle table](https://aistudio.google.com/docs/deprecations) confirms that 2.5 Pro now routes to 3.8 Flash and 2.5 Flash to 3.5 Flash-Lite, effective December 1. Mark both old underlying models retired; retaining a resolving endpoint does not mean retaining that model.
- Omni 1.1 now routes to 1.2 from December 3. Mark 1.1 retired, preserving its history and launch date. Argon is newly deprecated, with a December 15 redirect to Carbon; mark it `retiring` with that future date.
- Keep Flash-Lite 2.5 for existing users. Keep the three older TTS entries' December 18 dates explicitly described as earliest possible shutdowns, not confirmed retirements. Keep Nano Banana and 2.5 Flash Live's March 2027 earliest-date wording.
- [Google Cloud's Veo card](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate) still offers Veo 3.1 and Fast as GA and Lite as preview. Gemini API preview shutdowns do not remove these separate Cloud offerings.

### Historical coverage corrections

The [complete Health AI Developer Foundations catalog](https://developers.google.com/health-ai-developer-foundations/) identifies seven earlier offerings absent from the baseline. They fit the maintained speech, retrieval, perception and generative-model scope: **MedASR, TxGemma, MedSigLIP, HeAR, Path Foundation, Derm Foundation and CXR Foundation**. These are additions to catalog coverage, not seven new releases this week. Derm and CXR are explicitly legacy but available for existing applications. Their downloadable status follows the catalog's open-weight scope; the purpose text preserves the legacy restriction.

- [MedSigLIP's launch](https://research.google/blog/medgemma-our-most-capable-open-models-for-health-ai-development/) establishes July 9, 2025.
- [Path and Derm's original announcement](https://research.google/blog/health-specific-embedding-tools-for-dermatology-and-pathology/) establishes March 8, 2024 **research API release**, not the later open-weight release. The `releaseKind` states that distinction.
- MedASR's [January 13, 2026 announcement](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/) says it was recently released, while its [model card](https://huggingface.co/google/medasr) lists a creation date. Neither is converted into a public launch date. TxGemma, HeAR and CXR also retain explicit unverified-date notes because the checked sources do not establish an exact original public release date.
- The [DiffusionGemma launch announcement](https://blog.google/innovation-and-ai/technology/developers-tools/diffusion-gemma-faster-text-generation/) again verifies June 10, 2026; retain the prior correction. The Gemma releases index does not contain every specialized release.

## Meta check

Reconciled the current developer landing page, Model API inventory, individual Muse/SAM pages, Llama repository and PurpleLlama inventory. **No new named offering, retirement or featured change was verified.** The API still lists Wonder, Spark 1.3/1.2/1.1, Ember, Image, Voice Transcribe and SAM 3.1. Wonder Full remains subscription access through Muse Code. Muse Video remains announced-only; downloadable Muse and Llama families remain included. Contributor variants, quantizations and API packaging are grouped.

Preserved the existing uncertain release notes for Realtime Voice/Avatar, SAM 3.1 and older moderation models. The [Llama repository overview](https://github.com/meta-llama/llama-models) lists December 4 for Llama 3.3, but the version-specific [license](https://github.com/meta-llama/llama-models/blob/main/models/llama3_3/LICENSE) explicitly gives December 6, 2024. Retain the already-used version-specific release date. Similarly, VaultGemma's original [Google Research announcement](https://research.google/blog/vaultgemma-the-worlds-most-capable-differentially-private-llm/) is September 12, 2025 while the Gemma index says September 13; its existing announcement-based date is retained.

## Limits and validation

Every original entry's `sourceUrl` was opened on December 7; every new entry has an accessible official catalog or model-card source. Redirecting Gemma documentation was checked at its current `gemma.ai` destination. No source-access failure prevents advancing these three provider/model check dates. This does not claim live account access, deployment testing, or independent performance verification. Existing historical release metadata was retained unless a concrete correction is described above; source check dates are not launch dates.

No catalog-wide check date or history was advanced here because the other two providers are outside this subtask. No production file, synced `sources/` file, commit or publication was changed. The replacement array was checked for unique IDs, valid offered featured references, complete release metadata or explicit unverified notes, and consistent actual check dates. The parent task should run the repository's complete build after integrating all providers.

## Checked source inventory

All links below were checked **2026-12-07**. This inventory includes the current entry sources and additional catalog, lifecycle and date-verification pages. Search results served only as discovery; no new claim relies solely on a snippet.


### Anthropic

- [Claude Fable 5.1; Claude Opus 5.5; Claude Sonnet 5.5; Claude Haiku 4.5; Claude Fable 5.2; Claude Mythos 5.2](https://platform.claude.com/docs/en/models/overview) — accessible.
- [Claude Fable 5; Claude Opus 5; Claude Opus 4.8; Claude Opus 4.7; Claude Opus 4.6; Claude Opus 4.5; Claude Sonnet 5; Claude Sonnet 4.6; Claude Sonnet 4.5](https://platform.claude.com/docs/en/about-claude/model-deprecations) — accessible.
- [Claude Mythos 5.1](https://www.anthropic.com/news/cyber-verification-program) — accessible.
- [Claude Mythos 5; Claude Mythos Preview](https://www.anthropic.com/claude/mythos) — accessible.
- [Claude Haiku 5.5](https://www.anthropic.com/claude-haiku-5-5) — accessible.
- [Claude Opus 4.1](https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy) — accessible.
- [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) — accessible.
- [Fable 5.2 model card](https://platform.claude.com/docs/en/models/fable-5-2/overview) — accessible.
- [Opus 5.5 model card](https://platform.claude.com/docs/en/models/opus-5-5/overview) — accessible.
- [Amazon Bedrock lifecycle policy](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html) — accessible.
- [Amazon Bedrock legacy lifecycle table](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html) — accessible.

### Google

- [Gemini 4 Argon](https://aistudio.google.com/docs/models/gemini-4-argon) — accessible.
- [Gemini 3.8 Flash; Gemini 3.5 Flash-Lite; Gemini 3.6 Flash; Gemini 3.1 Flash-Lite; Gemini 3.1 Pro; Gemini 3 Flash; Gemini 3.8 Live; Gemini 3.8 Live Extended Thinking; Gemini 3.8 Flash TTS; Gemini 3.8 Flash-Lite TTS; Gemini 3.5 Live Translate; Nano Banana 2 Lite; Nano Banana Pro; Lyria 3.5; Lyria 3 Clip; Gemini 2.5 Flash-Lite; Gemini Embedding; Lyria 3 Pro; Lyria RealTime; Gemini Deep Research; Gemini Deep Research Max; Antigravity Agent; Gemini Robotics ER 2](https://aistudio.google.com/docs/models) — accessible.
- [Gemini 3.7 Flash; Gemini 3.5 Flash; Nano Banana 2](https://aistudio.google.com/docs/changelog) — accessible.
- [Gemini 3.5 Transcribe](https://aistudio.google.com/docs/transcribe) — accessible.
- [Gemini 3.1 Flash Live; Gemini 3.1 Flash TTS; Gemini Omni 1.1 Flash; Gemini 2.5 Pro; Gemini 2.5 Flash; Nano Banana; Gemini 2.5 Flash Live; Gemini 2.5 Flash TTS; Gemini 2.5 Pro TTS; Gemini Robotics ER 1.6; Gemini Deep Research Pro (December 2025)](https://aistudio.google.com/docs/deprecations) — accessible.
- [Veo 3.1; Veo 3.1 Lite; Veo 3.1 Fast](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate) — accessible.
- [Gemini Embedding 2](https://aistudio.google.com/docs/models/gemini-embedding-2) — accessible.
- [Gemini 3.5 Transcribe Live](https://aistudio.google.com/docs/live-api/live-transcribe) — accessible.
- [Gemini Robotics ER 2 Streaming](https://aistudio.google.com/docs/robotics-streaming) — accessible.
- [Nano Banana 2.1](https://aistudio.google.com/docs/models/gemini-nano-banana-2.1) — accessible.
- [Gemma 4 E2B; Gemma 4 E4B; Gemma 4 12B Unified; Gemma 4 26B A4B; Gemma 4 31B](https://ai.google.dev/gemma/docs/core) — accessible. Redirect verified: [https://gemma.ai/models/gemma-4/](https://gemma.ai/models/gemma-4/).
- [Gemma 3](https://ai.google.dev/gemma/docs/core/model_card_3) — accessible. Redirect verified: [https://gemma.ai/models/gemma-3/](https://gemma.ai/models/gemma-3/).
- [Gemma 3n](https://gemma.ai/models/gemma-3n/) — accessible.
- [Gemma 2](https://ai.google.dev/gemma/docs/core/model_card_2) — accessible. Redirect verified: [https://gemma.ai/models/gemma-2/](https://gemma.ai/models/gemma-2/).
- [Gemma 1.1; Gemma 1](https://ai.google.dev/gemma/docs/core/model_card) — accessible. Redirect verified: [https://gemma.ai/models/gemma-1/](https://gemma.ai/models/gemma-1/).
- [CodeGemma](https://huggingface.co/google/codegemma-7b-it) — accessible.
- [RecurrentGemma](https://ai.google.dev/gemma/docs/recurrentgemma) — accessible. Redirect verified: [https://gemma.ai/models/recurrentgemma/](https://gemma.ai/models/recurrentgemma/).
- [FunctionGemma](https://ai.google.dev/gemma/docs/functiongemma) — accessible. Redirect verified: [https://gemma.ai/models/functiongemma/](https://gemma.ai/models/functiongemma/).
- [PaliGemma](https://ai.google.dev/gemma/docs/paligemma) — accessible. Redirect verified: [https://gemma.ai/models/paligemma/](https://gemma.ai/models/paligemma/).
- [PaliGemma 2; PaliGemma 2 mix](https://ai.google.dev/gemma/docs/paligemma/model-card-2) — accessible. Redirect verified: [https://gemma.ai/models/paligemma/model-card-v2/](https://gemma.ai/models/paligemma/model-card-v2/).
- [ShieldGemma; ShieldGemma 2](https://ai.google.dev/gemma/docs/shieldgemma) — accessible. Redirect verified: [https://gemma.ai/models/shieldgemma/](https://gemma.ai/models/shieldgemma/).
- [EmbeddingGemma](https://ai.google.dev/gemma/docs/embeddinggemma) — accessible. Redirect verified: [https://gemma.ai/models/embeddinggemma/](https://gemma.ai/models/embeddinggemma/).
- [EmbeddingGemma 2](https://ai.google.dev/gemma/docs/embeddinggemma/model_card_2) — accessible. Redirect verified: [https://gemma.ai/models/embeddinggemma/model-card-v2/](https://gemma.ai/models/embeddinggemma/model-card-v2/).
- [TranslateGemma](https://blog.google/innovation-and-ai/technology/developers-tools/translategemma/) — accessible.
- [MedGemma 1.5; MedGemma 1](https://developers.google.com/health-ai-developer-foundations/medgemma) — accessible.
- [T5Gemma](https://developers.googleblog.com/en/t5gemma/) — accessible.
- [T5Gemma 2](https://blog.google/innovation-and-ai/technology/developers-tools/t5gemma-2/) — accessible.
- [DataGemma](https://ai.google.dev/gemma/docs/datagemma) — accessible. Redirect verified: [https://gemma.ai/models/datagemma/](https://gemma.ai/models/datagemma/).
- [Gemma-APS](https://ai.google.dev/gemma/docs/gemma-aps) — accessible. Redirect verified: [https://gemma.ai/models/gemma-aps/](https://gemma.ai/models/gemma-aps/).
- [Gemma 2 JPN](https://huggingface.co/google/gemma-2-2b-jpn-it) — accessible.
- [DiffusionGemma](https://ai.google.dev/gemma/docs/diffusiongemma/model_card) — accessible. Redirect verified: [https://gemma.ai/models/diffusiongemma/model-card/](https://gemma.ai/models/diffusiongemma/model-card/).
- [VaultGemma](https://research.google/blog/vaultgemma-the-worlds-most-capable-differentially-private-llm/) — accessible.
- [CodeGemma 1.1](https://huggingface.co/google/codegemma-1.1-7b-it) — accessible.
- [Gemini 4 Carbon](https://aistudio.google.com/docs/models/gemini-4-carbon) — accessible.
- [Genie 4](https://aistudio.google.com/docs/models/genie-4) — accessible.
- [Genie 3](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/) — accessible.
- [Gemini 4 Hydrogen](https://aistudio.google.com/docs/models/gemini-4-hydrogen) — accessible.
- [Gemini Decision 1](https://aistudio.google.com/docs/models/gemini-decision-1) — accessible.
- [Gemini Omni 1.2 Flash](https://aistudio.google.com/docs/models/gemini-omni-flash) — accessible.
- [Gemini 3.8 Flash Cyber](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-8-flash-cyber) — accessible.
- [Gemini 4 Neon](https://aistudio.google.com/docs/models/gemini-4-neon) — accessible.
- [Gemini 4 Live](https://aistudio.google.com/docs/models/gemini-4-live) — accessible.
- [Gemini 4 Live Translate](https://aistudio.google.com/docs/models/gemini-4-live-translate) — accessible.
- [CellGemma](https://gemma.ai/models/cellgemma/model-card/) — accessible.
- [MedGemma 2](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card) — accessible.
- [MedASR](https://developers.google.com/health-ai-developer-foundations/medasr) — accessible.
- [TxGemma](https://developers.google.com/health-ai-developer-foundations/txgemma/model-card) — accessible.
- [MedSigLIP](https://developers.google.com/health-ai-developer-foundations/medsiglip) — accessible.
- [HeAR](https://developers.google.com/health-ai-developer-foundations/hear/model-card) — accessible.
- [Path Foundation](https://developers.google.com/health-ai-developer-foundations/path-foundation/model-card) — accessible.
- [Derm Foundation](https://developers.google.com/health-ai-developer-foundations/derm-foundation) — accessible.
- [CXR Foundation](https://developers.google.com/health-ai-developer-foundations/cxr-foundation) — accessible.
- [Gemma documentation entry point](https://ai.google.dev/gemma/docs) — accessible.
- [Gemma full family catalog](https://gemma.ai/models/) — accessible.
- [Gemma releases](https://gemma.ai/models/releases/) — accessible.
- [CellGemma launch](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) — accessible.
- [MedGemma 2 launch](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/) — accessible.
- [MedGemma 2 E4B weights](https://huggingface.co/google/medgemma-2-E4B-it) — accessible.
- [MedGemma 2 26B weights](https://huggingface.co/google/medgemma-2-26B-A4B-it) — accessible.
- [Health AI complete catalog](https://developers.google.com/health-ai-developer-foundations/) — accessible.
- [TxGemma overview](https://developers.google.com/health-ai-developer-foundations/txgemma) — accessible.
- [HeAR overview](https://developers.google.com/health-ai-developer-foundations/hear) — accessible.
- [Path Foundation overview](https://developers.google.com/health-ai-developer-foundations/path-foundation) — accessible.
- [MedASR model card](https://huggingface.co/google/medasr) — accessible.
- [MedASR and MedGemma 1.5 announcement](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/) — accessible.
- [MedSigLIP launch](https://research.google/blog/medgemma-our-most-capable-open-models-for-health-ai-development/) — accessible.
- [Path/Derm research API launch](https://research.google/blog/health-specific-embedding-tools-for-dermatology-and-pathology/) — accessible.
- [DiffusionGemma launch](https://blog.google/innovation-and-ai/technology/developers-tools/diffusion-gemma-faster-text-generation/) — accessible.

### Meta

- [Muse Wonder Full](https://dev.meta.ai/resources/blog/build-with-muse-wonder) — accessible.
- [Muse Spark 1.3](https://dev.meta.ai/models/muse-spark) — accessible.
- [Muse Image](https://dev.meta.ai/models/muse-image) — accessible.
- [Muse Video](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl) — accessible. Redirect verified: [https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/).
- [Llama 4 Maverick; Llama 4 Scout](https://ai.meta.com/blog/llama-4-multimodal-intelligence/) — accessible.
- [Llama 3.3 70B; Llama 3.2 90B Vision; Llama 3.2 11B Vision; Llama 3.2 3B; Llama 3.2 1B; Llama 3.1 405B; Llama 3.1 70B; Llama 3.1 8B; Llama 3 70B; Llama 3 8B](https://github.com/meta-llama/llama-models) — accessible.
- [Llama 2](https://about.fb.com/news/2023/07/llama-2/) — accessible.
- [Code Llama](https://ai.meta.com/blog/code-llama-large-language-model-coding/) — accessible.
- [Muse Spark 1.2](https://dev.meta.ai/models/muse-spark-1-2) — accessible.
- [Muse Spark 1.1](https://dev.meta.ai/models/muse-spark-1-1) — accessible.
- [Muse Glimmer](https://dev.meta.ai/models/muse-glimmer) — accessible.
- [Muse Voice Transcribe](https://dev.meta.ai/models/muse-voice-transcribe) — accessible.
- [Muse Realtime Voice; Muse Realtime Avatar](https://research.meta.ai/blog/bringing-your-muse-to-life) — accessible.
- [SAM 3.1](https://dev.meta.ai/models/sam-3-1) — accessible.
- [Llama Guard 4](https://dev.meta.ai/llama/docs/model-cards-and-prompt-formats/llama-guard-4) — accessible.
- [Llama Guard 3 8B; Llama Guard 3 1B; Llama Guard 3 11B Vision; Llama Guard 2; Llama Guard 1; Prompt Guard](https://github.com/meta-llama/PurpleLlama) — accessible.
- [Prompt Guard 2 86M; Prompt Guard 2 22M](https://dev.meta.ai/llama/docs/model-cards-and-prompt-formats/prompt-guard) — accessible.
- [Muse Wonder](https://dev.meta.ai/products/meta-model-api) — accessible.
- [Muse Spark Open](https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B) — accessible.
- [Muse Ember](https://dev.meta.ai/models/muse-ember) — accessible.
- [Meta developer catalog entry point (redirects to home)](https://dev.meta.ai/models) — accessible.
- [Meta developer catalog](https://dev.meta.ai/) — accessible.
- [Meta developer release blog index](https://dev.meta.ai/resources/blog) — accessible.
- [Meta API docs entry point](https://dev.meta.ai/docs) — accessible.
- [Meta API full overview](https://dev.meta.ai/docs/overview) — accessible.
- [Llama 3.3 version license](https://github.com/meta-llama/llama-models/blob/main/models/llama3_3/LICENSE) — accessible.
- [Llama 3.3 model card](https://github.com/meta-llama/llama-models/blob/main/models/llama3_3/MODEL_CARD.md) — accessible.
