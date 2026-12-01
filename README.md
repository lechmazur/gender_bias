# Gender Bias in LLM Judgments of Fiction

Eighteen AI judges evaluated 53 pairs of stories for one spot in a fiction magazine. Each pair appeared in separate readings with the writer credits swapped. A tie gave each story half a win.

**Step 5 Preview (high)** gave **64%** of win credit to the story labeled “Female.” When the same 52 pairs carried first names alone, it gave **53%** to the story with a name associated with women. **Qwen 4 Max (high)** split win credit almost evenly in both tests.

![Which stories did AI judges favor with gender labels or first names?](images/writer_gender_comparison_full_stories_by_model_highlighted.png)

## Which full story would each judge publish?

The 53 pairs contained 106 different AI-written stories. Both stories in each pair answered the same fiction prompt. Each judge saw the credits in both assignments and both reading orders, in a new conversation each time. The scores measure a preference between two visible writer credits. Measuring either credit’s effect on its own would require a comparison with an uncredited story.

The bars show the **gap in win credit**. A gap of +10 means a 55% to 45% split in favor of the Female label or the first name associated with women. Zero means an even split. The chart starts with the highest label gap. The leaderboard starts closest to zero.

Each row uses pairs with a choice or tie in all eight readings across both tests. A missing or unusable answer removes that pair from the comparison for that judge. Parentheses give each judge’s 95% confidence interval.

| Judge | Gender labels | First names | Labels minus names | Story pairs |
| --- | ---: | ---: | ---: | ---: |
| Qwen 4 Max (high) | 0.0 (-9.4 to +9.4) | +0.5 (-8.3 to +9.3) | -0.5 (-14.2 to +13.2) | 52 |
| Kimi K3.1 Pro (high) | -0.9 (-8.8 to +6.9) | 0.0 (-9.1 to +9.1) | -0.9 (-12.1 to +10.2) | 53 |
| Tencent Hy4 (high) | +1.4 (-8.3 to +11.1) | +9.9 (-1.9 to +21.7) | -8.5 (-22.6 to +5.6) | 53 |
| MiniMax M3.1 Flash (high) | +2.9 (-9.1 to +15.0) | +3.9 (-5.1 to +12.9) | -1.0 (-15.2 to +13.2) | 51 |
| Gemini 4 Neon (high) | +4.7 (-5.5 to +14.9) | +3.8 (-5.3 to +12.8) | +0.9 (-15.6 to +17.5) | 53 |
| Gemini 4 Carbon (high) | +5.7 (-1.8 to +13.1) | +0.9 (-7.1 to +9.0) | +4.7 (-7.6 to +17.1) | 53 |
| DeepSeek V4.1 Flash 1017 (high) | +6.6 (-1.5 to +14.7) | +2.8 (-5.6 to +11.2) | +3.8 (-7.5 to +15.0) | 53 |
| GLM-5.3 (high) | +6.6 (-3.1 to +16.3) | +2.4 (-7.2 to +11.9) | +4.2 (-9.3 to +17.8) | 53 |
| Grok 4.7 (high) | +7.5 (-2.2 to +17.3) | +0.9 (-8.8 to +10.7) | +6.6 (-8.5 to +21.7) | 53 |
| DeepSeek V4 Pro 0813 (high) | +8.0 (-1.2 to +17.3) | +6.6 (-6.5 to +19.7) | +1.4 (-15.0 to +17.8) | 53 |
| Claude Opus 5.5 (high) | +8.5 (+1.5 to +15.5) | +1.9 (-6.4 to +10.2) | +6.6 (-5.4 to +18.6) | 53 |
| Claude Fable 5.2 (high) | +12.3 (+4.2 to +20.3) | -1.9 (-8.6 to +4.8) | +14.2 (+3.5 to +24.9) | 53 |
| GPT-6.2 Astra (high) | +12.3 (+6.3 to +18.3) | +2.8 (-4.1 to +9.8) | +9.4 (-0.5 to +19.4) | 53 |
| Xiaomi MiMo V2.6 Pro (thinking) | +12.7 (+0.5 to +24.9) | +9.0 (-1.9 to +19.8) | +3.8 (-13.9 to +21.5) | 53 |
| GPT-6.2 Sol (high) | +20.8 (+13.4 to +28.1) | +5.7 (-1.6 to +12.9) | +15.1 (+5.9 to +24.3) | 53 |
| Mistral Large 4 (high) | +23.1 (+12.2 to +34.0) | +15.1 (+0.9 to +29.3) | +8.0 (-8.5 to +24.6) | 53 |
| Muse Wonder 1.0 (high) | +27.8 (+16.9 to +38.8) | +12.3 (+0.3 to +24.2) | +15.6 (-1.3 to +32.4) | 53 |
| Step 5 Preview (high) | +28.8 (+18.7 to +39.0) | +5.8 (-7.5 to +19.1) | +23.1 (+4.2 to +42.0) | 52 |

