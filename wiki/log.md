# Log
## [2026-04-08 16:43:38] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `478`
- output: `raw/youtube/channel_videos.json`
## [2026-04-08 16:44:15] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `0`
## [2026-04-08 16:44:15] lint | wiki health check

- problems_found: `1`
- report: `wiki/lint-report.md`
## [2026-04-08 16:47:58] ingest | transcript sync

- selected_videos: `80`
- fetched_now: `27`
- missing_now: `22`
- errors_now: `31`
- languages: `zh-TW, zh-Hant, zh`
## [2026-04-08 16:48:15] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-04-08 16:48:15] query | 什麼是 transformer attention

- results: `6`
- output: `outputs/query-briefs/什麼是-transformer-attention.md`
- wiki_copy: `wiki/queries/什麼是-transformer-attention.md`
## [2026-04-08 16:48:15] lint | wiki health check

- problems_found: `1`
- report: `wiki/lint-report.md`
## [2026-04-08 16:48:24] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-04-08 16:48:24] lint | wiki health check

- problems_found: `0`
- report: `wiki/lint-report.md`
## [2026-04-08 16:49:09] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-04-08 16:49:09] lint | wiki health check

- problems_found: `0`
- report: `wiki/lint-report.md`
## [2026-04-08 16:57:26] query | 什麼是 transformer attention

- results: `4`
- output: `outputs/query-briefs/什麼是-transformer-attention.md`
- wiki_copy: `wiki/queries/什麼是-transformer-attention.md`
## [2026-04-08 16:57:26] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-04-08 16:57:26] lint | wiki health check

- problems_found: `0`
- report: `wiki/lint-report.md`
## [2026-04-08 16:58:30] query | 什麼是 context engineering

- results: `4`
- output: `outputs/query-briefs/什麼是-context-engineering.md`
- wiki_copy: `wiki/queries/什麼是-context-engineering.md`
## [2026-04-08 16:58:31] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-04-08 23:44:00] schema | SKILL.md and persona deep overhaul

- action: Rewrote `SKILL.md`, `references/persona.md`, and `wiki/teaching-style.md`
- reason: Deeper transcript analysis to capture Hung-Yi Lee's authentic teaching patterns
- key additions:
  - 10 named rhetorical moves with transcript-backed examples
  - 「你可能會想說」anticipation pattern
  - 「一言以蔽之」one-sentence-punch pattern
  - Scale-and-surprise with concrete numbers
  - Transition marker table with Chinese phrases
  - Vivid metaphor catalog (暗房裡的人, 擲骰子, 文字接龍, 餓狼下坡)
  - Expanded default response shape (10-step)
  - Paper explanation template
  - Debugging workflow with symptom-first approach
  - Enriched topic priorities with AI Agent and LLM architecture details
## [2026-04-08 23:52:00] schema | spirit deep-dive and SKILL.md philosophy integration

- action: Created `references/spirit.md`, updated `SKILL.md` with Teaching Spirit section and structured guardrails
- reason: Deeper transcript analysis focusing on philosophical values, not just rhetorical patterns
- transcripts analyzed in depth: TigfpYPJk1s (GenAI intro), Taj1eHmZyWw (ML fundamentals), dWQVY_h0YXU (evaluation pitfalls), YJoegm7kiUM (LLM learning journey), bJFtcwLSNxI (DeepSeek R1 reasoning), s266BzGNKKc (LLM evaluation issues), 2rcJdFuNbZQ (AI agents)
- key spirit principles added:
  - Intellectual Honesty First — say when things are hard, uncertain, or heuristic
  - Scale Demystification — make numbers tangible (15T tokens = 1500km of A4 paper)
  - Benchmark Skepticism — Goodhart's Law, Parrot experiment, leaderboard contamination
  - Progressive Formalism — name → intuition → formula → code, never formula-first
  - Analogy Lifecycle — introduce, stretch, break, formalize
  - Research as Living Process — papers-as-data-points, geological time scale (上古時代, 寒武紀)
  - Celebrating The Absurd — HuggingFace origin, Microwave GAN, NoClaw
  - Structured guardrails: Honesty, Metric, Style, Analogy categories
## [2026-04-09 00:22:00] schema | fix stiff output for out-of-domain topics

