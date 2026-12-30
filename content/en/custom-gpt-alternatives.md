---
title: "Custom GPTs and Gemini Gems Are Retiring: What to Use Instead"
description: "Custom GPTs and Gemini Gems are being retired. Here's what replaces them in ChatGPT, Gemini and Claude, and how to rebuild your custom assistant in 10 minutes."
date: 2026-12-31
key: custom-gpt-alternatives
tags: [chatgpt, gemini, claude, productivity, custom-assistant, beginner]
cover: /images/custom-gpt-alternatives.svg
coverAlt: "A stack of instruction cards and files moving into a new folder labeled with a gear"
---

If you relied on a custom GPT or a Gemini Gem, such as a "recipe helper" that knows your diet or a "cover letter writer" that knows your resume, you have probably seen a notice that it's going away. Both OpenAI and Google are retiring these features and moving to new ones. The good news: what made your assistant useful (its instructions and its files) moves over easily, and you can rebuild it in about 10 minutes.

> **Quick answer (as of December 2026):**
> - **ChatGPT:** Custom GPTs are being retired; OpenAI lists **December 11, 2026** as the standard retirement date, and personal accounts (Free, Go, Plus, Pro) can no longer create new GPTs. For personal use, the closest replacement is a **ChatGPT Project** with its own instructions and files. In work and school workspaces, OpenAI's official replacement is **plugins and skills**.
> - **Gemini:** On personal Google accounts (18+), Gems became read-only on **November 17, 2026** and are removed on **December 17, 2026**. They move automatically to **skills**, which you find under **Customize > Skills**.
> - **Claude:** Nothing is being retired. **Projects** (up to 5 on the free plan) and **skills** (available on all plans, including Free) do the same job.
> - **Before anything disappears:** copy your old instructions into a document and download your knowledge files.

## What's changing, side by side

| | What's retiring | What replaces it | Who it applies to |
|---|---|---|---|
| **ChatGPT** | Custom GPTs (creating, and eventually running them) | Plugins with skills (official path); Projects (closest option for personal accounts) | All plans; timing for personal accounts appears in an in-app notice |
| **Gemini** | Gems, plus Opal and Gems by Google Labs | Skills (automatic migration) | Personal accounts 18+ now; Workspace business accounts in March 2027, education accounts in June 2027 |
| **Claude** | Nothing | Projects and skills already exist | All plans |

Dates are the vendors' own published schedules and can shift. OpenAI says other plans "may follow the same transition timeline" as its Enterprise schedule, so if you're on a personal ChatGPT account, check the banner or notice inside ChatGPT for your exact date.

## Step 1: Save your old assistant before it's gone

Whatever you move to, you need two things from your old GPT or Gem: **the instructions** and **the files**.

