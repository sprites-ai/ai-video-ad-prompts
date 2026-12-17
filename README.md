# AI video prompt examples for ads (tested on 6 video models)

This repo has 7 AI video ad prompts, copied word for word, plus 20 vertical recipes written from the rules those tests produced. Each of the 7 was run unchanged on up to 6 video models: Kling 3.0, Seedance 2.0 Fast, Veo 3.1 Fast, Wan 3.0, MiniMax H3 Max and Happy Horse. Every clip was scored out of 10 for that ad brief. You get the exact prompt, the score per model, what broke, and a rule for writing the next prompt. The 20 recipes were not run in that bakeoff and have no scores.

Run by [Sprites](https://www.sprites.ai/creative-arena). Watch every clip on the [Creative Arena prompts page](https://www.sprites.ai/creative-arena/prompts).

## The 7 prompts

| # | Prompt | What it tests | Best score |
|---|---|---|---|
| 1 | [Motion design](prompts/motion-design-brand-intro.md) | Whether a video model can render a brand wordmark and flat motion graphics. | Claude Opus 5.5 writing code, 10 (best video model: MiniMax H3 Max, 5.5) |
| 2 | [Face realism](prompts/face-realism-close-up.md) | Skin, light and a micro-expression on a close-up portrait. | Seedance 2.0 Fast, 9 |
| 3 | [E-com product ad](prompts/ecom-product-ad.md) | A packshot with a readable label and a liquid splash. | Kling 3.0, 8.5 |
| 4 | [UGC creator ad](prompts/ugc-creator-ad.md) | A phone-selfie creator holding a product, natural delivery. | Seedance 2.0 Fast, 8.7 |
| 5 | [Physics and action](prompts/physics-and-action.md) | Cause-and-effect: a glass falls, shatters and splashes. | Kling 3.0, 9 |
| 6 | [The "Storm" crowd dance](prompts/storm-crowd-dance.md) | A viral trend template: a synchronised crowd around one still figure. | Happy Horse, 7 (no usable take) |
| 7 | [Rapper on orange](prompts/rapper-on-orange.md) | A performance to camera on a seamless backdrop. | Seedance 2.0 Fast, 8.5 |

## 20 vertical recipes (not scored)

Shot notes for a specific business. Each one applies a rule from the bakeoff above. None of them was run on the six models, so there is no score and they are not in the [leaderboard](leaderboard.md). "Try first" is the model that won the closest scored brief, not a result for this recipe.

| Recipe | Format it borrows | Try first, from the bakeoff |
|---|---|---|
| [Law firm consultation](prompts/recipe-law-firm.md) | Face beats, no wordmark | Seedance 2.0 Fast |
| [Dentist, no before-and-after](prompts/recipe-dentist.md) | UGC, say what it is not | Seedance 2.0 Fast |
| [Real estate walkthrough](prompts/recipe-real-estate.md) | One camera move, no text | Kling 3.0 |
| [SaaS demo, UI out of focus](prompts/recipe-saas-demo.md) | No interface text | Seedance 2.0 Fast |
| [Mobile game tap](prompts/recipe-mobile-game.md) | Physics chain, no UI text | Kling 3.0 |
| [DTC skincare macro](prompts/recipe-dtc-skincare.md) | Product set, label left out | Kling 3.0, product photo as the start frame |
| [Supplements, label in the edit](prompts/recipe-supplements.md) | Named set, no generated label | Kling 3.0 |
| [Fitness studio, one rep](prompts/recipe-fitness-studio.md) | Action beats, no logos | Seedance 2.0 Fast |
| [Restaurant pasta twirl](prompts/recipe-restaurant.md) | Food as a physics chain | Kling 3.0 |
| [Auto dealer, no price](prompts/recipe-auto-dealer.md) | One tracking move, no digits | Kling 3.0 |
| [Plumber under a sink](prompts/recipe-plumber.md) | UGC, no phone number | Seedance 2.0 Fast |
| [HVAC outdoor unit](prompts/recipe-hvac.md) | Face beats, brand plate turned away | Seedance 2.0 Fast |
| [Chiropractor, no outcome claim](prompts/recipe-chiropractor.md) | Two people, beats in order | Seedance 2.0 Fast |
| [Coffee pour](prompts/recipe-coffee-shop.md) | Pour as a chain of causes | Kling 3.0 |
| [Pet brand](prompts/recipe-pet-brand.md) | Person plus dog, no bag text | Seedance 2.0 Fast |
| [Online course, screen blurred](prompts/recipe-online-course.md) | Face beats, no title card | Seedance 2.0 Fast |
| [Jewelry macro](prompts/recipe-jewelry.md) | Named set, no engraving | Kling 3.0, product photo as the start frame |
| [Furniture in an empty room](prompts/recipe-furniture.md) | One dolly, no price tag | Kling 3.0 |
| [Hotel lobby, signage out of frame](prompts/recipe-hotel.md) | One walk, no logo | Kling 3.0 |
| [Fintech app, phone facing away](prompts/recipe-fintech-app.md) | No UI text | Seedance 2.0 Fast |

## Which model follows ad prompts best?

Short answer from these 7 prompts:

- Kling 3.0 followed product and physics prompts most faithfully. It won the product packshot (8.5) and the physics prompt (9).
- Seedance 2.0 Fast followed people prompts best. It won face realism (9), the UGC creator ad (8.7) and the rapper on orange (8.5).
- Veo 3.1 Fast made beautiful clips that sometimes ignored the brief. On the packshot it swapped in a spray-pump bottle.
- For motion graphics and logo intros, a text model writing the motion in code beat every video model.

Full table: [leaderboard.md](leaderboard.md).

## How to write the next AI video prompt for an ad

One rule per prompt, read off where the models broke.

1. **Never ask a video model for brand text** ([motion design](prompts/motion-design-brand-intro.md)). Spell the wordmark out and it still came back misspelled or soft. For logo intros and kinetic type, have a text model write the motion in code.
2. **Ask for the micro-expression beat by beat** ([faces](prompts/face-realism-close-up.md)). Looks down, lifts her eyes, blinks, smiles. Name the lens and the light. The winning take passed every face check because the prompt gave it a real performance to hit.
3. **Quote the label and name every element of the set** ([product ad](prompts/ecom-product-ad.md)). The models that kept 'NOIR' readable won. The ones that improvised a different bottle lost. For a real SKU, the product photo as the start frame beats any prompt.
4. **Say what the shot is not** ([UGC](prompts/ugc-creator-ad.md)). "Handheld, natural daylight, not cinematic" kept the takes looking like a phone, not a commercial. Ask for the label to stay readable, because two models mirrored or shrank it.
5. **Write physics as a chain of causes** ([physics](prompts/physics-and-action.md)). Knocks, falls, hits the floor, shatters, splashes outward. The winner played every link in order. The losers skipped one, so the glass floated or never broke.
6. **A trend is choreography, not a look** ([Storm](prompts/storm-crowd-dance.md)). The best take got the gym, the uniforms and the stoic lead. No model got the synchronised crowd. Clone a trend from a driving clip with motion transfer, not from text.
7. **A performance format lives on the audio** ([rapper on orange](prompts/rapper-on-orange.md)). Text alone gets the set and the outfit. Drive the take with the track so the mouth and the hands follow the verse.

## Use it as an agent skill

[`skills/ai-video-ad-prompt`](skills/ai-video-ad-prompt/SKILL.md) packs the model picks and the seven rules into an Agent Skill for Claude Code, Codex, Cursor, Gemini CLI and Copilot:

```bash
npx skills add sprites-ai/ai-video-ad-prompts
```

## What makes a good AI video prompt for an ad?

Write it like a shot note: format and framing, the subject, the setting and light, the action beat by beat, the camera move, and the finish. Quote any text that must appear. Say what the shot is not, for example "not cinematic" for UGC.

## Do the same prompts work across Kling, Seedance and Veo?

Yes. Every model here got each prompt unchanged. They read it differently. Kling followed product and physics instructions closely, Seedance rendered people best, and Veo took the most liberties with the brief.

## Can an AI video prompt put my logo or product label in the shot?

Not reliably from text. Video models misspelled the wordmark (one wrote 'SPRITS' for 'SPRITES') and dissolved or mirrored labels. Use the product photo as the start frame for packshots, and render logos and type in code.

## How these were tested

- Every model got the identical prompt for each ad brief. Nothing was reworded per model.
- Each clip is scored out of 10 for that brief.
- Not every model ran every prompt. Veo 3.1 Fast and MiniMax H3 Max ran 4 prompts, Wan 3.0 ran 5, and Kling 3.0, Seedance 2.0 Fast and Happy Horse ran all 7.
- Prompt 1 (motion design) is won by Claude Opus 5.5 writing the animation in code, not by a video model. Prompt 6 (Storm) had no usable take, so it does not count as a win for any model.
- Every score and note on the 7 tested prompts is copied from the [Creative Arena](https://www.sprites.ai/creative-arena), round 1 (September 2026).
- The 20 vertical recipes were written from those rules. They were not generated by the models and they were not scored.

## Recommended tool per job, from the results

| Job | Use |
|---|---|
| Motion design and logo intros | Claude Opus 5.5 writing the motion in code |
| Faces, portraits, talent | Seedance 2.0 |
| E-commerce product ads | Kling 3.0, with the product photo as the start frame |
| UGC creator ads | Seedance 2.0 Fast |
| Physics, action, food | Kling 3.0 |
| Viral trend clones | Motion transfer from a driving clip, not text-to-video |
| Performance and music clips | Seedance 2.0, with an audio reference |

## About

Run by [Sprites](https://www.sprites.ai) (sprites.ai), the AI video ads agent. [Director by Sprites](https://www.sprites.ai/director) turns a brief into a finished video ad.

## Links

- [Creative Arena: every model, clip and score](https://www.sprites.ai/creative-arena)
- [AI video prompt examples with all the clips](https://www.sprites.ai/creative-arena/prompts)
- [Kling 3.0 vs Veo 3.1 for ads](https://www.sprites.ai/creative-arena/kling-vs-veo)
- [Seedance vs Veo for ads](https://www.sprites.ai/creative-arena/seedance-vs-veo)
- [Kling 3.0 examples and prompts](https://www.sprites.ai/creative-arena/kling)
- [Seedance examples and prompts](https://www.sprites.ai/creative-arena/seedance)
- [Veo examples and prompts](https://www.sprites.ai/creative-arena/veo)
- [AI video for ads](https://www.sprites.ai/ai-video)
- [AI video ads](https://www.sprites.ai/ai-video-ads)
- [AI commercials](https://www.sprites.ai/ai-commercials)
- [Director by Sprites](https://www.sprites.ai/director)

## License

[CC BY 4.0](LICENSE). Credit "Sprites (sprites.ai)".

---

## Related guides from Sprites

- **Competitor ads:** [Best ad spy tools (2026), compared](https://www.sprites.ai/blog/facebook-ad-spy-tool) · [Ad spy](https://www.sprites.ai/ad-spy) · [Best Facebook ad spy tool](https://www.sprites.ai/best/best-facebook-ad-spy-tool) · [Sprites Ads Library](https://www.sprites.ai/ads-library)
- **ChatGPT ads:** [ChatGPT ads guide](https://www.sprites.ai/chatgpt-ads) · [ChatGPT Ads Manager setup](https://www.sprites.ai/chatgpt-ads-manager) · [ChatGPT ad formats and targeting](https://www.sprites.ai/blog/chatgpt-ad-formats-and-targeting) · [ChatGPT ads library](https://www.sprites.ai/chatgpt-ads-library) · [State of ChatGPT ads 2026](https://www.sprites.ai/research/state-of-chatgpt-ads-2026)
- **Read the terms before you connect your ad account:** [Pencil](https://www.sprites.ai/pencil-terms-review) · [Madgicx](https://www.sprites.ai/madgicx-terms-review) · [Ryze](https://www.sprites.ai/ryze-terms-review) · [AdCreative.ai](https://www.sprites.ai/adcreative-terms-review) · [Zeely](https://www.sprites.ai/zeely-terms-review) · [Omneky](https://www.sprites.ai/omneky-terms-review) · [WASK](https://www.sprites.ai/wask-terms-review)