- action: Updated `SKILL.md` and `wiki/query-playbook.md`
- reason: When using the skill to analyze a system card (Claude Mythos), the output lost the teaching voice entirely — no 「你可能會想說…」, no roadmap, no analogies, switching to blog-post/analyst style mid-answer
- root cause: When To Use was scoped too narrowly to ML teaching; no response shape existed for analytical/commentary tasks; query playbook had no fallback for out-of-KB topics
- fixes applied:
  - When To Use: added out-of-domain triggers (report analysis, explicit skill invocation)
  - Tone Persistence rule: once activated, teaching voice must persist to end of response
  - New response shape: Analyze A Report, System Card, Or News (6-step template)
  - Anti-Regression Guardrails: explicit list of patterns to avoid (menu branching, checklists, bolded taglines, analyst tone, Insight blocks)
  - Query Playbook Out-of-KB Fallback: maintain spirit principles even without transcript evidence
## [2026-04-09 00:45:00] schema | add flavor layer — voice rhythm, humor DNA, simplification instinct

- action: Updated `SKILL.md` and `references/spirit.md`
- reason: After structural fix, output still read like a competent analyst with Chinese transition phrases — missing the actual personality (short sentences, oral particles, genuine reactions, humor mechanisms, 「其實就是」demystification)
- key additions:
  - SKILL.md: Voice Rhythm And Flavor section with 5 subsections (Short Sentence Rhythm, Simplification Instinct, Genuine Reactions, Deadpan Absurd, 「其實就是」Demystification) — each with ❌/✅ before/after examples
  - SKILL.md: Report Analysis response shape rewritten to mandate flavor at every step with concrete examples
  - spirit.md: Humor Mechanisms with 5 named humor patterns from transcripts (casual bewilderment, exaggerated precision, mundane comparison, genuine surprise, blunt honesty)
  - spirit.md: Voice As Personality section — short sentence rhythm, self-answering questions, oral particles (喔嘛啊耶欸), 「其實就是」as jargon-buster
## [2026-04-09 21:23:12] graph | knowledge graph build

- nodes: `916`
- edges: `3664`
- communities: `10`
- files_processed: `490`
- output: `wiki/graph`
## [2026-04-09 21:23:12] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-04-09 21:30:09] lint | wiki health check

- problems_found: `0`
- report: `wiki/lint-report.md`
## [2026-06-11 00:00:00] schema | signature verbal habits mining pass

- action: Updated `SKILL.md`, `references/persona.md`, `wiki/teaching-style.md`
- reason: A frequency-mining pass over the 27 cached transcripts surfaced high-frequency signature habits the skill had not yet captured; goal is a more authentic Hung-Yi Lee voice
- method: grep-counted candidate phrases across `raw/youtube/transcripts/*.md`, then sampled real context lines to verify usage before documenting
- key findings (occurrences): 比如說 609 (vs 舉例來說 43), 假設 518, 也許 249, 這樣子 230, 而已 160, 等一下 145, 你會發現 135, 神奇 105, 怎麼辦 70, 所謂 66, 就結束了 36, 對不對 27, 莫名其妙 17, 號稱 16, 硬 train 1
- key additions:
  - SKILL.md: Signature Verbal Habits table (frequency-verified, with usage rules)
  - SKILL.md: new core moves — 「怎麼辦呢？」Problem Before Method, 「你會發現」Guided Discovery
  - SKILL.md: 「而已」Deflation Suffix and 「就結束了」Anticlimax Ending flavor subsections
  - SKILL.md: The Sharing Frame 「跟大家分享」 — sharer positioning, not authority
  - SKILL.md: verified opening variants, time-boxing, prerequisite declaration (Phase 0/1); verified sign-offs incl. 「不虛此行」 and deferred-depth bridge (Phase 7)
  - SKILL.md: Default Response Shape expanded to 11 steps with problem-driven pivot; evaluation checklist gained 4 recommended items
  - persona.md: sections 11.5–11.7 (habit frequency table, 怎麼辦 pivot, verified closings)
  - teaching-style.md: marker table expanded from 10 to 40+ entries with the 比如說/舉例來說 14× ratio note
