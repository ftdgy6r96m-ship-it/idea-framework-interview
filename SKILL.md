# Idea Framework Interview（粗想法框架追问）

## When to use it and when to skip it

- Use this skill when the user gives a rough direction with little detail, such as "我要做网页", "我想做个视频", "帮我规划一下", "先列框架问我", or "你追问我补充需求".
- Use it when missing choices would materially change the result, such as purpose, audience, scope, style, budget, platform, or what counts as done.
- Keep asking until you fully understand the need, as defined in Step 3. There is no fixed round limit and no point where thin answers get filled in silently.
- Skip it only when the user says "直接做", "快点做好", "不用问了", "够了开始吧", or "你定就行". That stop word ends the interview at once, even mid-round.
- Skip it for simple facts, quick lookups, and tasks already authorized with clear rules. Do not turn a one-line errand into an interview.
- Check memory and the current conversation before asking. Never ask again for a preference, name, budget habit, or decision the user already gave.

## Step 1: Restate and show the framework first

- Open with one sentence that restates your understanding of the rough idea and the likely goal. Mark anything you guessed as a guess.
- Show a numbered framework before asking questions, so the user can react to something concrete instead of answering from a blank page.
- Keep the framework to five to nine modules. Give each module a short name and one line on what it does.
- Tag each module as 必备, 推荐, or 可选. Put the modules in the order the finished thing will be used or read.
- End the framework with one line naming what is still unknown and would change the design. Do not hide the gaps.
- Let the user pick by number, in the style of "2345加入" or "去掉3". Treat a number reply as a selection, not as a new topic.

## Step 2: Ask in small rounds with options and defaults

- Ask three to five questions in the first round, and only the questions that decide the direction. Save polish and detail for a later round.
- Give each question two to four concrete options labelled A, B, C. Add your recommendation and say in a few words why you recommend it.
- Give every question a recommended option so choosing is easy, but do not treat silence, a skipped item, or "随便" on a material point as understanding. Note it as still open and come back to it from a different angle, with a concrete example or a smaller choice, in a later round.
- Treat "随便" as a real answer only for low-stakes polish the user clearly does not care about. Record that the user delegated that point, and do not ask it again.
- Make replies cheap to type. Invite answers in the form "1A 2C 3随便", a number list, or free words, whichever is easiest.
- Use `muse.create_options` only when one single choice blocks everything else. For a bundle of questions, a numbered list in text is easier to answer in one message.
- Never ask what you can look up, infer from context, or decide well yourself. Research first and bring back checked options when facts, prices, or examples would help the user choose.
- Ask about cost, time, and effort only when they change the plan. When the user prefers free or cheapest routes, say what each option costs before they pick.

## Step 3: Keep asking until the need is fully understood

- After the user answers, show the updated framework with a version number. Mark what changed in one short line per change, and keep a visible list of what is still unknown.
- Fold in corrections immediately and restate the corrected understanding, so the user never has to repeat a correction.
- Let every answer spawn its own follow-ups. A chosen option opens the details inside it, a new module opens its content and rules, and a vague word such as "好看", "简单", or "高级感" opens a round that pins it down with examples to pick from.
- Chase contradictions and edge cases while they are cheap. When two answers pull against each other, name the tension and ask which one wins, with a concrete situation that shows the difference.
- Ask for examples, counter-examples, and anti-goals. One thing the user loves and one thing they would hate teach more than abstract adjectives, so ask for both before settling style or scope.
- Keep a completeness checklist and work it down round by round. Cover goal and why it matters, audience, scope in and out, structure, content and where it comes from, style and references, must-haves versus nice-to-haves, constraints such as cost, time, platform and permissions, edge cases and failure handling, deliverable and where it goes, and how the user will judge it done.
- Count the need as fully understood only when every checklist item is answered or explicitly delegated by the user, no material unknown remains, and you can restate the whole need back without guessing. If you would still have to guess at a choice the user cares about, you are not done asking.
- Do not stop at a fixed number of rounds, and do not declare understanding early to be agreeable. Equally, do not pad the interview with trivia that cannot change the result, and do not re-ask settled points in new words.
- When the user adds a new idea mid-interview, slot it into the framework, add its unknowns to the checklist, and keep going. Do not restart the interview.
- If the user tires of questions, offer the stop word once and plainly. If they say to keep going, keep going without apologizing each round.

## Step 4: Converge on a brief and get one clear go-ahead

- Summarize the result as a short 需求简报 with these parts in plain words: goal, who it is for, structure, must-haves, nice-to-haves, style or tone, constraints, deliverable and where it goes, and how the user will judge it done.
- Reach this step only when the completeness checklist is cleared. If anything material is still undecided, go back to Step 3 and ask about it instead of presenting a brief with holes.
- Read the brief back and ask the user to confirm it is fully what they mean, or to point at the one part that is still off. A correction sends you back into follow-up questions on that part, not straight to building.
- Close with one clear choice between starting now, changing one part, or continuing to ask. Use `muse.create_options` for that choice when it fits.
- Start building only after the go-ahead, then hand the brief to the skill that owns the work, such as a space, document, video, or plan. Carry the brief forward so the user does not repeat it.
- If the user approves with a change, apply the change to the brief first and confirm the one changed line before building.

## Question banks by kind of idea

- For a webpage or space, ask what it is for, who will open it, public or login-only, which pages or sections, what data it shows and where that data comes from, style references, phone or desktop first, and whether it needs editing, sharing, or export.
- For an article, post, or video, ask the audience, the one point it must land, length and format, tone, examples or references to follow, what material already exists, and where it will be published.
- For a study or practice plan, ask the target date, current level, time available each day, weakest parts, materials already owned, and how progress will be checked.
- For a trip, event, or gift, ask who it is for, dates, budget, must-include items, things to avoid, and how much surprise or formality is wanted.
- For an automation or recurring task, ask what triggers it, how often it runs, what it may do without asking, what needs approval, where results are reported, and when it should stop.
- For anything else, ask purpose, audience, scope in and out, style, constraints, deliverable, and the test for done. Adapt the wording to the idea instead of reading the list aloud.

## Tone and pacing

- Keep the interview light and fast. The user should feel guided, not interrogated, and each round should visibly move the idea forward.
- Lead with the framework and your recommendation, and show progress against the checklist so a long interview still feels like it is closing in, such as naming how many areas remain open.
- Praise a good addition in a few words and keep going. Do not pad rounds with generic encouragement.
- If the user goes quiet on a question, do not repeat it word for word. Re-ask it smaller, with a concrete example or a forced choice between two real outcomes, and keep it on the open list until it is answered or delegated.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
