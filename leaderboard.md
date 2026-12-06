# AI video model leaderboard for ad prompts (Kling, Seedance, Veo, Wan, MiniMax, Happy Horse)

Six video models, the same 7 ad prompts, every clip scored out of 10. This is the [Creative Arena](https://www.sprites.ai/creative-arena) round 1 bakeoff (September 2026) by [Sprites](https://www.sprites.ai).

## How the scoring works

- Every model gets the identical prompt for each ad brief.
- Each clip is scored out of 10 for that brief.
- A model's average is the mean of its clip scores across the briefs it ran.
- A win is a brief where the model's clip is the top take. Storm (no usable take) and Motion design (won by Claude Opus 5.5 writing code, not a video model) are not counted as wins.
- Averages are over different numbers of briefs, so read them with the "briefs run" column.

## Ranked by average score

| Rank | Model | Average | Briefs run | Wins |
|---|---|---|---|---|
| 1 | MiniMax H3 Max | 7.25 | 4 | 0 |
| 2 | Happy Horse | 7.14 | 7 | 0 |
| 3 | Kling 3.0 | 6.93 | 7 | 2 |
| 4 | Veo 3.1 Fast | 6.88 | 4 | 0 |
| 5 | Seedance 2.0 Fast | 6.74 | 7 | 3 |
| 6 | Wan 3.0 | 6.70 | 5 | 0 |

Seedance 2.0 Fast has the lowest average of the three models that ran all 7 briefs. It scored 2.5 on the motion brief, where it misspelled the wordmark 'SPRITS'. It also has the most wins. Models that did not run the motion brief are not penalised by that low score, so compare averages with the briefs-run column in view.

## Scores by prompt

| Prompt | Kling 3.0 | Seedance 2.0 Fast | Veo 3.1 Fast | Wan 3.0 | MiniMax H3 Max | Happy Horse |
|---|---|---|---|---|---|---|
| [Motion design](prompts/motion-design-brand-intro.md) | 3.5 | 2.5 | 4 | 5 | 5.5 | 4.5 |
| [Face realism](prompts/face-realism-close-up.md) | 7 | **9** | 8.5 | 7 | 7.5 | 8 |
| [E-com product ad](prompts/ecom-product-ad.md) | **8.5** | 7 | 6.5 | 8 | 8 | 7.5 |
| [UGC creator ad](prompts/ugc-creator-ad.md) | 8 | **8.7** | 8.5 | 7 | 8 | 8.5 |
| [Physics and action](prompts/physics-and-action.md) | **9** | 6.5 | - | 6.5 | - | 8 |
| [Storm crowd dance](prompts/storm-crowd-dance.md) | 5.5 | 5 | - | - | - | **7** |
| [Rapper on orange](prompts/rapper-on-orange.md) | 7 | **8.5** | - | - | - | 6.5 |

A dash means the model was not run on that prompt. Bold is the top video-model score. On motion design, Claude Opus 5.5 writing code scored 10, above every video model.

## Wins by model

- Seedance 2.0 Fast: 3 (face realism, UGC creator ad, rapper on orange)
- Kling 3.0: 2 (e-com product ad, physics and action)

## By job

- Faces and UGC: Seedance 2.0 Fast.
- Product packshots and physics: Kling 3.0.
- Dialogue generated inside the clip: Veo 3.1.
- Logo intros and motion graphics: a text model writing the motion in code.

See every clip: [Creative Arena prompts](https://www.sprites.ai/creative-arena/prompts). Head-to-heads: [Kling vs Veo](https://www.sprites.ai/creative-arena/kling-vs-veo), [Seedance vs Veo](https://www.sprites.ai/creative-arena/seedance-vs-veo).

Back to the [README](README.md).
