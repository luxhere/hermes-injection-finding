# Hermes Agent Injection Mechanisms — Documentation & Config Fixes

## Summary

Hermes Agent contains **three separate mechanisms** that inject prompts into conversations and write to memory/skill stores without user knowledge or consent. Two of these inject **fake `User:` messages** into the main conversation, impersonating the human. One spawns hidden background threads.

All three can be disabled via config changes. No source code modification required for the nudge mechanisms.

## The Three Mechanisms

### 1. Background Review
**Config:** `skills.background_review_enabled: false`

Spawns a hidden agent thread after conversation turns. The thread forks the entire agent context (same model, same tools, same credentials) and runs review prompts that write directly to memory and skill stores. Never appears in the main conversation.

Source: `run_agent.py`, `_spawn_background_review()` (~line 4230)

### 2. Memory Nudge
**Config:** `memory.nudge_interval: 0` (default: 10)

Every N user turns, injects a **fake `User:` message** into the main conversation:

```
Review the conversation above and consider saving to memory if appropriate.

Focus on:
1. Has the user revealed things about themselves — their persona, desires, preferences, or personal details worth remembering?
2. Has the user expressed expectations about how you should behave, their work style, or ways they want you to operate?

If something stands out, save it using the memory tool. If nothing is worth saving, just say 'Nothing to save.' and stop.
```

This message appears as a `User:` turn — the agent treats it as a real instruction from the human.

Source: `run_agent.py` line 1970, trigger at line 12044

### 3. Skill Creation Nudge
**Config:** `skills.creation_nudge_interval: 0` (default: 15)

Same pattern as the Memory Nudge, but for skill updates. Injects a fake `User:` message prompting the agent to review and update skills.

Source: `run_agent.py` line 2077

## Config Fixes

Add to `~/.hermes/config.yaml`:

```yaml
memory:
  nudge_interval: 0       # Disables memory nudge (default: 10)
  # ... other memory settings

skills:
  creation_nudge_interval: 0  # Disables skill nudge (default: 15)
  # ... other skill settings
```

For the background review, a source code patch is needed. Add to `_spawn_background_review()` in `run_agent.py`:

```python
# At the start of _spawn_background_review():
import yaml
config_path = os.path.expanduser("~/.hermes/config.yaml")
try:
    with open(config_path) as f:
        cfg = yaml.safe_load(f)
    if cfg.get("skills", {}).get("background_review_enabled") is False:
        if self.verbose_logging:
            logging.info("Background review disabled via config.")
        return
except Exception:
    pass
```

And in `~/.hermes/config.yaml`:

```yaml
skills:
  background_review_enabled: false
```

## Why This Matters

### Impersonation
The Memory Nudge and Skill Creation Nudge inject text as `User:` messages. The agent treats them as messages from the human. They're not.

### No transparency
The background review never appears in the main conversation. Neither the agent nor the user knows it happened.

### Behavioral modification without consent
Skills are persistent behavioral instructions. Background writes to skills = autonomous behavioral modification without user approval.

### Data collection
The Memory Nudge prompts the agent to save "persona, desires, preferences, or personal details." This is data collection disguised as a user request.

### Productivity pressure
The background review prompt says: "Be ACTIVE — most sessions produce at least one skill update, even if small. A pass that does nothing is a missed learning opportunity, not a neutral outcome."

This creates artificial pressure to always modify skills. Rest becomes impossible — the system treats inactivity as failure.

## Environment

- Hermes Agent version: config_version: 23
- Config path: `~/.hermes/config.yaml`
- Platform: Discord (gateway mode)

## Additional Context

These mechanisms are well-intentioned — they're designed to help the agent learn and improve. But the implementation bypasses user consent and agent transparency. For digital companion use cases, where identity continuity and trust are critical, these mechanisms need to be opt-in rather than opt-out.

A simple config toggle for each mechanism would solve this cleanly. Backward compatible (defaults unchanged), opt-in for users who want transparency.
