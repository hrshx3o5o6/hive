# Starter Packs

Starter packs are curated sets of skills that work incredibly well together. Rather than hunting down 4 or 5 different individual skills to build out a strong specific agent, you can grab a pre-assembled registry pack.

## Finding and Installing Packs

All starter pack definitions live in the `registry/packs/` directory of the `hive-skill-registry`. 

To install an entire pack of skills all at once, you use the `--pack` flag during installation:

```bash
hive skill install --pack research-pack
```

This will automatically pull down every single skill associated with the `research-pack` into your local `~/.hive/skills/` directory.

### Example: The Research Pack
A typical starter pack definition file looks like this:
```json
{
  "name": "research-pack",
  "display_name": "Research & Analysis Pack",
  "description": "Skills for research-heavy agents",
  "skills": [
    { "name": "deep-research", "version": ">=1.0.0" },
    { "name": "synthesis", "version": ">=1.0.0" },
    { "name": "executive-summary", "version": ">=1.0.0" }
  ]
}
```

Once a pack is installed, its individual component skills are independently added to your system. You can interact with them individually using `hive skill info deep-research`, or you could pre-activate them as a bulk group across your own agents by defining them iteratively in your `agent.json`!