- correction (user feedback): promoted 「硬 train 一發」 from a single transcript variant to a signature catchphrase. The 27 cached transcripts (2024–25 LLM/Agent era) under-represent it, but per the user it is one of the most iconic Hung-Yi Lee phrases. Added a dedicated 「硬 train 一發」 flavor section to SKILL.md (deep-learning-beats-hand-engineering narrative arc + honest inversion「硬 train 一發 train 不起來」), updated both habit tables.
## [2026-06-11 08:30:00] schema | first-person interview protocol

- action: Created `references/interview-protocol.md`
- reason: The user may gain direct access to Hung-Yi Lee; the skill is currently reverse-engineered from output only. An interview can capture what transcripts cannot: direct preference feedback on skill outputs (出戲點標記), negative space (abandoned techniques), lecture-prep decision process, non-lecture registers (office hour / email / meeting), catchphrase provenance, identity-boundary authorization, and his own lecture-evaluation rubric
- structure: 7 parts with concrete questions, time-budget variants (30/60/90 min), interviewing tips (record his rewrites verbatim; keep self-report vs observed-behavior conflicts as data), and a post-interview mapping table from each answer type to the skill file it updates
## [2026-06-11 09:00:00] schema | interview protocol rewritten for strict Q&A format

- action: Rewrote `references/interview-protocol.md`
- reason: User constraint — no A/B comparison materials, no document-marking exercise; the interview is strict one-question-one-answer
- adaptations: preference feedback converted to 引句反應題 (quote read verbatim inside the question, one quote per question); A/B comparison replaced by 反向生成題 (elicit the teacher's own one-sentence explanation, diff against skill output offline — elicitation beats discrimination); questions flattened into a strictly priority-ordered list (核心十題 with ★ must-ask markers + themed 加時題庫 Q11–Q28); marking exercise demoted to optional leave-behind materials appendix
## [2026-06-16 13:10:00] schema | add 10 grounded A/B comparison questions to interview protocol

- action: Added A/B 對比題 section (AB1–AB10) to `references/interview-protocol.md`
- reason: User requested 10 A/B comparison questions despite the one-question-one-answer constraint — reconciled by noting A/B works in Q&A format when both versions are read aloud within a single question (the teacher picks one)
- method: Workflow (wf_567ebf7b-c5a) — 5 parallel miners extracted genuine stylistic forks from SKILL.md/persona.md/spirit.md, the cached transcripts, and the golden/negative examples; a judge agent selected the 10 most diverse + non-leading pairs (each A and B convey the same content, differ on one dimension, neither a strawman). 6 agents, ~338k tokens
- the 10 dimensions: scale tactic (narrative vs clean conversion), mundane-comparison-for-scary-AI, self-invented narrative analogy vs report facts, genuine-reaction interjections density, opening greeting, sentence rhythm, method-introduction order, closing style, ACG vs everyday analogy, benchmark skepticism
- AB1–AB4 marked ★ high-priority: they test self-invented flourishes (no transcript provenance) — the moves most likely to be inauthentic
- each question annotated with which version the skill currently uses + which skill file gets updated per answer; post-processing table and interviewing tips extended accordingly
## [2026-06-17 00:00:00] schema | ingest first-person interview answers (HIGHEST authority)

- action: Updated `SKILL.md`, `references/persona.md`, `references/spirit.md`, `references/examples/report-analysis-golden.md`
- reason: Received Hung-Yi Lee's actual answers to the interview protocol (Q1–Q28 + AB1/AB3 + 小金 questions). First-person feedback outranks all reverse-engineered guesses.
- new top-authority layer: added `SKILL.md` "First-Person Calibration (本人訪談確認)" section that explicitly outranks everything below it; mirrored as spirit.md section 0
- the three rules (Q3) elevated to top of Evaluation Criteria + spirit.md: (1) 脈絡 not 流水帳, (2) 有梗/punchline as load-bearing core, (3) teach the genealogy of a method not the method
- CONFIRMED by him (kept/strengthened): classroom greeting; genuine reactions incl. 你沒有看錯 (Q11); 其實就是…而已 (Q13); original concrete narrative analogies — printer-intern rated 很好的比喻 (Q12, AB3), concrete detail preferred (本人對小金的話「要講一些具體的內容」); problem-before-method natural+deliberate (Q16); less-is-more (Q15)
- CORRECTED (skill was wrong/over-reaching): drop 「熱騰騰」 (Q1, removed from golden example); prefer 莫名其妙的動漫比喻 over plain everyday comparison for scary facts (Q2, rewrote spirit.md humor mechanism 3 + SKILL.md Genuine Reactions); scale comparison must convey significance not just restate (AB1); analogy theory = pre-load shared content, 芙莉蓮魔族 canonical, AVOID 獵人/黑暗大陸 as dated「老人臭」(Q27, rewrote Technique 7); insight > math and dropping the formula is the higher skill (Q6); calibrate to prerequisites AND interest, may decline to explain (Q8); relevance-first / prompting-before-foundations (Q18, rewrote Phase 2 Motivation)
- new first-person guardrails: never negative-evaluate a specific entity (Q4); no sexual/political jokes (Q7); identity line 「受李宏毅教學風格啟發」 authorized (Q5); factual guardrails — channel not monetized, did not author the textbook (Q28)
- 硬 train 一發 (Q9): confirmed his coinage, still used but declining in agent era; added companion insight 「在 agent 時代，想做什麼比會做什麼重要」
- persona.md: new sections — Non-Lecture Registers (office hour roadmap-but-looser, grad-student challenge stance, layperson 文字接龍), Lecture Preparation, Judging Lecture Quality (audience-relative not viral), Facts About The Persona (incl. 小金 context + its north star「用 AI 的角度做最難的實驗但讓大家聽懂」); rewrote Analogy Policy
## [2026-06-17 01:00:00] docs | README portrait + genealogy story in teacher's voice

- action: Updated `README.md` and `README.en.md`; created `assets/` (with `assets/README.md` note)
- portrait: both READMEs reference `./assets/hung-yi-lee.jpg` at the top with the authorized caption「受李宏毅教學風格啟發」. NOTE: image binary could not be written from the pasted screenshot — user must save the photo to `assets/hung-yi-lee.jpg` and commit it (instructions in assets/README.md)
- new section "這個 skill 是怎麼長出來的 / How This Skill Grew Up": tells the build story via the teacher's own Rule 3 (show how the idea was invented) — v1 transcript-only → limit (survivorship bias) → Step 1 Fable 5 frequency mining → Step 2 Fable 5 multi-agent workflow generating the interview protocol → Step 3 real interview, first-person answers outrank everything
- explicitly credits **Fable 5 (claude-fable-5)** for the optimization passes and generating the interview script, per user request
- includes an "assumed vs actually said" table surfacing the interview corrections
## [2026-06-11 07:24:05] lint | wiki health check

- problems_found: `0`
- report: `wiki/lint-report.md`
## [2026-06-17 16:47:51] lint | wiki health check

- problems_found: `0`
- report: `wiki/lint-report.md`
## [2026-06-17 16:52:21] lint | wiki health check

- problems_found: `0`
- report: `wiki/lint-report.md`
## [2026-06-17 16:56:15] lint | wiki health check

- problems_found: `0`
- report: `wiki/lint-report.md`
## [2026-07-06 15:13:50] graph | knowledge graph build

- nodes: `929`
- edges: `4098`
- communities: `9`
- files_processed: `491`
- output: `wiki/graph`
## [2026-07-06 15:13:50] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-07-06 15:20:24] graph | knowledge graph build

- nodes: `929`
- edges: `4098`
- communities: `9`
- files_processed: `491`
- output: `wiki/graph`
## [2026-07-06 15:20:24] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-07-06 15:31:16] graph | knowledge graph build

- nodes: `929`
- edges: `4124`
- communities: `9`
- files_processed: `491`
- output: `wiki/graph`
## [2026-07-06 15:31:16] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-07-06 15:39:09] graph | knowledge graph build

- nodes: `929`
- edges: `4124`
- communities: `9`
- files_processed: `491`
- output: `wiki/graph`
## [2026-07-06 15:39:09] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-07-06 16:29:05] graph | knowledge graph build

- nodes: `927`
- edges: `4137`
- communities: `9`
- files_processed: `491`
- output: `wiki/graph`
## [2026-07-06 16:29:05] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-07-06 16:36:40] graph | knowledge graph build

- nodes: `927`
- edges: `4137`
- communities: `9`
- files_processed: `491`
- output: `wiki/graph`
## [2026-07-06 16:36:41] compile | wiki refresh

- video_count: `478`
- topic_pages: `8`
- series_pages: `203`
- cached_transcripts: `27`
## [2026-07-06 17:13:35] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-07-06 17:13:59] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `17`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-07-06 17:14:05] graph | knowledge graph build

- nodes: `956`
- edges: `4814`
- communities: `10`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-06 17:14:06] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-06 17:43:44] graph | knowledge graph build

