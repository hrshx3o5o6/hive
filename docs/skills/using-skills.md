# Using Skills in Hive

The Skill System brings the power of the open [Agent Skills](https://agentskills.io) standard to Hive. It provides a simple, standard way to discover and activate new capabilities and specialized instructions for your worker agents. Here’s a quick guide on finding, installing, and putting skills to work in your sessions.

## 1. Finding Community Skills

You can find skills available in the community registry using the Hive CLI directly:

```bash
hive skill search <query>
```
*Tip: Search by name, description, or tags like "research" or "code-review".*

If you want to view full details about a specific skill before installing it, including its description, author, attached scripts, and reference documentation:

```bash
hive skill info <skill-name>
```

## 2. Installing Skills

Once you've found a skill you want to use, you can download it to your local environment.

```bash
# Install a skill to your user-level directory (~/.hive/skills/)
hive skill install <skill-name>

# Install a specific version
hive skill install <skill-name> --version =1.2.0
```

> **Note**: Hive skills are fully compatible with any Agent Skills standard. Any skill made for Claude Code, Cursor, or similar tools will work seamlessly here!

## 3. Activating and Using a Skill

Hive uses "Progressive Disclosure" to efficiently manage your token context window. At session startup, your agent scans installed skills and only loads their `name` and `description` to stay light on tokens.

To use the skill, it must be **activated**. This happens in two ways:

1. **Model-Driven (Automatic)**: The agent reads through its slim catalog of available skills and decides automatically that a skill's description perfectly matches your current task. The agent then reads the full instructions itself.
2. **User-Driven (Manual)**: You explicitly tell the agent to activate a specific skill.

### Explicity Activating in Chat
You can trigger a skill instantly in the session chat by using the `@` mention syntax:

```
> Can you perform a security audit of my auth component using the @security-audit skill?
```

### Pre-Activating via Configuration
If you have an agent that ALWAYS needs a skill configured (for example, an email triage agent that always needs the `email-triage` instructions), define it in the `agent.json` config:

```json
{
  "skills": ["deep-research", "email-triage"]
}
```

Pre-activated skills will load their full markdown instructions into the context immediately on session start.

## 4. Managing Installed Skills

Keep track of your installed skills and their origins:

```bash
# List all discovered skills across all project/user directories
hive skill list

# Uninstall a skill
hive skill remove <skill-name>

# Update to the latest version of a registered skill
hive skill update <skill-name>
```