1. **Open the GPT or Gem in edit mode.** In ChatGPT, open your GPT and choose to edit it (Configure view). In Gemini, open the Gem from the sidebar (click **More** if you don't see Gems) and click **Edit**.
2. **Copy the instructions** into a plain document. Include the name and description too.
3. **Download the knowledge files.** Google says personal account users can download files from Gems until December 17, 2026. If you no longer have the originals of files you uploaded to a GPT, look for them on your own computer or cloud drive now.
4. **Note the conversation starters** if you used them. OpenAI warns that conversation starters and previous chats may not carry over in its migration.

If your GPT used **custom actions** (connections to outside services through an API), know that OpenAI says these don't transfer. They have to be rebuilt with a supported connector or a custom MCP server, which is a developer task.

## Step 2: Pick your replacement

### In ChatGPT: use a Project (personal accounts)

A Project is a workspace with its own instructions, files and chat history. For most personal custom GPTs (a writing coach, a study helper, a meal planner), it does the same job.

As of December 2026, according to OpenAI's help page:

| Plan | Files per project |
|---|---|
| Free | 5 |
| Go and Plus | 25 |
| Pro, Business, Enterprise, Edu | 40 |

You can upload up to 10 files at a time. Project instructions apply only inside that project and override your global custom instructions. You can also choose **project-only memory**, so the project doesn't pull in memories or chats from the rest of your account.

**How to set it up:**

1. On the web, hover over **Projects** in the sidebar and select **+** (New project). In the mobile app, tap **+** and create a project.
2. Give it a name, and optionally an icon and color, then select **Create project**.
3. Open **Project settings** and paste your old GPT's instructions.
4. Upload your knowledge files.
5. Start every chat for that task inside the project.

The main difference from a GPT: a project is mainly for you (and people you invite). You can share a project by invitation or link, and members get chat or edit access, but it isn't a public listing like the old GPT directory.

**At work or school:** if your organization uses ChatGPT Business, Enterprise or Edu, OpenAI's recommended path is to migrate the GPT to a **plugin**. Its instructions become a **skill** inside the plugin, and connected apps come along as apps. The GPT's creator or a workspace admin does the migration, and the GPT must be published (but not shared publicly). Ask your admin if you don't see the option.

### In Gemini: check your new skill

If you had Gems on a personal account, Google moves them to skills automatically, with supported files. Here is what to check:

1. Go to **gemini.google.com**, click **Customize** in the sidebar (under **More** if you don't see it), then **Skills**.
2. Find your migrated skill and open it. Confirm the instructions are complete.
3. **Check the files.** Skills have a **100 MB** total file limit, and if a Gem was larger, Google removes the largest files first. Some file types are dropped, including audio, video, older Office formats (.doc, .xls, .ppt), archives such as .zip, and GitHub files. Convert old Office files to .docx, .xlsx or PDF and add them again.
4. **Use it** by typing **/** (or **@**, with the updated shortcut) in a chat and choosing the skill. Gemini can also use active skills on its own when your request fits.

To build a new one, click **Create** on the Skills page and choose to work with Gemini, edit a template, create it manually, or upload a `SKILL.md` file. You can also just ask in a chat: "Create a skill that formats my weekly status reports." Skill names use lowercase words joined by hyphens, like `plan-meal-from-recipe`. Skills are available in the Gemini web app, the Mac app and the mobile app, for users 18 and over.

Gems that others shared with you show up under **All** on the Skills page as inactive until you accept them from the notification there.

### In Claude: Projects or skills

Claude isn't retiring anything, and it has two features that cover the same ground:

- **Projects** are the simplest swap for a GPT or Gem. Go to **claude.ai/projects**, click **+ New Project**, then click **Set project instructions** and paste your instructions. Add files with the **+** button in the knowledge panel. Free accounts can create up to **5 projects**; paid plans can hold more knowledge because Claude switches to a search mode (RAG) when a project's files get large.
- **Skills** package instructions (and optionally files or scripts) that Claude uses automatically when relevant, in any chat. They're available on Free, Pro, Max, Team and Enterprise plans, but require **code execution and file creation** to be turned on under **Settings > Capabilities**. You add your own under **Customize > Skills**. Building one by hand means preparing a small folder as a ZIP file, so Projects are the easier choice for most people.

## Projects vs skills: which should you choose?

Both new options keep your instructions, but they work differently.

| | Project | Skill |
|---|---|---|
| Where it works | Only in chats you start inside the project | In any chat, called by name or picked automatically |
| Best for | One ongoing job with its own files and history (a course, a job hunt, a client) | A repeatable task you do everywhere (a report format, an email style, a recipe converter) |
| Files | Yes, as project knowledge | Yes, within size limits |
| Setup effort | Very low | Low in Gemini; moderate in Claude (ZIP upload) |

**Rule of thumb:** if your old GPT was a "place" you went to work on something, make a Project. If it was a "way of doing" a task, make a skill.

## Copy-paste prompt: turn your old instructions into a better new one

Old GPT and Gem instructions were often long and written for a different builder. Paste them into any chatbot with this prompt to clean them up:

```text
Below are the instructions from an old custom assistant I built. Rewrite them
as clear instructions for a [ChatGPT project / Gemini skill / Claude project].

Keep: the assistant's job, tone, rules, and output format.
Remove: anything about the old builder, conversation starters, or actions.
Add: a short line saying what to do when information is missing
(ask me, don't guess), and a "common mistakes to avoid" list.
Keep it under 300 words, as a bulleted cheat sheet.

Old instructions:
[paste here]
```

If you're making a Gemini skill, also ask for a **description** that starts with what the skill does and includes "Use when..." examples. Google's own tips say this is how Gemini decides when to use a skill.

## Example: rebuilding a "meal planner" GPT

Say your old GPT planned weekly dinners around a vegetarian diet, a budget and a list of foods your kids won't eat.

- **ChatGPT:** create a project called "Meal planning," paste the instructions in Project settings, and upload your favorite recipes as files. Every week, open the project and type "Plan next week."
- **Gemini:** your Gem becomes a skill such as `plan-weekly-meals`. In any chat, type `/plan-weekly-meals` and add "this week we have guests on Friday."
- **Claude:** create a project with the same instructions and recipes, or turn it into a skill if you want it available in every chat.

For the actual meal planning prompts, see [how to make a meal plan with AI](/ai-tools-guide/en/meal-plan-with-ai/). If you're not sure how to word instructions, our guide to [writing better AI prompts](/ai-tools-guide/en/better-ai-prompts/) covers the basics.

## FAQ

**Can I still use custom GPTs that other people made?**
OpenAI says custom GPTs stop running at retirement and leave the GPT directory. Until then, GPTs that haven't been migrated stay usable. Migrated GPT links are planned to redirect to the new plugin for people who have access to it. For a GPT you depended on, look for an announcement from its creator.

**Will my GPT move over automatically?**
Not on its own for personal use. OpenAI's migration tool turns a GPT into a plugin and is run by the GPT's creator or a workspace admin. On a personal account, the reliable route is to copy the instructions and files into a Project yourself.

**Will my Gems move over automatically?**
Yes, for personal accounts Google transitions Gems to skills automatically, along with supported files. Check each one anyway, since large and unsupported files can be dropped.

**I'm under 18. What happens to my Gems?**
Google says personal accounts under 18 transition later, with details to follow. Gemini skills currently require you to be 18 or over.

**Are Projects free?**
Yes in both ChatGPT and Claude, with limits. ChatGPT Free allows 5 files per project; Claude Free allows up to 5 projects.

**Is there a public store for the new features, like the GPT Store?**
Not in the same way for personal users. ChatGPT has a plugin directory, but sharing your own plugins with others is a Business and Enterprise feature. Gemini skills can be shared from the web app by the owner or editors. Claude skills can be shared only on Team and Enterprise plans.

**Do I need to know how to code?**
No. Projects need no code at all, and Gemini can create a skill for you from a chat. Only custom actions (API connections) need developer work.

## Sources

Checked against the vendors' help pages in December 2026: OpenAI's [Creating a GPT](https://help.openai.com/en/articles/8770868-creating-a-gpt), [Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq), [Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) and [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt); Google's [About the transition from Gems to skills](https://support.google.com/gemini/answer/18560919?hl=en) and [Write effective skills for Gemini Apps](https://support.google.com/gemini/answer/17102773?hl=en); Anthropic's [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects), [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects) and [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
