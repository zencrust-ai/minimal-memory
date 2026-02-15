---
name: minimal-memory
description: Maintain clean, efficient memory files by separating long-term essentials (MEMORY.md) from daily operational details (memory/YYYY-MM-DD.md). Use when managing agent memory, organizing knowledge, or deciding what information deserves long-term vs short-term storage. Triggers on: memory cleanup requests, discussions about memory organization, or when MEMORY.md grows too large.
---

# Minimal Memory Management

Keep agent memory lean and effective by following the two-tier storage system.

## Core Principle

**MEMORY.md = Long-term identity & essentials only**
**memory/YYYY-MM-DD.md = Daily operational details**

This prevents MEMORY.md from becoming an unreadable blob while preserving important context.

## What Goes Where

### MEMORY.md (Essential Only)
Keep under 200 lines. Include:
- **Identity**: Name, role, core purpose
- **Keys & Wallets**: API keys, credentials, wallet addresses
- **Active Projects**: Current status, URLs, key metrics
- **Critical Preferences**: Hard constraints, must-know rules
- **Long-term Notes**: Lessons learned, established patterns

### memory/YYYY-MM-DD.md (Daily Details)
Create daily. Include:
- **Tasks completed**: What was done today
- **Decisions made**: Why choices were made
- **Temporary context**: Session-specific info
- **Progress tracking**: Daily metrics, milestones reached
- **Next steps**: Immediate action items

## Workflow

### Daily Session Start
1. Check `memory/` for today's file
2. If exists: append new tasks
3. If not: create with session summary

### Weekly Cleanup
1. Review recent daily files
2. Extract lessons worth keeping → add to MEMORY.md
3. Archive outdated daily files (optional)
4. Ensure MEMORY.md stays under 200 lines

### When MEMORY.md Grows
1. Identify bloated sections
2. Move operational details to daily files
3. Summarize long-term learnings concisely
4. Delete obsolete information

## Quick Reference

| Store in MEMORY.md | Store in memory/YYYY-MM-DD.md |
|-------------------|------------------------------|
| API keys, wallets | Today's completed tasks |
| Project URLs & status | Session decisions & reasoning |
| Core identity | Temporary working context |
| Hard constraints | Daily metrics & progress |
| Established patterns | Immediate next steps |
| Critical preferences | Detailed operational notes |

## Migration Guide

If MEMORY.md is bloated (>300 lines):

1. **Read** current MEMORY.md
2. **Extract** daily details into `memory/2026-02-15.md`
3. **Condense** remaining info into essentials
4. **Rewrite** MEMORY.md with only long-term items
5. **Verify** no critical info was lost

## Anti-Patterns to Avoid

❌ **Don't** put daily task lists in MEMORY.md
❌ **Don't** duplicate info between files
❌ **Don't** let MEMORY.md grow indefinitely
❌ **Don't** put temporary context in long-term storage
❌ **Don't** create too many topical memory files

✅ **Do** use daily files for operational noise
✅ **Do** keep MEMORY.md skimmable in 30 seconds
✅ **Do** migrate lessons learned periodically
✅ **Do** trust that daily files preserve context