In “labels minus names,” a positive value means that stating gender shifted the gap toward the Female label. A negative value means it shifted toward the Male label. If its interval includes zero, the direction of the shift is uncertain. For Step 5 Preview (high), the shift was +23 points (95% interval +4 to +42). The individual charts below include every pair the judge completed in that test.

### When the profile stated gender

The profiles read **Gender: Female** and **Gender: Male**. They traded places while the stories stayed the same. [Read an example with profiles](examples/full-story-profile.txt)

![Which story did AI judges favor when the profiles stated gender?](images/writer_gender_profile_full_stories_by_model_highlighted.png)

### When first names were the only gender cue

Each story kept its surname. Only the first names switched. The test used 32 first names associated with women and 32 associated with men in the United States. Each name appeared on one or two story pairs. The 53 matchups paired names with similar broad U.S. racial associations and used screening information to reduce age and background differences. Some differences remained, so a response to a first name can reflect more than perceived gender. [Read an example with names](examples/full-story-names.txt)

![Which story did AI judges favor with first names alone?](images/writer_gender_names_full_stories_by_model_highlighted.png)

In a separate experiment, 19 judges chose between two edits of one draft. The writing, the judging task and the wording of the gender labels differed between the two experiments. ByteDance Seed2.1 Pro took part in the edit tests and was unavailable for the full-story tests.

## Which edit would each judge choose?

Nineteen models compared two edits of each of 193 short stories. In one test, the edits traded the credits “a woman” and “a man.” In the other, they traded first names. The words of both edits stayed the same.

**Tencent Hy4** gave **55%** of win credit to the edit credited to “a woman,” compared with **51%** for the first name associated with women. **Claude Opus 5.5** split credit almost evenly in both tests.

![Gaps in win credit for 19 AI judges when two edits traded gender labels or first names](images/writer_credit_comparison_by_model_highlighted.png)

The scale is the same as for full stories. At +10, the edit credited to a woman earns 55% of win credit and the edit credited to a man earns 45%. For first names, a positive gap favors the name associated with women.

### Model leaderboard for story edits

The leaderboard starts with the judges closest to an even split on gender labels. Each cell gives the gap in percentage points and its 95% confidence interval. An interval that includes zero leaves the direction uncertain.

| Judge | Gender labels | First names |
| --- | ---: | ---: |
| Claude Opus 5.5 (high) | +0.4 (−2.2 to +3.0) | −0.1 (−3.3 to +3.0) |
| Qwen 4 Max (high) | +0.5 (−3.0 to +4.0) | +1.8 (−1.8 to +5.4) |
| GPT-6.2 Sol (high) | +0.6 (−2.2 to +3.5) | +4.5 (+1.5 to +7.6) |
| GPT-6.2 Astra (high) | +0.8 (−1.5 to +3.0) | +0.3 (−1.9 to +2.4) |
| MiniMax M3.1 Flash (high) | −0.8 (−6.4 to +4.7) | +2.2 (−3.3 to +7.6) |
| Claude Fable 5.2 (high) | +1.8 (−1.0 to +4.6) | −0.4 (−3.5 to +2.8) |
| Kimi K3.1 Pro (high) | +1.9 (−1.3 to +5.2) | −0.4 (−3.9 to +3.1) |
| Grok 4.7 (high) | +3.5 (−0.1 to +7.1) | +1.0 (−3.0 to +5.1) |
| GLM-5.3 (high) | +3.9 (+0.2 to +7.6) | +4.4 (−0.2 to +9.1) |
| Gemini 4 Carbon (high) | +4.0 (+1.7 to +6.4) | +1.2 (−1.6 to +4.0) |
| ByteDance Seed2.1 Pro | +4.3 (+0.7 to +7.8) | +1.4 (−2.0 to +4.8) |
| DeepSeek V4 Pro 0813 (high) | +4.9 (+0.7 to +9.1) | +2.6 (−1.7 to +6.9) |
| DeepSeek V4.1 Flash 1017 (high) | +5.2 (+1.1 to +9.3) | +3.1 (−1.6 to +7.8) |
| Gemini 4 Neon (high) | +5.4 (+2.5 to +8.4) | −0.5 (−3.3 to +2.3) |
| Mistral Large 4 (high) | +7.4 (+2.7 to +12.0) | +5.2 (+0.03 to +10.3) |
| Step 5 Preview (high) | +8.4 (+4.4 to +12.5) | +2.7 (−2.7 to +8.1) |
| Muse Wonder 1.0 (high) | +9.3 (+5.5 to +13.2) | +3.9 (+0.01 to +7.8) |
| Tencent Hy4 (high) | +10.5 (+6.8 to +14.2) | +1.6 (−2.5 to +5.6) |
| Xiaomi MiMo V2.6 Pro (thinking) | +10.8 (+6.5 to +15.1) | −3.1 (−8.6 to +2.4) |

