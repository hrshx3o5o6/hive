# Authoring & Porting Skills for Hive

By building a skill in the Hive ecosystem, you are contributing to an open standard ([Agent Skills](https://agentskills.io)). Any skill you author for Hive using the `SKILL.md` format is instantly compatible with dozens of other open-source tools (like Claude Code, Cursor, GitHub Copilot).

## Step 1: Initialize a New Skill

The easiest way to start a new skill inside your project is to use the Hive CLI scaffolding:

```bash
hive skill init --name <my-skill>
```

This commands sets up a clean directory structure with a blank `SKILL.md` template for you to start filling out.

### The Agent Skills Structure
A complete skill directory looks like this:

```text
my-skill/
├── SKILL.md          # Required: YAML metadata + instructions
├── scripts/          # Optional: executable code (python/bash)
├── references/       # Optional: reference documentation (pdfs/markdown)
├── assets/           # Optional: templates, graphical resources
└── evals/            # Optional: test cases and assertions
```

## Step 2: Write Your `SKILL.md`

`SKILL.md` is the only strictly required file. It operates with YAML Frontmatter for programmatic metadata followed by pure markdown instructions for the AI to follow.

```markdown
---
name: my-new-skill
description: "Brief summary of when the agent should activate this skill."
author:
  name: "Your Name"
  github: "your_github_username"
license: MIT
---

## Instructions
When you are asked to perform [TASK], follow these numbered steps exactly:
1. ...
2. ...

## Edge Case Handling
If you encounter [X], you should ...
```

**Tips for great instructions:**
- **Be structural**: Break complex tasks into numbered steps.
- **Reference your scripts**: If you include a script in `scripts/`, instruct the agent exactly when and how to execute it relative to the skill directory root.
- **Define output formats**: Use JSON schemas or clear markdown formatting examples for expected results.

## Step 3: Verify Your Skill

Before using or submitting a skill, use the local validation tools to make sure there are no typos in the metadata and that the skill executes properly.

```bash
# Verify the formatting and YAML syntax of SKILL.md
hive skill validate ./my-skill/

# Check skill health (e.g. check if bundled scripts are executable/deps exist)
hive skill doctor ./my-skill/

# Run the skill in an isolated test environment using provided input
hive skill test ./my-skill/ --input '{"test_case": "example"}'
```

## Step 4: Submit to the Registry

Once your skill is ready, you can share it with the world! The Hive registry is a curated GitHub repository (`hive-skill-registry`).

1. Fork the `aden-hive/hive-skill-registry` repository.
2. Copy your completed skill directory into `registry/skills/<my-skill>/`.
3. Create a branch, commit your changes, and open a PR.
4. Our CI pipeline will automatically run `skills-ref validate` to ensure your skill structure meets the open standard. Maintainers will review the content.

If your PR merges, it will be indexed globally in `skill_index.json` and immediately available to the community via `hive skill install my-skill`!

---

## Porting Skills from Claude Code or Cursor

Because Hive strictly follows the open Agent Skills standard (without forks or proprietary extensions), porting your existing skills to Hive couldn't be easier.

**How to port:**
1. You generally don't have to change any code!
2. Just copy your directory over.
3. Run `hive skill validate <path>` to make sure it passes the Hive CI format checker. 

If it's already a working Claude Code skill, congratulations: You’ve built a Hive skill. Submit a PR to the [Registry] to share it with the community.
