# Ask AI about Vietnamese law with Vilawist

These five skills guide AI to look up Vietnamese law on Vilawist when you ask a question, without relying on copies of laws stored in the skill files.

> I want to quit during probation. Do I have to give my employer notice?

[Tiếng Việt](README.md)

## What can I ask?

| Question | Skill |
| --- | --- |
| Are there any unread changes to the wage regulations I follow? | [vilawist-monitor](skills/vilawist-monitor/SKILL.md) |
| I moved out on time but my landlord kept my deposit. What should I check before asking for it back? | [vilawist-understand](skills/vilawist-understand/SKILL.md) |
| What documents do I need to register a household business in Hanoi, and where do I submit them? | [vilawist-procedures](skills/vilawist-procedures/SKILL.md) |
| As a tenant, what risks do I face under the rent increase clause in the attached lease? How could I reword it? | [vilawist-review](skills/vilawist-review/SKILL.md) |
| How did the rules on probation periods differ between 2020-12-01 and 2021-02-01? | [vilawist-research](skills/vilawist-research/SKILL.md) |

## Setup

### Step 1. Connect to Vilawist (required)

Follow the [Vilawist AI connection guide](https://vilawist.com/mcp) **(experimental)** for your app. If asked for a server address, enter `https://vilawist.com/api/mcp`. Sign in with Google.

For Claude Code and Codex, the commands in step 2 cover connection and sign-in.

### Step 2. Install skills

Follow the instructions for your app.

#### Claude on the web or desktop

1. Download the ZIP for the skill you need: [Understand](https://vilawist.com/skills/vilawist-understand.zip), [Procedures](https://vilawist.com/skills/vilawist-procedures.zip), [Research](https://vilawist.com/skills/vilawist-research.zip), [Review](https://vilawist.com/skills/vilawist-review.zip), [Monitor](https://vilawist.com/skills/vilawist-monitor.zip).
2. Enable **Code execution and file creation** in **Settings > Capabilities**.
3. Go to **Customize > Skills**, select **+**, then **Create skill**. Select **Upload a skill** and upload the ZIP file.

#### Claude Code

```text
/plugin marketplace add vilawist/vietnam-law-expert
/plugin install vietnam-law-expert@vietnam-law-expert
```

The plugin includes the Vilawist MCP configuration. Type `/mcp` to sign in.

#### Codex

Copy the folders inside `skills/` to `~/.agents/skills`, then run both commands.

```sh
codex mcp add vilawist --url https://vilawist.com/api/mcp
codex mcp login vilawist
```

#### ChatGPT

Only Business, Enterprise, Healthcare and Edu plans support skill installation. On other plans, connect to Vilawist in step 1 and use the [sample prompts](https://vilawist.com/mcp#kho-prompt).

## Limitations

AI can miss a rule or cite an outdated version. Check the cited text and whether it applied on the date in question. Answers are for reference only and do not replace legal advice. [Read the disclaimer](DISCLAIMER.md).

## Report an error

[Report an error](https://github.com/vilawist/vietnam-law-expert/issues/new?template=bao-sai.yml) with your question, the incorrect passage and a link to the correct legal text. Reports are public. Remove personal information before submitting.

[Suggest an improvement](https://github.com/vilawist/vietnam-law-expert/issues/new?template=de-xuat.yml) · [Changes and corrections](CHANGELOG.md)

## License

The skills are available under the [MIT License](LICENSE).
