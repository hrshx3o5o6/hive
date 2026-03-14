# Evaluating Skill Quality

If you are developing a complex skill—especially for the community registry—it is critical to prove its reliability. Hive integrates with the Agent Skills standard evaluation framework to help you iterate with confidence.

You can include an `evals/` directory inside your skill folder.

```json
// my-skill/evals/basic_eval.json
{
  "skill_name": "deep-research",
  "evals": [
    {
      "id": 1,
      "prompt": "Research the current state of quantum computing and summarize the top 3 breakthroughs from the past year.",
      "expected_output": "A structured summary with 3 breakthroughs, each with source citations.",
      "assertions": [
        "Output includes at least 3 distinct breakthroughs",
        "Each breakthrough has at least one source URL",
        "Sources are from the past 12 months"
      ]
    }
  ]
}
```

## Running Evaluations

You can run individual evals over your skill locally to see if your agent follows the logic properly in an isolated environment before putting the skill into an agent flow.

```bash
# Run the skill using an isolated test environment and execute evals if present
hive skill test ./my-skill/ --input '{"test_case": "quantum"}'
```

Every `evals/*.json` definition consists of a distinct prompt input and an expected layout/structure of output. We verify output through standard assertion loops. If you submit a skill PR to the registry, the Hive CI will run your `evals/` suite automatically to validate the quality for the `verified` and `community` trust tiers.