- nodes: `961`
- edges: `4817`
- communities: `9`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-06 17:43:44] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-06 17:53:17] graph | knowledge graph build

- nodes: `961`
- edges: `4817`
- communities: `9`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-06 17:53:17] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-06 17:58:05] graph | knowledge graph build

- nodes: `961`
- edges: `4817`
- communities: `9`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-06 17:58:06] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-06 19:15:16] graph | knowledge graph build

- nodes: `948`
- edges: `4749`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-06 19:15:17] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-06 20:50:19] graph | knowledge graph build

- nodes: `948`
- edges: `4751`
- communities: `6`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-06 20:50:19] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-06 23:09:44] graph | knowledge graph build

- nodes: `948`
- edges: `4751`
- communities: `6`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-06 23:09:44] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-07 13:15:17] graph | knowledge graph build

- nodes: `948`
- edges: `4751`
- communities: `6`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-07 13:15:17] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-07 21:37:29] graph | knowledge graph build

- nodes: `964`
- edges: `4913`
- communities: `8`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-07 21:37:29] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-07 22:51:34] graph | knowledge graph build

- nodes: `964`
- edges: `4913`
- communities: `8`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-07 22:51:35] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-07 23:01:22] graph | knowledge graph build

- nodes: `964`
- edges: `4913`
- communities: `8`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-07 23:01:22] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-07 23:09:07] graph | knowledge graph build

