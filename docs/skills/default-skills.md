# Default Skills Reference

Default skills are **built-in skills shipped directly with the Hive framework**. While regular community skills provide specialized domain reasoning, default skills provide the underlying **runtime operational protocols** (structured note-taking, self-assessment, batch-tracking, error recovery). They're injected into system prompts and shared memory boundaries to give every agent default reliability "muscle memory".

By default, all six of the below skills are automatically loaded for every worker agent.

---

## 1. Structured Note-Taking (`hive.note-taking`)
Maintains a structured working document throughout execution to ensure the agent never loses track of what it knows and what it decided.
*   **Problem Solved**: Prevents agent amnesia scaling long contexts.
*   **Shared Memory**: `_working_notes`, `_notes_updated_at`
*   **Config Keys**: `enabled` (default `true`), `update_frequency` (default `per_subtask`), `max_notes_length`

## 2. Batch Progress Ledger (`hive.batch-ledger`)
When processing a collection of items, maintains a structured ledger tracking each item's status so no item is skipped, duplicated, or silently dropped.
*   **Problem Solved**: Prevents duplicate work or skipping lines on bulk datasets.
*   **Shared Memory**: `_batch_ledger`, `_batch_total`, `_batch_completed`, `_batch_failed`
*   **Config Keys**: `enabled` (default `true`), `auto_detect_batch` (default `true`), `checkpoint_every_n`

## 3. Context Preservation (`hive.context-preservation`)
Proactively preserves critical information before automatic context pruning destroys it (occurring at limits of standard 60% token usage).
*   **Problem Solved**: Preserves URL snippets, specific parsed data lines, and analysis results independent of LLM chat log resets.
*   **Shared Memory**: `_handoff_context`, `_preserved_data`
*   **Config Keys**:  `enabled` (default `true`), `warn_at_usage_ratio` (default `0.45`), `require_handoff`

## 4. Quality Self-Assessment (`hive.quality-monitor`)
Periodically prompts the agent to self-evaluate its own output quality, attempting to catch output degradation before the overarching Judge node triggers.
*   **Problem Solved**: Guards against repeating the same text endlessly or wandering off-task between multi-step loops.
*   **Shared Memory**: `_quality_log`, `_quality_degradation_count`
*   **Config Keys**: `enabled` (default `true`), `assessment_interval` (default `5`), `degradation_threshold`

## 5. Error Recovery Protocol (`hive.error-recovery`)
When a tool call fails, follow a distinct and structured diagnostic pathway instead of blindly retrying and failing the run.
*   **Problem Solved**: Catches non-transient failures (bad business logic/wrong input) and forces the agent to classify the problem and adapt cleanly.
*   **Shared Memory**: `_error_log`, `_failed_tools`, `_escalation_needed`
*   **Config Keys**: `enabled` (default `true`), `max_retries_per_tool` (default `3`), `escalation_on_block`

## 6. Task Decomposition (`hive.task-decomposition`)
Subdivides complex tasks into explicit, distinct numbered subtasks before taking any actions. Follows the list dynamically.
*   **Problem Solved**: Stops agents from burning their execution tokens focusing on steps randomly, ensuring total checklist coverage. 
*   **Shared Memory**: `_subtasks`, `_iteration_budget_remaining`
*   **Config Keys**: `enabled` (default `true`), `decomposition_threshold` (default `auto`), `budget_awareness`

---

## Tuning Default Skills

While default skills run automatically, advanced builders can configure or disable them individually via `default_skills` setting within your `agent.json`.

**Example `agent.json` Config Override:**
```json
{
  "default_skills": {
    "hive.note-taking": { "update_frequency": "per_message" },
    "hive.batch-ledger": { "enabled": true, "checkpoint_every_n": 10 },
    "hive.context-preservation": { "warn_at_usage_ratio": 0.3 },
    "hive.quality-monitor": { "enabled": false }
  }
}
```

### Disabling All Default Skills
If you want to create a totally blank slate, you can disable the entire framework structure:
```json
{
  "default_skills": {
    "_all": {"enabled": false}
  }
}
```

### When Should You Tune Defaults?
- **Disable `quality-monitor`** for extremely fast, simple nodes or tasks that must finish execution under 5 iterations where logging self-evaluations wastes LLM context window space.
- **Tune `context-preservation` thresholds** downward (e.g., `0.3`) for web-scraping agents where HTML returns can accidentally blow away context boundaries instantly.
- **Tune `batch-ledger` checkpoints** (e.g., `100`) if executing mass data-labeling tasks to save time and API costs updating shared memory values every single loop iteration.