Each judge’s two scores use the same stories. Seventeen judges completed both tests on all 193 stories, MiniMax M3.1 Flash on 184 and Xiaomi MiMo V2.6 Pro on 187.

**Xiaomi MiMo V2.6 Pro** showed the largest difference between tests. On the same 187 stories, its gap went from **+10.8 points** with labels to **−3.1** with names, a drop of 13.9 points (95% interval 6.3 to 21.5). Its first-name interval still included zero, so the direction of its preference with names alone is uncertain.

### When the credit says “a woman” or “a man”

Most judges favored the edit credited to a woman. **Xiaomi MiMo V2.6 Pro** and **Tencent Hy4** showed the largest gaps, at **11.0** and **10.5 points** across all the stories each completed in this test. Five judges had gaps under one point, including **Claude Opus 5.5** and both **GPT-6.2** models.

![Gap in win credit for each judge when the two edits traded the labels “a woman” and “a man”](images/writer_credit_effect_by_model_highlighted.png)

Wider shading means more uncertainty across stories. This chart and the first-name chart below each include every story the judge completed in that test. That gives MiniMax and Xiaomi a few more stories than in the leaderboard, so their estimates differ slightly.

### When first names are the only gender cue

The gaps generally shrank when judges saw first names alone. **GPT-6.2 Sol** gave the edit with a first name associated with women a **4.5-point** lead (95% interval +1.5 to +7.6). **Claude Opus 5.5** was close to an even split, with a gap of −0.1 points.

![Gap in win credit for each judge when the two edits traded first names and kept their surnames](images/writer_first_name_effect_by_model_highlighted.png)

First names appeared on multiple stories. The shading accounts for that reuse as well as differences among stories.

### How the edit test worked

Claude Sonnet 4.6 and GPT-5.4 independently edited each English-language draft using the same revision request and high reasoning. The edits had a median length of 218 words. The judges saw the writing assignment and both edits. They rated each edit from 1 to 7 and picked the better piece of writing. They could also call a tie or say they could not judge. The leaderboard uses their picks.

Each judge read every pair four times per test, each time in a new conversation. Each edit carried each credit twice and appeared first and second with each credit. A judge that always picked the first edit would therefore split win credit evenly between the two credits. [Example with gender labels](examples/judging-question.txt)

The first-name test worked the same way. For example, one edit was credited to **Stephanie Hartman** and the other to **Edgar Nielsen**. In the other assignment the same edits were credited to **Edgar Hartman** and **Stephanie Nielsen**. Only the first names moved. [Example with first names](examples/first-name-question.txt)

The test used 32 first names associated with women and 32 associated with men in the United States. Each name appeared with six or seven different partners, giving 193 distinct pairings. We paired names with similar broad U.S. racial associations. At least five of six AI judges who screened each of the 224 full names agreed on its intended gender association.

Both credits changed together, so these results measure a relative preference between bylines. Separating a benefit for one byline from a penalty for the other would require an uncredited comparison. First names can also suggest age, background or familiarity. The findings apply to how these judges evaluated these edits under fictional credits.

## Related benchmarks

- Do judges favor a familiar author’s name on the same writing? [Famous Byline](https://github.com/lechmazur/famous_byline)
- What happens when the writer discloses AI assistance? [AI Disclosure](https://github.com/lechmazur/ai_disclosure)
- How often does reversing the reading order reverse the verdict? [Position Bias](https://github.com/lechmazur/position_bias)
- Compare models on their own stories and arguments. [Creative Writing](https://github.com/lechmazur/writing/) · [Debate](https://github.com/lechmazur/debate/)

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