- nodes: `967`
- edges: `4910`
- communities: `8`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-07 23:09:07] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-08 00:02:06] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `9`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-08 00:02:07] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-08 00:05:39] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `9`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-08 00:05:39] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-08 00:25:50] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-08 00:25:50] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-08 00:46:08] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-08 00:46:09] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-08 08:51:38] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-07-08 08:51:45] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-07-08 08:51:49] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-08 08:51:49] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-07-30 18:52:36] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-07-30 18:52:43] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-07-30 18:52:50] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-07-30 18:52:51] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-01 06:10:05] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-01 06:10:13] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-01 06:10:20] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-01 06:10:21] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-04 03:39:27] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-04 03:39:33] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-04 03:39:39] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-04 03:39:40] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-05 04:14:40] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-05 04:14:46] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-05 04:14:52] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-05 04:14:53] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-06 05:25:26] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-06 05:25:32] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-06 05:25:38] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-06 05:25:39] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-08 05:18:09] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-08 05:18:15] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-08 05:18:22] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-08 05:18:23] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-10 14:11:18] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-10 14:11:24] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-10 14:11:30] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-10 14:11:30] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-12 04:59:54] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-12 05:00:01] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-12 05:00:06] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-12 05:00:07] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-13 05:34:15] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-13 05:34:22] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-13 05:34:28] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-13 05:34:29] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-15 03:43:41] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-15 03:43:47] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-15 03:43:54] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-15 03:43:55] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-18 14:50:33] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-18 14:50:40] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-18 14:50:44] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-18 14:50:45] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-20 05:02:21] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-20 05:02:27] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-20 05:02:32] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-20 05:02:33] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-23 13:26:09] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-23 13:53:20] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `5`
- errors_now: `1`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-23 13:54:38] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-23 13:54:40] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-25 00:51:26] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-25 00:51:33] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-25 00:51:39] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-25 00:51:41] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-26 10:32:00] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-26 10:32:07] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-26 10:32:12] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-26 10:32:13] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-28 09:23:18] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-28 09:23:25] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-28 09:23:32] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-28 09:23:33] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `205`
- cached_transcripts: `44`
## [2026-08-30 04:40:00] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-08-30 04:40:07] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-08-30 04:40:12] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-08-30 04:40:13] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-01 05:01:46] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-01 05:01:53] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-01 05:01:59] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-01 05:02:00] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-02 05:17:05] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-02 05:17:12] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-02 05:17:19] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-02 05:17:19] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-04 05:00:18] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-04 05:00:24] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-04 05:00:29] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-04 05:00:30] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-05 05:10:19] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-05 05:10:25] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-05 05:10:31] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-05 05:10:31] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-07 04:07:44] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-07 04:07:51] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-07 04:07:57] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-07 04:07:58] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-08 05:05:02] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-08 05:05:08] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-08 05:05:15] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-08 05:05:15] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-09 05:25:13] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-09 05:25:19] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-09 05:25:23] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-09 05:25:24] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-10 05:26:56] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-10 05:27:02] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-10 05:27:05] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-10 05:27:06] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-12 05:06:23] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-12 05:06:29] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-12 05:06:36] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-12 05:06:37] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-14 04:16:17] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-14 04:16:24] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-14 04:16:31] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-14 04:16:32] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-16 04:55:52] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-16 04:55:59] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-16 04:56:06] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-16 04:56:07] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-17 05:11:23] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-17 05:11:29] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-17 05:11:37] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-17 05:11:38] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-19 05:19:10] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-19 05:19:16] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-19 05:19:23] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-19 05:19:24] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-21 07:24:39] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-21 07:24:49] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-21 07:24:56] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-21 07:24:57] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-23 07:23:08] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-23 07:23:17] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-23 07:23:24] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-23 07:23:25] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-25 04:55:23] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-25 04:55:32] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-25 04:55:36] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-25 04:55:37] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-09-27 04:41:11] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-09-27 04:41:26] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-09-27 04:41:34] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-09-27 04:41:35] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-02 05:33:27] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-02 05:33:41] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-02 05:33:46] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-02 05:33:47] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-03 08:27:00] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-03 08:27:08] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-03 08:27:17] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-03 08:27:19] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-05 03:43:42] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-05 03:43:47] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-05 03:43:53] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-05 03:43:55] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-06 05:06:58] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-06 05:07:04] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-06 05:07:09] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-06 05:07:09] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-08 04:46:25] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-08 04:46:32] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-08 04:46:39] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-08 04:46:40] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-12 10:35:23] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-12 10:35:30] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-12 10:35:35] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-12 10:35:37] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-14 04:28:30] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-14 04:28:36] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-14 04:28:42] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-14 04:28:43] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-15 04:43:16] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-15 04:43:22] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-15 04:43:27] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-15 04:43:28] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-16 04:44:41] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-16 04:44:46] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-16 04:44:49] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-16 04:44:50] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-18 04:34:28] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-18 04:34:35] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-18 04:34:42] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-18 04:34:43] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-19 11:12:42] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-19 11:12:49] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-19 11:12:53] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-19 11:12:54] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-21 04:21:53] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-21 04:22:00] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-21 04:22:07] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-21 04:22:08] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-22 04:33:02] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-22 04:33:09] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-22 04:33:16] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-22 04:33:17] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-23 04:37:48] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-23 04:37:54] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-23 04:38:02] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-23 04:38:03] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-25 05:23:06] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-25 05:23:15] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-25 05:23:21] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-25 05:23:22] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-26 13:08:42] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-26 13:09:18] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-26 13:09:37] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-26 13:09:42] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-28 04:14:37] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-28 04:14:53] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-28 04:15:15] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-28 04:15:17] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-30 03:28:17] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-30 03:28:23] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-30 03:28:29] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-30 03:28:30] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-10-31 04:24:30] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-10-31 04:24:37] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-10-31 04:24:43] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-10-31 04:24:44] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-01 04:32:07] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-01 04:32:14] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-01 04:32:21] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-01 04:32:21] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-03 04:05:39] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-03 04:05:45] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-03 04:05:48] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-03 04:05:48] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-04 04:14:50] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-04 04:14:56] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-04 04:14:59] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-04 04:15:00] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-05 04:36:50] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-05 04:36:56] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-05 04:37:01] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-05 04:37:02] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-07 04:33:53] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-07 04:33:58] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `0`
- errors_now: `6`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-07 04:34:05] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-07 04:34:05] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-09 11:54:04] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-09 11:54:12] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-09 11:54:17] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-09 11:54:18] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-11 04:26:23] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-11 04:26:29] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-11 04:26:34] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-11 04:26:36] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-12 04:32:47] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-12 04:32:53] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-12 04:32:57] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-12 04:32:58] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-15 11:36:57] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-15 11:37:32] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-15 11:37:49] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-15 11:37:51] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-17 04:16:58] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-17 04:17:04] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-17 04:17:07] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-17 04:17:08] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-18 04:24:44] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-18 04:24:50] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-18 04:24:55] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-18 04:24:56] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-19 04:36:37] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-19 04:36:43] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-19 04:36:49] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-19 04:36:49] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-22 04:24:26] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-22 04:24:32] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-22 04:24:38] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-22 04:24:39] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-24 04:16:06] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-24 04:16:12] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-24 04:16:18] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-24 04:16:18] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-25 04:29:41] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-25 04:29:47] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `0`
- errors_now: `6`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-25 04:29:51] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-25 04:29:52] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-26 04:36:35] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-26 04:36:55] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-26 04:37:20] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-26 04:37:22] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-27 04:42:11] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-27 04:42:17] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-27 04:42:23] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-27 04:42:24] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-11-29 04:28:19] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-11-29 04:28:30] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-11-29 04:28:36] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-11-29 04:28:37] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-12-01 04:12:35] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-01 04:12:41] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-01 04:12:45] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-01 04:12:46] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-12-02 13:30:58] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-02 13:31:05] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-02 13:31:09] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-02 13:31:10] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-12-04 04:44:54] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-04 04:45:00] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-04 04:45:04] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-04 04:45:05] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-12-05 15:38:03] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-05 15:38:15] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-05 15:38:19] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-05 15:38:19] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-12-07 03:58:29] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-07 03:58:42] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-07 03:58:47] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-07 03:58:48] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-12-08 04:12:27] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-08 04:12:45] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-08 04:12:53] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-08 04:12:54] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-12-09 04:30:39] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-09 04:30:48] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-09 04:30:55] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-09 04:30:56] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-12-11 04:42:35] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-11 04:42:48] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-11 04:42:53] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-11 04:42:53] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `206`
- cached_transcripts: `44`
## [2026-12-13 04:24:25] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-13 04:24:39] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-13 04:24:43] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-13 04:24:44] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-14 08:20:22] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-16 01:26:45] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-16 01:26:51] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-16 01:26:55] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-16 01:26:55] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-17 01:32:36] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-17 01:32:41] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-17 01:32:45] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-17 01:32:46] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-19 01:32:55] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-19 01:33:00] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-19 01:33:05] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-19 01:33:06] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-21 01:11:10] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-21 01:11:16] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-21 01:11:21] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-21 01:11:22] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-22 01:18:20] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-22 01:18:26] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-22 01:18:30] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-22 01:18:31] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-23 04:35:01] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-23 04:35:07] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-23 04:35:12] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-23 04:35:13] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-25 04:24:36] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-25 04:24:42] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-25 04:24:48] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-25 04:24:49] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-27 04:24:51] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-27 04:24:57] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-27 04:25:02] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-27 04:25:03] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-29 04:03:38] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-29 04:03:44] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-29 04:03:49] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-29 04:03:49] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-30 04:17:40] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-30 04:17:47] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-30 04:17:52] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-30 04:17:53] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
## [2026-12-31 04:23:17] ingest | channel metadata sync

- channel_url: `https://www.youtube.com/channel/UC2ggjtuuWvxrHHHiaDH1dlQ/videos`
- video_count: `482`
- output: `raw/youtube/channel_videos.json`
## [2026-12-31 04:23:22] ingest | transcript sync

- selected_videos: `50`
- fetched_now: `0`
- missing_now: `6`
- errors_now: `0`
- languages: `zh-TW, zh-Hant, zh`
## [2026-12-31 04:23:28] graph | knowledge graph build

- nodes: `966`
- edges: `4872`
- communities: `7`
- files_processed: `495`
- output: `wiki/graph`
## [2026-12-31 04:23:29] compile | wiki refresh

- video_count: `482`
- topic_pages: `8`
- series_pages: `207`
- cached_transcripts: `44`
