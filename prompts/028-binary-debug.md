# 028 — Binary Search Debugging
**Category:** Developer Productivity · **Models:** Claude, GPT-4

```
Use binary search debugging for [BUG DESCRIPTION]:
1. Define problem space: [START STATE] → [END STATE]
2. Identify a midpoint checkpoint
3. Ask: "Does the bug occur before or after this checkpoint?"
4. Narrow the range by 50%
5. Repeat until bug is isolated to <20 lines

Guide the user step by step. Ask ONE question per step.

Bug: [INSERT]
```