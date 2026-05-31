title: "Prospective — Future Intents"
description: "ProspectiveScheduler enables time-triggered memory reminders — the agent's ability to remember to do something in the future."

## The Concept

An AI agent needs to remember not just *what happened*, but *what to do next*. Prospective memory enables:

- "Remind me to check the build in 10 minutes"
- "Flag this issue for follow-up tomorrow"
- "Alert when deployment completes"


## Integration with Recall

Due reminders are injected at **Step 2** of the `RecallPipeline` with maximum score (10.0), ensuring they always appear at the top of results:

```java
// In RecallPipeline.recall()
List<Reminder> dueReminders = prospectiveScheduler.collectDue();
for (Reminder r : dueReminders) {
    allResults.add(new CognitiveResult(
        r.id(), r.text(), 10.0f, 10.0f, 0f,
        (short) 0, (byte) 0, MemoryType.WORKING, MemorySource.PROCEDURAL,
        new String[]{"prospective"}, 1.0f, 1.0f));
}
```

