# Weekly publication review — December 7, 2026

Automated review from the November 30 completed cursor, with overlap beginning November 23. Base main: `7d1ba9eea597518c8a2b87c0cbdfdbf5a215de05`. The existing Briefing-first interface, historical imports and source provenance remain the starting point. Neither the shared chat nor the old ChatGPT Sites publication is a dependency.

## OpenAI catalog review

Checked the complete [model catalog](https://developers.openai.com/api/docs/models/all), [API changelog](https://developers.openai.com/api/docs/changelog), [lifecycle schedule](https://developers.openai.com/api/docs/deprecations), [pricing inventory](https://developers.openai.com/api/docs/pricing) and [model release notes](https://help.openai.com/en/articles/9624314-model-release-notes). All 87 stored entries were reconciled. No new underlying named model or featured-pair change was found. GPT-6.2 Astra/Sol remain featured; the November 24 Healthcare configurations and Chat Latest refresh were already recorded. December API administration and alerting features do not create new model versions.

The lifecycle schedule now places GPT Image 1 mini and 1.5 under completed December 1 shutdowns. They are retained as retired records and omitted from current offerings. New December 1 notices schedule GPT-Live 1 and GPT-Realtime-2 shutdowns for June 1, 2027; both remain offered and become retiring. The December 11 GPT-5/o3 deadlines have not yet passed. Regional service-tier and API-feature retirements are not whole-model retirements.

The November 23 product retirement note was caught in this review: GPT-5.6 Sol in Chat/Work/Codex and Terra in Work/Codex are targeted for December 23 removal. The note preserves Sol through Daybreak Blue and Terra for UAE-resident workspaces. Both models remain in the API catalog, so their cards explain the product-specific change without claiming global retirement.

Four older audio entries remain unconfirmed. The catalog and individual [GPT-4o Audio preview](https://developers.openai.com/api/docs/models/gpt-4o-audio-preview) and [Realtime preview](https://developers.openai.com/api/docs/models/gpt-4o-realtime-preview) cards say shut down, while the lifecycle table still lists the family names with January 20, 2027 shutdowns. This disagreement was not newly resolved; no date or certainty was invented. Non-preview URLs failed to resolve through the research tool, while links from the official catalog resolved to the preview cards.

Checked [Daybreak access](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access) and [Rosalind access](https://help.openai.com/en/articles/20001193-gpt-rosalind-for-life-sciences-research): the existing 5.5/5.6/6 Cyber and Rosalind Research/Discovery scope remains supported, with separate approvals and product limitations. These specialist models remain restricted, not public flagship replacements.

## xAI catalog review

The official documentation redirects from docs.x.ai to docs.grok.com. Checked the [model overview](https://docs.grok.com/developers/models), [full pricing inventory](https://docs.grok.com/developers/pricing), [release notes](https://docs.grok.com/developers/release-notes), [video inventory](https://docs.grok.com/developers/model-capabilities/video/overview), [voice selection](https://docs.grok.com/developers/model-capabilities/audio/speech-to-speech), [transcription inventory](https://docs.grok.com/developers/model-capabilities/audio/speech-to-text), and [multi-agent status](https://docs.grok.com/developers/model-capabilities/text/multi-agent). All 18 stored entries reconcile without a lineup change. Grok 4.7/4.3 remain featured; Voice 2.0 is deprecated without a dated shutdown, Voice 3.0 is current, and the multi-agent version is still beta. Earlier redirects and retirements remain recorded. Image quality settings, voice aliases and video rendering options do not establish additional underlying models.

## Research integration

The separate incident and three-provider catalog ledgers record additional source checks and candidate decisions. The integrated edition adds eight developments and corrects METR’s revised pretraining-loss range without changing its original disclosure date. All 131 prior identities and historical import provenance remain. The six existing control cases remain; the new selected material does not establish a new operational loss-of-control incident. The outlook, all six pathways and two Concern ladder explanations reflect the new evidence.


## Catalog reconciliation

All five providers were checked December 7. The catalog contains 258 stored entries, including retired and announced records: OpenAI 87, Anthropic 20, Google 96, Meta 37 and xAI 18. The public directory retains 236 entries under its existing definition of offered or explicitly unconfirmed availability. Four Google releases are new this week (CellGemma, Gemini 4 Live, Live Translate and MedGemma 2); eight additions correct historical omissions (Opus 4.1 on Bedrock and seven Google health-model families). Five old underlying models are now retired; future shutdowns and platform-specific access remain explicit. All five featured pairs are unchanged. Source disagreements and unverified launch dates remain labeled rather than resolved by inference.

## Validation and visual review

`npm run build` passed: 139 research notes, all six pathways and source/provenance gates; five providers and 258 catalog entries; 42 automated tests. `npm run test:ui` passed 157 assertions across 1440, 1024, 768, 390 and 320 pixel widths, including six primary views, interactions, keyboard/focus behavior, themes, reduced motion, old routes, every provider catalog and search empty states. No browser errors or horizontal page overflow were found.

Desktop and mobile screenshots of the briefing and catalog were visually inspected. This caught an existing six-record rendering cap that omitted two selected records, including the training-delay safeguard. Removed that cap, added five viewport checks that the rendered briefing exactly matches the selected record identities, and reran the full build and browser suite successfully. The briefing now includes all eight selections. The app asset cache version was refreshed.

Historical report dates, import coverage and provenance were compared against the base commit. Only the intended METR record changed substantively among historical records. No new probabilities or human-review claims were introduced. Research access limitations and held candidates are recorded in the companion incident ledger; inaccessible material was not promoted to verified evidence.

## Release verification

Publication requires the exact commit’s `Publish Frontier Signal` workflow to succeed and all four changed public files to match their checked local hashes. The local release receipt at `/private/tmp/frontier-signal-release-2026-12-07.json` records the commit, workflow and live verification after publication; the research ledgers alone do not establish deployment success.
