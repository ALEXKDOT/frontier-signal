# Weekly publication review — December 14, 2026

Automated source review from the December 7 completed check, with overlap beginning November 30. Base main: `fb0ad39288e15de5a054a038fa26a3da1e645301`. Research dates refer to actual checks, not the scheduled trigger. The Briefing-first interface, historical imports, original disclosure dates and current editorial schema remain authoritative. No shared chat or old ChatGPT Sites dependency.

## OpenAI catalog

The [complete catalog](https://developers.openai.com/api/docs/models/all), [changelog](https://developers.openai.com/api/docs/changelog), [lifecycle table](https://developers.openai.com/api/docs/deprecations), [pricing inventory](https://developers.openai.com/api/docs/pricing) and [release notes](https://help.openai.com/en/articles/9624314-model-release-notes) were checked December 14. GPT-6.3 Astra launched in the API December 11 and replaces 6.2 Astra as the featured capable model; 6.2 Sol remains the practical selection. Earlier offered versions are retained. The [6.3 card](https://developers.openai.com/api/docs/models/gpt-6.3-astra) documents direct audio, video inspection through a tool and persistent reasoning. These are capabilities, not a guarantee of reliability.

December 11 also added Healthcare configurations to 6.3 Astra, 6.1 Terra and 6 Luna. These are grouped under their underlying models, consistent with the earlier Healthcare entries. The [configuration documentation](https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api) describes a clinical search index and tailored instructions; no independent clinical validation is asserted.

The catalog and individual cards now explicitly mark GPT-5, Mini, Nano, Pro, o3 and o3-pro shut down. Their preannounced December 11 date is retained and all six become retired. The lifecycle table still places these rows under Upcoming/Deprecated despite the elapsed date; current model-specific shutdown labels support the change. This differs from the four older audio conflicts, where model cards still say shut down but lifecycle dates remain in the future (January 20). Those four stay explicitly unconfirmed. Three historical retired descriptions were corrected to remove stale language implying continuing service; no historical identities or dates were removed.

GPT-5.6 Sol/Terra product retirements remain targeted for December 23; both remain in the API inventory, with product exceptions described. Future voice, image and older-model retirements remain future. Regional service-tier and fine-tuning-feature changes are not whole-model retirements. Restricted Cyber, Rosalind and CSAM-classifier offerings remain separately labeled; aliases, snapshots and product configurations do not become extra underlying model versions.

## xAI catalog

Reconciled the [full model overview](https://docs.grok.com/developers/models), [pricing inventory](https://docs.grok.com/developers/pricing), [release notes](https://docs.grok.com/developers/release-notes), seven text-model cards, voice inventory and video inventory. All existing source URLs resolve at their current docs.grok.com destinations. No new named model, retirement or featured-pair change was verified. Grok 4.7/4.3 remain featured; the 4.20 multi-agent configuration remains beta. Voice 2.0 remains deprecated with no specified shutdown, 3.0 remains current. The original video endpoint remains available for editing and extension alongside the 1.5 generation models. Image quality aliases and automatic redirects remain grouped with their underlying models.

## Source inventory for the two-provider reconciliation

Each link below was opened on December 14; the five OpenAI and three xAI indexes above provide whole-catalog reconciliation. Historical launch metadata was preserved unless a verified change is described above. No live account access or model execution is claimed.

- [deprecations](https://developers.openai.com/api/docs/deprecations) — checked.
- [csam-classifier](https://developers.openai.com/api/docs/guides/csam-classifier) — checked.
- [all](https://developers.openai.com/api/docs/models/all) — checked.
- [chat-latest](https://developers.openai.com/api/docs/models/chat-latest) — checked.
- [gpt-4o-audio-preview](https://developers.openai.com/api/docs/models/gpt-4o-audio-preview) — checked.
- [gpt-4o-mini-audio-preview](https://developers.openai.com/api/docs/models/gpt-4o-mini-audio-preview) — checked.
- [gpt-4o-mini-realtime-preview](https://developers.openai.com/api/docs/models/gpt-4o-mini-realtime-preview) — checked.
- [gpt-4o-realtime-preview](https://developers.openai.com/api/docs/models/gpt-4o-realtime-preview) — checked.
- [gpt-5](https://developers.openai.com/api/docs/models/gpt-5) — checked.
- [gpt-5-mini](https://developers.openai.com/api/docs/models/gpt-5-mini) — checked.
- [gpt-5-nano](https://developers.openai.com/api/docs/models/gpt-5-nano) — checked.
- [gpt-5-pro](https://developers.openai.com/api/docs/models/gpt-5-pro) — checked.
- [gpt-6-cyber](https://developers.openai.com/api/docs/models/gpt-6-cyber) — checked.
- [gpt-6.2-astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra) — checked.
- [gpt-6.2-sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol) — checked.
- [gpt-6.3-astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) — checked.
- [gpt-image-2.6-flare](https://developers.openai.com/api/docs/models/gpt-image-2.6-flare) — checked.
- [gpt-image-2.6-sunburst](https://developers.openai.com/api/docs/models/gpt-image-2.6-sunburst) — checked.
- [gpt-live-1.1](https://developers.openai.com/api/docs/models/gpt-live-1.1) — checked.
- [o3](https://developers.openai.com/api/docs/models/o3) — checked.
- [o3-pro](https://developers.openai.com/api/docs/models/o3-pro) — checked.
- [speech-to-text](https://docs.grok.com/developers/model-capabilities/audio/speech-to-text) — checked.
- [imagine-image-quality-nov-2](https://docs.x.ai/developers/migration/imagine-image-quality-nov-2) — checked.
- [speech-to-speech](https://docs.x.ai/developers/model-capabilities/audio/speech-to-speech) — checked.
- [overview](https://docs.x.ai/developers/model-capabilities/video/overview) — checked.
- [models](https://docs.x.ai/developers/models) — checked.
- [grok-4.20-beta-0309-non-reasoning](https://docs.x.ai/developers/models/grok-4.20-beta-0309-non-reasoning) — checked.
- [grok-4.20-multi-agent-0309](https://docs.x.ai/developers/models/grok-4.20-multi-agent-0309) — checked.
- [grok-4.20-reasoning](https://docs.x.ai/developers/models/grok-4.20-reasoning) — checked.
- [grok-4.3](https://docs.x.ai/developers/models/grok-4.3) — checked.
- [grok-4.5](https://docs.x.ai/developers/models/grok-4.5) — checked.
- [grok-4.6](https://docs.x.ai/developers/models/grok-4.6) — checked.
- [grok-4.7](https://docs.x.ai/developers/models/grok-4.7) — checked.
- [release-notes](https://docs.x.ai/developers/release-notes) — checked.
- [20001193-gpt-rosalind-for-life-sciences-research](https://help.openai.com/en/articles/20001193-gpt-rosalind-for-life-sciences-research) — checked.
- [20001258-openai-daybreak-trusted-access-for-cyber-overview](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access-for-cyber-overview) — checked.
- [9624314-model-release-notes](https://help.openai.com/en/articles/9624314-model-release-notes) — checked.
- [GPT-6 product release](https://openai.com/index/gpt-6-for-everyone/) — checked.
- [GPT-6.1 Terra release](https://openai.com/index/introducing-gpt-6-1-terra/) — checked.

## Integration and validation

The [incident ledger](2026-12-14-incidents-research.md) and [three-provider catalog ledger](2026-12-14-catalog-research.md) document the complementary source checks, access limitations and held candidates. The edition adds eight developments, including a June incident disclosed December 9 and two missed December 1–2 reports caught by overlap. All 139 previous record identities, factual content and import provenance remain; only their briefing selection flags change. The seventh control case preserves the six earlier cases, including Hugging Face.

The rolling outlook now covers December 14, 2026–December 14, 2031. It remains qualitatively more concerning and unrated, while distinguishing implemented safeguards, independently retested remediation, voluntary proposals and conditional deployment assessments. All six pathway summaries and three Concern ladder explanations reflect this evidence. Attempted external access is not promoted to durable persistence; concern-lowering tests are explicit.

All five catalogs were checked December 14. There are 309 stored records: OpenAI 88, Anthropic 20, Google 108, Meta 75 and xAI 18. The existing current-offering definition includes 284 records, including explicitly unconfirmed availability; retired and announced-only entries are excluded. Five recent releases were added, alongside 46 historical coverage corrections (nine Google and 37 Meta). Six OpenAI entries retired. Three Google models were restored for their surviving Cloud availability. Featured changes are OpenAI's capable model and Meta's practical model; earlier versions remain.

Root cross-checks additionally confirmed Google's API changelog and Cloud lifecycle differences, Meta's two Ember versions, the dated Ember developer announcement, SAM 3.1's March weights release and the Seamless repository's access requirements. Argon is available overall despite an API-only transition. Omni 1.1 remains offered but deprecated, and is marked retiring without an invented shutdown date. Seamless Expressive and the combined offering explicitly require approval for expressive artifacts. No inference calls or entitlement checks are claimed.


## Validation and presentation

`npm run build` passed on the final files: 147 research notes, six pathways and provenance gates; five providers and 309 catalog entries; all 42 automated tests. The browser suite passed 157 assertions across 1440, 1024, 768, 390 and 320 pixel widths. It covers the six primary views, all selected briefing records, provider catalogs, filters, empty states, dialogs, keyboard/focus behavior, themes, reduced motion and old routes. No browser errors or horizontal page overflow were found.

Desktop and mobile screenshots of the briefing, catalog, control cases and ladder were inspected. This caught a redundant same-month coverage range; the formatter now displays one month when both endpoints match. The new command-server case and the persistence explanation remain readable, with the attempted/established distinction prominent. The app asset version was refreshed. Build and browser checks were rerun after the final changes.

Historical event content (apart from featured flags), import dates, coverage mappings and provenance were compared against the base commit and remain unchanged. All previous model identities remain. Source limitations and held candidates are documented in the companion ledgers; no inaccessible claim was promoted to verified evidence.

## Release verification

Publication requires the exact commit's `Publish Frontier Signal` workflow to complete successfully and all four changed public files to match their checked local SHA-256 hashes. The local receipt `/private/tmp/frontier-signal-release-2026-12-14.json` records the commit, workflow URL and live verification after publication. The research ledgers alone do not establish deployment success.
