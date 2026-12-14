# Model catalog research — December 14, 2026

Research cutoff and successful source-check date: **2026-12-14**. Baseline: main commit `fb0ad39288e15de5a054a038fa26a3da1e645301`, with these companies last checked December 7. This is an automated source review, not human approval. It covers Anthropic, Google and Meta; OpenAI/xAI are handled by the parent review.

Prepared replacement array: `/private/tmp/frontier-companies-1214.json`. All 153 prior IDs are retained. The replacement has 203 records: Anthropic 20, Google 108, Meta 75. No production data, commits or publication were changed by this research task.

## What changed this week

- **Google Gemini Nano Banana 3:** GA on the paid Gemini API tier December 8. The current [model card](https://aistudio.google.com/docs/models/gemini-nano-banana-3) and [API changelog](https://aistudio.google.com/docs/changelog) establish the named release. Its transparency, layer and mask controls justify a distinct version rather than an alias of Nano Banana 2.1.
- **Google Gemini Transcribe 1 and Transcribe Live 1:** released December 10. The [recorded-audio card](https://aistudio.google.com/docs/models/gemini-transcribe-1) and [streaming card](https://aistudio.google.com/docs/models/gemini-transcribe-live-1) distinguish the offerings. Eight-hour recordings do not imply eight-hour diarization: diarization is limited to 15 minutes. Streaming sessions have different limits and no speaker diarization/timestamps. The previous 3.5 transcription offerings remain listed.
- **Meta Muse Ember 1.1:** the [developer launch article](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1) explicitly says the model is available in API and Muse Code and is dated December 7. The [research article](https://research.meta.ai/blog/muse-ember-1-1) is dated December 8 and also says “today”; this is a one-day source discrepancy. The catalog uses the earliest explicit availability statement, December 7, rather than December 14. Promotional pricing dates are not release dates. The [version guide](https://dev.meta.ai/docs/muse-ember) lists both 1.0 and 1.1 and recommends 1.1 for new work. Existing ID `muse-ember` remains as **Muse Ember 1.0**, sourced to its [version-specific card](https://dev.meta.ai/models/muse-ember-1-0); new ID `muse-ember-1-1` becomes Meta's everyday feature.
- **Lyria RealTime:** now marked retiring, with confirmed shutdown **December 15**, still future at this review. The [model notice](https://aistudio.google.com/docs/models/lyria-realtime-exp) says there is no automatic reroute or drop-in realtime replacement. This is a lifecycle update, not a new model.

Anthropic's [catalog](https://platform.claude.com/docs/en/models/overview) and [release notes](https://platform.claude.com/docs/en/release-notes/overview) supplied no new named release since the baseline. Fable 5.2/Opus 5.5 and Google's Carbon/Hydrogen feature choices remain supported. Meta Wonder Full remains its capable feature.

## Google platform reconciliation and older coverage corrections

A Gemini API alias retirement does **not** establish retirement of every Google Cloud deployment. Current Cloud cards and the [Cloud lifecycle table](https://docs.cloud.google.com/gemini/platform/models/model-versions) were checked against the separate [Gemini API deprecations](https://aistudio.google.com/docs/deprecations).

| Existing ID | Decision and source |
| --- | --- |
| `gemini-3-5-flash` | Restore available: the API alias routes to 3.6, but its distinct [Cloud deployment](https://docs.cloud.google.com/gemini/platform/models/gemini/3-5-flash) is supported through at least May 19, 2027. Remove the global October 8 retirement date. |
| `gemini-3-7-flash` | Restore retiring: the API alias routes to 3.8, while the [Cloud deployment](https://docs.cloud.google.com/gemini/platform/models/gemini/3-7-flash) remains offered until January 28, 2027. Use that surviving offering's scheduled date. |
| `gemini-omni-flash` (already named Omni 1.1) | Restore retiring: its [Cloud preview](https://docs.cloud.google.com/gemini/platform/models/gemini/omni-1-1-flash) remains separately offered but explicitly deprecated, with no shutdown date. Current API notice says routing to 1.2 began December 10, correcting the previous December 3 statement. Remove the misleading global retirement date. The parent integration corrects the replacement draft's initial preview status to retiring. |
| `gemini-4-argon` | Keep available overall because the [Cloud card](https://docs.cloud.google.com/gemini/platform/models/gemini/4-argon) retains a separate offering through at least October 13, 2027. Explain the future December 15 API transition in the purpose and remove a global retirement date. The parent integration changes the replacement draft's initial retiring status to available. |
| `gemini-3-6-flash` | Keep available through Gemini API and add Cloud's January 28 retirement qualification. A Cloud-only schedule is not a global deadline. |
| `gemini-2-5-pro`, `gemini-2-5-flash` | Keep retired. Cloud's table still contains their old rows, but those rows explicitly give an October 20 retirement. API aliases subsequently rerouted December 1. A catalog link alone is not evidence of current service. |
| `gemini-2-5-flash-live` | Retain the API offering with its earliest-possible March 31, 2027 notice. Disclose that the separate Cloud native-audio deployment retired December 13, 2026. |
| `datagemma` | Keep downloadable weights; [current DataGemma page](https://gemma.ai/models/datagemma/) describes completed research and retired hosted services. Do not globally retire the RIG/RAG research weights or invent a hosted retirement date. |

The December 18 notices for older TTS models remain **earliest possible shutdowns**, not confirmed retirement dates. No December 18 `retirementAt` was added. The past-looking Antigravity description was simplified to identify the current September preview without presenting October 5 as a future event.

Nine Google additions are **older catalog omissions, not December launches**:

- Three separately named, allowlisted cyber variants of [Argon](https://docs.cloud.google.com/gemini/platform/models/gemini/4-argon), [Carbon](https://docs.cloud.google.com/gemini/platform/models/gemini/4-carbon) and [Neon](https://docs.cloud.google.com/gemini/platform/models/gemini/4-neon). Their official lifecycle dates are October 13, November 10 and November 23 respectively. These change access policy/capabilities, not merely pricing or snapshot names.
- **Lyria 2:** currently GA on its [Cloud card](https://docs.cloud.google.com/gemini/platform/models/lyria/lyria-002). Its date is explicitly unresolved: that card says October 27, 2025, whereas [earlier Vertex release notes](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/release-notes) describe GA on May 20. No exact `releasedAt` is fabricated.
- **Text Embedding 004/005, Text Multilingual Embedding 002 and Multimodal Embedding 001:** legacy offered retrieval models with April 1, 2027 retirement. [Text documentation](https://docs.cloud.google.com/gemini/platform/models/embeddings/get-text-embeddings), [multimodal documentation](https://docs.cloud.google.com/gemini/platform/models/embeddings/get-multimodal-embeddings), and the lifecycle table provide the access and original 2024 release dates.
- **Original Gemini Omni Flash Preview:** a separately named June 30 Cloud preview, [deprecated November 6](https://docs.cloud.google.com/gemini/platform/models/gemini/omni-flash-preview), with no specified shutdown date. Its ID is distinct from the preserved Omni 1.1 record.

## Anthropic partner availability

All prior Anthropic records remain. Claude API retirement is not global retirement. The [Bedrock legacy table](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html), [Bedrock lifecycle rules](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html), and [Anthropic partner documentation](https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy) retain these existing-user windows:

- Sonnet 4.5: commercial-region end April 8, 2027; GovCloud end April 27.
- Opus 4.1: supported US-region end January 8, 2027.
- Opus 4.5: Bedrock end May 23, 2027, separately from Claude API's January 22 retirement.

Legacy access is entitlement-dependent and can be lost following inactivity; these are not public new-customer offers. Existing model purposes already reflected the distinctions, so only actual check dates advance.

The [Anthropic Google-managed guide](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/google-managed) and [Google partner catalog](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude) differ in their treatment of older Claude 4-era entries. Google’s current catalog omits Opus 4, Opus 4.1, Sonnet 4 and Sonnet 4.5. Direct old Opus 4/Sonnet 4 cards could not be retrieved in this run. Older search snippets with earliest-retirement commitments were **not** promoted into current-offering evidence. No unsupported old Claude model was added, and the independently verified Bedrock access was preserved.

## Meta specialist coverage corrections

The other **37 Meta additions are older coverage corrections**, not releases during December 7–14, 2026. The [current models-and-libraries hub](https://ai.meta.com/resources/models-and-libraries/), official developer catalog, and family repositories reveal substantial omissions from the prior Llama/Muse-centered list.

| Verified family | Inventory treatment and evidence |
| --- | --- |
| Seamless | Preserve v1 and v2 separately; add Expressive, Streaming, the combined Seamless model and W2v-BERT 2.0. Expressive artifacts require Meta approval, including the combined offering. Combined Seamless is Streaming with the expressive vocoder substituted; retain it as an explicitly named offering, while disclosing that composition and access restriction. The parent adds these qualifications to the replacement draft. [Current repository](https://github.com/facebookresearch/seamless_communication), [v1 announcement](https://ai.meta.com/blog/seamless-m4t/), [November 2023 suite announcement](https://ai.meta.com/blog/seamless-communication/). |
| AudioCraft | Add MusicGen, AudioGen, EnCodec, Multi Band Diffusion, MAGNeT, AudioSeal, MusicGen Style and JASCO as named families. [Current AudioCraft repository](https://github.com/facebookresearch/audiocraft) and eight linked model documents were checked. AudioGen is explicitly the AudioCraft reimplementation, with [August 2, 2023 release evidence](https://ai.meta.com/blog/audiocraft-musicgen-audiogen-encodec-generative-ai-audio/). Other original dates remain unverified rather than inferred from papers. |
| Segment Anything | Add SAM, SAM 2, SAM 2.1, SAM 3, SAM 3D Objects/Body and SAM Audio/Judge. Current repositories retain weights; substantial named versions are separate. [SAM 2 article](https://ai.meta.com/blog/segment-anything-2/) distinguishes the July 2024 weights launch from February 2025 SageMaker access. [SAM 3D announcement](https://ai.meta.com/blog/sam-3d/) and [SAM Audio announcement](https://ai.meta.com/blog/sam-audio/) establish their older releases. |
| Existing SAM 3.1 | Fill its weights-release slot with [March 27, 2026](https://ai.meta.com/blog/segment-anything-model-3/). Its API preview launch date remains unverified; the public description explicitly identifies the displayed date as weights availability. |
| Perception models | Add Perception Encoder, Perception Language Model, PE Audio-Visual and PE Audio-Frame. [Repository updates](https://raw.githubusercontent.com/facebookresearch/perception_models/main/README.md) explicitly give April 17 and December 16, 2025 releases. Backbone sizes and related tuning variants are grouped. |
| Additional speech/retrieval/moderation | Add MMS, NLLB-200, SONAR, MuTox, original Omnilingual ASR and v2. Official repositories show retained downloadable models. [Omnilingual ASR announcement](https://ai.meta.com/blog/omnilingual-asr-advancing-automatic-speech-recognition/) dates the original to November 10, 2025; its repository gives only December 2025 for v2, so that exact day is unknown. |
| Visual/world models | Add DINOv2, DINOv3, V-JEPA 2, 2-AC and 2.1 from current official repositories. [DINOv3 launch article](https://ai.meta.com/blog/dinov3-self-supervised-vision-model/) establishes August 14, 2025. [V-JEPA repository](https://raw.githubusercontent.com/facebookresearch/vjepa2/main/README.md) dates 2.1 to March 16, 2026. V-JEPA 2's [June 11 announcement](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/) and June 25 repository date disagree; exact weights release is left unresolved. |

Muse Video remains announced-only. Muse Spark generations, Wonder, product-only Wonder Full, voice/avatar models, open Muse weights, Llama generations and moderation checkpoints were rechecked and retained. Research weights do not imply an unrestricted commercial license or a hosted service. The provider note states that licenses/access vary.

## Source coverage, freshness and limits

- **All 78 distinct baseline entry `sourceUrl` values were successfully opened**, including specialist Gemma/health, Meta moderation and earlier version repositories. No failed baseline entry source was marked fresh. The URL inventory below records the checked references; shared catalog pages legitimately support multiple entries.
- Complete current entry catalogs, changelogs and lifecycle notices were also opened. All new/changed entry source URLs and new release-evidence URLs were successfully checked. Existing historical release metadata was preserved unless an explicit correction is described; this does not claim every old launch article was re-opened.
- The old Google Cloud documentation paths redirected to the current `/gemini/platform/` namespace where available. A guessed current release-notes path and guessed `/learn/model-versions` path failed; the correct lifecycle path was successfully checked. Legacy Vertex release notes are not claimed as a complete December changelog.
- Research is a catalog-level inventory of named public offerings and connected specialist families, not a census of every FAIR repository, dataset, downstream adapter or pretrained checkpoint in Meta's historical research archive. Software frameworks (such as Fairseq or Detectron as tools) and datasets were not turned into model cards. Size variants, quantizations and equivalent packaging are grouped. No added historical model is represented as a launch this week.
- Browser-readable official documentation establishes the offered access route, not a successful paid inference call, a user's entitlement, region availability or legal suitability for a particular deployment. No downloads, account enrollments or API execution were attempted.
- The current check date is distinct from release/retirement dates. Future December 15 transitions were not applied early; earliest-possible dates were not converted into firm deadlines. Unknown and conflicting launch dates remain explicit.
- All prior IDs and retired entries remain; only models demonstrated to survive on a separate platform were restored. This three-company review is ready for integration with the other providers before the parent advances the catalog-wide cursor.

## Baseline entry-source inventory (successfully checked December 14)


### Anthropic

| Official reference | Baseline model IDs covered |
| --- | --- |
| [platform.claude.com/docs/en/models/overview](https://platform.claude.com/docs/en/models/overview) | `claude-fable-5-1`, `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-4-5`, `claude-fable-5-2`, `claude-mythos-5-2` |
| [platform.claude.com/docs/en/about-claude/model-deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) | `claude-fable-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-5`, `claude-sonnet-4-6`, `claude-sonnet-4-5` |
| [www.anthropic.com/news/cyber-verification-program](https://www.anthropic.com/news/cyber-verification-program) | `claude-mythos-5-1` |
| [www.anthropic.com/claude/mythos](https://www.anthropic.com/claude/mythos) | `claude-mythos-5`, `claude-mythos-preview` |
| [www.anthropic.com/claude-haiku-5-5](https://www.anthropic.com/claude-haiku-5-5) | `claude-haiku-5-5` |
| [platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy](https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy) | `claude-opus-4-1` |

### Google

| Official reference | Baseline model IDs covered |
| --- | --- |
| [aistudio.google.com/docs/models/gemini-4-argon](https://aistudio.google.com/docs/models/gemini-4-argon) | `gemini-4-argon` |
| [aistudio.google.com/docs/models](https://aistudio.google.com/docs/models) | `gemini-3-8-flash`, `gemini-3-5-flash-lite`, `gemini-3-6-flash`, `gemini-3-1-flash-lite`, `gemini-3-1-pro`, `gemini-3-flash`, `gemini-3-8-live`, `gemini-3-8-live-extended-thinking`, `gemini-3-8-flash-tts`, `gemini-3-8-flash-lite-tts`, `gemini-3-5-live-translate`, `nano-banana-2-lite`, `nano-banana-pro`, `lyria-3-5`, `lyria-3-clip`, `gemini-2-5-flash-lite`, `gemini-embedding`, `lyria-3-pro`, `lyria-realtime`, `gemini-deep-research`, `gemini-deep-research-max`, `antigravity-agent`, `gemini-robotics-er-2` |
| [aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog) | `gemini-3-7-flash`, `gemini-3-5-flash`, `nano-banana-2` |
| [aistudio.google.com/docs/transcribe](https://aistudio.google.com/docs/transcribe) | `gemini-3-5-transcribe` |
| [aistudio.google.com/docs/deprecations](https://aistudio.google.com/docs/deprecations) | `gemini-3-1-flash-live`, `gemini-3-1-flash-tts`, `gemini-omni-flash`, `gemini-2-5-pro`, `gemini-2-5-flash`, `nano-banana`, `gemini-2-5-flash-live`, `gemini-2-5-flash-tts`, `gemini-2-5-pro-tts`, `gemini-robotics-er-1-6`, `gemini-deep-research-pro` |
| [docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate) | `veo-3-1`, `veo-3-1-lite`, `veo-3-1-fast` |
| [aistudio.google.com/docs/models/gemini-embedding-2](https://aistudio.google.com/docs/models/gemini-embedding-2) | `gemini-embedding-2` |
| [aistudio.google.com/docs/live-api/live-transcribe](https://aistudio.google.com/docs/live-api/live-transcribe) | `gemini-3-5-transcribe-live` |
| [aistudio.google.com/docs/robotics-streaming](https://aistudio.google.com/docs/robotics-streaming) | `gemini-robotics-er-2-streaming` |
| [aistudio.google.com/docs/models/gemini-nano-banana-2.1](https://aistudio.google.com/docs/models/gemini-nano-banana-2.1) | `nano-banana-2-1` |
| [ai.google.dev/gemma/docs/core](https://ai.google.dev/gemma/docs/core) | `gemma-4-e2b`, `gemma-4-e4b`, `gemma-4-12b`, `gemma-4-26b-a4b`, `gemma-4-31b` |
| [ai.google.dev/gemma/docs/core/model_card_3](https://ai.google.dev/gemma/docs/core/model_card_3) | `gemma-3` |
| [gemma.ai/models/gemma-3n/](https://gemma.ai/models/gemma-3n/) | `gemma-3n` |
| [ai.google.dev/gemma/docs/core/model_card_2](https://ai.google.dev/gemma/docs/core/model_card_2) | `gemma-2` |
| [ai.google.dev/gemma/docs/core/model_card](https://ai.google.dev/gemma/docs/core/model_card) | `gemma-1-1`, `gemma-1` |
| [huggingface.co/google/codegemma-7b-it](https://huggingface.co/google/codegemma-7b-it) | `codegemma` |
| [ai.google.dev/gemma/docs/recurrentgemma](https://ai.google.dev/gemma/docs/recurrentgemma) | `recurrentgemma` |
| [ai.google.dev/gemma/docs/functiongemma](https://ai.google.dev/gemma/docs/functiongemma) | `functiongemma` |
| [ai.google.dev/gemma/docs/paligemma](https://ai.google.dev/gemma/docs/paligemma) | `paligemma` |
| [ai.google.dev/gemma/docs/paligemma/model-card-2](https://ai.google.dev/gemma/docs/paligemma/model-card-2) | `paligemma-2`, `paligemma-2-mix` |
| [ai.google.dev/gemma/docs/shieldgemma](https://ai.google.dev/gemma/docs/shieldgemma) | `shieldgemma`, `shieldgemma-2` |
| [ai.google.dev/gemma/docs/embeddinggemma](https://ai.google.dev/gemma/docs/embeddinggemma) | `embeddinggemma` |
| [ai.google.dev/gemma/docs/embeddinggemma/model_card_2](https://ai.google.dev/gemma/docs/embeddinggemma/model_card_2) | `embeddinggemma-2` |
| [blog.google/innovation-and-ai/technology/developers-tools/translategemma/](https://blog.google/innovation-and-ai/technology/developers-tools/translategemma/) | `translategemma` |
| [developers.google.com/health-ai-developer-foundations/medgemma](https://developers.google.com/health-ai-developer-foundations/medgemma) | `medgemma-1-5`, `medgemma-1` |
| [developers.googleblog.com/en/t5gemma/](https://developers.googleblog.com/en/t5gemma/) | `t5gemma` |
| [blog.google/innovation-and-ai/technology/developers-tools/t5gemma-2/](https://blog.google/innovation-and-ai/technology/developers-tools/t5gemma-2/) | `t5gemma-2` |
| [ai.google.dev/gemma/docs/datagemma](https://ai.google.dev/gemma/docs/datagemma) | `datagemma` |
| [ai.google.dev/gemma/docs/gemma-aps](https://ai.google.dev/gemma/docs/gemma-aps) | `gemma-aps` |
| [huggingface.co/google/gemma-2-2b-jpn-it](https://huggingface.co/google/gemma-2-2b-jpn-it) | `gemma-2-jpn` |
| [ai.google.dev/gemma/docs/diffusiongemma/model_card](https://ai.google.dev/gemma/docs/diffusiongemma/model_card) | `diffusiongemma` |
| [research.google/blog/vaultgemma-the-worlds-most-capable-differentially-private-llm/](https://research.google/blog/vaultgemma-the-worlds-most-capable-differentially-private-llm/) | `vaultgemma` |
| [huggingface.co/google/codegemma-1.1-7b-it](https://huggingface.co/google/codegemma-1.1-7b-it) | `codegemma-1-1` |
| [aistudio.google.com/docs/models/gemini-4-carbon](https://aistudio.google.com/docs/models/gemini-4-carbon) | `gemini-4-carbon` |
| [aistudio.google.com/docs/models/genie-4](https://aistudio.google.com/docs/models/genie-4) | `genie-4` |
| [blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/project-genie/) | `genie-3` |
| [aistudio.google.com/docs/models/gemini-4-hydrogen](https://aistudio.google.com/docs/models/gemini-4-hydrogen) | `gemini-4-hydrogen` |
| [aistudio.google.com/docs/models/gemini-decision-1](https://aistudio.google.com/docs/models/gemini-decision-1) | `gemini-decision-1` |
| [aistudio.google.com/docs/models/gemini-omni-flash](https://aistudio.google.com/docs/models/gemini-omni-flash) | `gemini-omni-1-2-flash` |
| [docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-8-flash-cyber](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-8-flash-cyber) | `gemini-3-8-flash-cyber` |
| [aistudio.google.com/docs/models/gemini-4-neon](https://aistudio.google.com/docs/models/gemini-4-neon) | `gemini-4-neon` |
| [aistudio.google.com/docs/models/gemini-4-live](https://aistudio.google.com/docs/models/gemini-4-live) | `gemini-4-live` |
| [aistudio.google.com/docs/models/gemini-4-live-translate](https://aistudio.google.com/docs/models/gemini-4-live-translate) | `gemini-4-live-translate` |
| [gemma.ai/models/cellgemma/model-card/](https://gemma.ai/models/cellgemma/model-card/) | `cellgemma` |
| [developers.google.com/health-ai-developer-foundations/medgemma/model-card](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card) | `medgemma-2` |
| [developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr) | `medasr` |
| [developers.google.com/health-ai-developer-foundations/txgemma/model-card](https://developers.google.com/health-ai-developer-foundations/txgemma/model-card) | `txgemma` |
| [developers.google.com/health-ai-developer-foundations/medsiglip](https://developers.google.com/health-ai-developer-foundations/medsiglip) | `medsiglip` |
| [developers.google.com/health-ai-developer-foundations/hear/model-card](https://developers.google.com/health-ai-developer-foundations/hear/model-card) | `hear` |
| [developers.google.com/health-ai-developer-foundations/path-foundation/model-card](https://developers.google.com/health-ai-developer-foundations/path-foundation/model-card) | `path-foundation` |
| [developers.google.com/health-ai-developer-foundations/derm-foundation](https://developers.google.com/health-ai-developer-foundations/derm-foundation) | `derm-foundation` |
| [developers.google.com/health-ai-developer-foundations/cxr-foundation](https://developers.google.com/health-ai-developer-foundations/cxr-foundation) | `cxr-foundation` |

### Meta

| Official reference | Baseline model IDs covered |
| --- | --- |
| [dev.meta.ai/resources/blog/build-with-muse-wonder](https://dev.meta.ai/resources/blog/build-with-muse-wonder) | `muse-wonder-full` |
| [dev.meta.ai/models/muse-spark](https://dev.meta.ai/models/muse-spark) | `muse-spark-1-3` |
| [dev.meta.ai/models/muse-image](https://dev.meta.ai/models/muse-image) | `muse-image` |
| [ai.meta.com/blog/introducing-muse-image-muse-video-msl](https://ai.meta.com/blog/introducing-muse-image-muse-video-msl) | `muse-video` |
| [ai.meta.com/blog/llama-4-multimodal-intelligence/](https://ai.meta.com/blog/llama-4-multimodal-intelligence/) | `llama-4-maverick`, `llama-4-scout` |
| [github.com/meta-llama/llama-models](https://github.com/meta-llama/llama-models) | `llama-3-3-70b`, `llama-3-2-90b-vision`, `llama-3-2-11b-vision`, `llama-3-2-3b`, `llama-3-2-1b`, `llama-3-1-405b`, `llama-3-1-70b`, `llama-3-1-8b`, `llama-3-70b`, `llama-3-8b` |
| [about.fb.com/news/2023/07/llama-2/](https://about.fb.com/news/2023/07/llama-2/) | `llama-2` |
| [ai.meta.com/blog/code-llama-large-language-model-coding/](https://ai.meta.com/blog/code-llama-large-language-model-coding/) | `code-llama` |
| [dev.meta.ai/models/muse-spark-1-2](https://dev.meta.ai/models/muse-spark-1-2) | `muse-spark-1-2` |
| [dev.meta.ai/models/muse-spark-1-1](https://dev.meta.ai/models/muse-spark-1-1) | `muse-spark-1-1` |
| [dev.meta.ai/models/muse-glimmer](https://dev.meta.ai/models/muse-glimmer) | `muse-glimmer` |
| [dev.meta.ai/models/muse-voice-transcribe](https://dev.meta.ai/models/muse-voice-transcribe) | `muse-voice-transcribe` |
| [research.meta.ai/blog/bringing-your-muse-to-life](https://research.meta.ai/blog/bringing-your-muse-to-life) | `muse-realtime-voice`, `muse-realtime-avatar` |
| [dev.meta.ai/models/sam-3-1](https://dev.meta.ai/models/sam-3-1) | `sam-3-1` |
| [dev.meta.ai/llama/docs/model-cards-and-prompt-formats/llama-guard-4](https://dev.meta.ai/llama/docs/model-cards-and-prompt-formats/llama-guard-4) | `llama-guard-4` |
| [github.com/meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama) | `llama-guard-3-8b`, `llama-guard-3-1b`, `llama-guard-3-11b-vision`, `llama-guard-2`, `llama-guard-1`, `prompt-guard` |
| [dev.meta.ai/llama/docs/model-cards-and-prompt-formats/prompt-guard](https://dev.meta.ai/llama/docs/model-cards-and-prompt-formats/prompt-guard) | `prompt-guard-2-86m`, `prompt-guard-2-22m` |
| [dev.meta.ai/products/meta-model-api](https://dev.meta.ai/products/meta-model-api) | `muse-wonder` |
| [huggingface.co/meta-models/Muse-Spark-Open-816B-A42B](https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B) | `muse-spark-open` |
| [dev.meta.ai/models/muse-ember](https://dev.meta.ai/models/muse-ember) | `muse-ember` |

## Additional entry and release references successfully checked

These supplement the baseline inventory above. Each URL was opened in this review; dates and status conclusions are explained in the sections above.

- [docs.cloud.google.com/gemini/platform/models/gemini/3-7-flash](https://docs.cloud.google.com/gemini/platform/models/gemini/3-7-flash)
- [docs.cloud.google.com/gemini/platform/models/gemini/3-5-flash](https://docs.cloud.google.com/gemini/platform/models/gemini/3-5-flash)
- [aistudio.google.com/docs/models/gemini-3.5-transcribe](https://aistudio.google.com/docs/models/gemini-3.5-transcribe)
- [docs.cloud.google.com/gemini/platform/models/gemini/omni-1-1-flash](https://docs.cloud.google.com/gemini/platform/models/gemini/omni-1-1-flash)
- [aistudio.google.com/docs/models/lyria-realtime-exp](https://aistudio.google.com/docs/models/lyria-realtime-exp)
- [gemma.ai/models/datagemma/](https://gemma.ai/models/datagemma/)
- [aistudio.google.com/docs/models/gemini-nano-banana-3](https://aistudio.google.com/docs/models/gemini-nano-banana-3)
- [aistudio.google.com/docs/models/gemini-transcribe-1](https://aistudio.google.com/docs/models/gemini-transcribe-1)
- [aistudio.google.com/docs/models/gemini-transcribe-live-1](https://aistudio.google.com/docs/models/gemini-transcribe-live-1)
- [docs.cloud.google.com/gemini/platform/models/gemini/4-argon](https://docs.cloud.google.com/gemini/platform/models/gemini/4-argon)
- [docs.cloud.google.com/gemini/platform/models/gemini/4-carbon](https://docs.cloud.google.com/gemini/platform/models/gemini/4-carbon)
- [docs.cloud.google.com/gemini/platform/models/gemini/4-neon](https://docs.cloud.google.com/gemini/platform/models/gemini/4-neon)
- [docs.cloud.google.com/gemini/platform/models/lyria/lyria-002](https://docs.cloud.google.com/gemini/platform/models/lyria/lyria-002)
- [docs.cloud.google.com/gemini/platform/models/embeddings/get-text-embeddings](https://docs.cloud.google.com/gemini/platform/models/embeddings/get-text-embeddings)
- [docs.cloud.google.com/gemini/platform/models/model-versions](https://docs.cloud.google.com/gemini/platform/models/model-versions)
- [docs.cloud.google.com/gemini/platform/models/embeddings/get-multimodal-embeddings](https://docs.cloud.google.com/gemini/platform/models/embeddings/get-multimodal-embeddings)
- [docs.cloud.google.com/gemini/platform/models/gemini/omni-flash-preview](https://docs.cloud.google.com/gemini/platform/models/gemini/omni-flash-preview)
- [dev.meta.ai/models/muse-ember-1-0](https://dev.meta.ai/models/muse-ember-1-0)
- [github.com/facebookresearch/seamless_communication](https://github.com/facebookresearch/seamless_communication)
- [raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/MUSICGEN.md](https://raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/MUSICGEN.md)
- [raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/ENCODEC.md](https://raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/ENCODEC.md)
- [raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/MBD.md](https://raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/MBD.md)
- [raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/MAGNET.md](https://raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/MAGNET.md)
- [raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/WATERMARKING.md](https://raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/WATERMARKING.md)
- [raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/MUSICGEN_STYLE.md](https://raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/MUSICGEN_STYLE.md)
- [raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/JASCO.md](https://raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/JASCO.md)
- [raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/AUDIOGEN.md](https://raw.githubusercontent.com/facebookresearch/audiocraft/main/docs/AUDIOGEN.md)
- [github.com/facebookresearch/segment-anything](https://github.com/facebookresearch/segment-anything)
- [github.com/facebookresearch/sam2](https://github.com/facebookresearch/sam2)
- [github.com/facebookresearch/sam3](https://github.com/facebookresearch/sam3)
- [github.com/facebookresearch/sam-3d-objects](https://github.com/facebookresearch/sam-3d-objects)
- [github.com/facebookresearch/sam-3d-body](https://github.com/facebookresearch/sam-3d-body)
- [github.com/facebookresearch/sam-audio](https://github.com/facebookresearch/sam-audio)
- [github.com/facebookresearch/perception_models](https://github.com/facebookresearch/perception_models)
- [github.com/facebookresearch/fairseq/tree/main/examples/mms](https://github.com/facebookresearch/fairseq/tree/main/examples/mms)
- [github.com/facebookresearch/fairseq/tree/nllb](https://github.com/facebookresearch/fairseq/tree/nllb)
- [github.com/facebookresearch/SONAR](https://github.com/facebookresearch/SONAR)
- [raw.githubusercontent.com/facebookresearch/seamless_communication/main/src/seamless_communication/cli/toxicity/mutox/README.md](https://raw.githubusercontent.com/facebookresearch/seamless_communication/main/src/seamless_communication/cli/toxicity/mutox/README.md)
- [github.com/facebookresearch/omnilingual-asr](https://github.com/facebookresearch/omnilingual-asr)
- [github.com/facebookresearch/dinov2](https://github.com/facebookresearch/dinov2)
- [raw.githubusercontent.com/facebookresearch/dinov3/main/README.md](https://raw.githubusercontent.com/facebookresearch/dinov3/main/README.md)
- [raw.githubusercontent.com/facebookresearch/vjepa2/main/README.md](https://raw.githubusercontent.com/facebookresearch/vjepa2/main/README.md)
- [dev.meta.ai/resources/blog/build-with-muse-ember-1-1](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1)
- [ai.meta.com/blog/seamless-communication/](https://ai.meta.com/blog/seamless-communication/)
- [ai.meta.com/blog/seamless-m4t/](https://ai.meta.com/blog/seamless-m4t/)
- [raw.githubusercontent.com/facebookresearch/seamless_communication/main/README.md](https://raw.githubusercontent.com/facebookresearch/seamless_communication/main/README.md)
- [ai.meta.com/blog/audiocraft-musicgen-audiogen-encodec-generative-ai-audio/](https://ai.meta.com/blog/audiocraft-musicgen-audiogen-encodec-generative-ai-audio/)
- [ai.meta.com/blog/segment-anything-foundation-model-image-segmentation/](https://ai.meta.com/blog/segment-anything-foundation-model-image-segmentation/)
- [ai.meta.com/blog/segment-anything-2/](https://ai.meta.com/blog/segment-anything-2/)
- [raw.githubusercontent.com/facebookresearch/sam2/main/README.md](https://raw.githubusercontent.com/facebookresearch/sam2/main/README.md)
- [ai.meta.com/blog/sam-3d/](https://ai.meta.com/blog/sam-3d/)
- [ai.meta.com/blog/sam-audio/](https://ai.meta.com/blog/sam-audio/)
- [raw.githubusercontent.com/facebookresearch/perception_models/main/README.md](https://raw.githubusercontent.com/facebookresearch/perception_models/main/README.md)
- [ai.meta.com/blog/multilingual-model-speech-recognition/](https://ai.meta.com/blog/multilingual-model-speech-recognition/)
- [ai.meta.com/blog/omnilingual-asr-advancing-automatic-speech-recognition/](https://ai.meta.com/blog/omnilingual-asr-advancing-automatic-speech-recognition/)
- [ai.meta.com/blog/dinov3-self-supervised-vision-model/](https://ai.meta.com/blog/dinov3-self-supervised-vision-model/)

