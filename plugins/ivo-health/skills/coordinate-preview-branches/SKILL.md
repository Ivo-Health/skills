---
name: coordinate-preview-branches
description: Use when working on an Ivo Coordinate pull request that has, or will get, the `preview` label, or when asked to get something working on a preview, a pr-<number>.staging.ivohealth.com address, or staging for a demo or to click through.
---

# Coordinate preview branches

A pull request with the `preview` label deploys its own copy of the web app to `https://pr-<number>.staging.ivohealth.com`. Build the change there. Do not give up on the preview and prototype somewhere else because the feature seems to need new data: it almost never does.

## What a preview shares

Read "Preview deploys" in `docs/infrastructure-runbook.md` in the coordinate repository. In short, a preview uses:

- the **staging database**, read and write, shared with staging and every other preview
- the **staging worker**, which runs trunk's code, so it runs any job the preview enqueues
- the real **SMS, email and push** services
- staging's configuration and secrets

It runs no migrations. `preview.yml` refuses to deploy a pull request that changes `src/web/Ivo.Database/Migrations/`.

## Never change the database

On a preview branch, do not change the database's schema or write code that fills it with data. That means:

- no new entity, and no added, renamed or removed property that EF stores, in `src/web/Ivo.Database/`
- no change to the `DbContext`, entity configurations, indexes or query filters
- no new or renamed member of an enum that is stored (`src/web/AGENTS.md` says this needs a migration)
- nothing in `Migrations/` or `MigrationScripts/`
- no seeders, SQL scripts or start-up code that insert or bulk-update rows

Methods on an entity that work with the columns it already has are fine. So is using the preview as staff would: creating a visit through the page writes to staging, and that is expected.

If the feature looks impossible without a schema change, it is not. Use the steps below. If after trying them you still cannot see a way, stop and tell the person what is missing and why. Do not make the change.

## Getting the data a feature needs

Staging already holds teams, patients, visits and staff. Use what is there first. Before faking anything, check whether the database already stores what you need under another name. For example, "needs a second person" is a visit with 2 seats.

Fake only the new thing the database cannot hold yet, and use the first of these that works:

1. **Hard-coded** values in the service.
2. **In memory**, in a singleton service. A preview runs as one instance, but it scales to zero when no one uses it, which clears memory.
3. **`IDistributedCache`**, only when the value must outlast a quiet spell, such as something entered the day before a demo. This is `PostgresDistributedCache`, which writes to the `CacheEntries` table in the staging database, shared with staging. Prefix every key with `preview:pr-<number>:`, set an expiry of 7 days or less, and store synthetic values only.

Put the fake behind a service method shaped like the real one would be, so the page code is the code you would keep:

```csharp
// PREVIEW ONLY: replaces a VisitNote table, which needs a migration.
public sealed class VisitNotes
{
    private readonly ConcurrentDictionary<VisitId, List<string>> _notesByVisit = new();

    public Task<List<string>> GetNotesForVisitAsync(VisitId visitId) =>
        Task.FromResult(_notesByVisit.GetValueOrDefault(visitId, []));

    public Task AddNoteToVisitAsync(VisitId visitId, string note)
    {
        _notesByVisit.AddOrUpdate(visitId, [note], (_, notes) => [.. notes, note]);
        return Task.CompletedTask;
    }
}
```

Mark every fake with `// PREVIEW ONLY: replaces <what>`. Some previews are thrown away and some become the real feature, so whoever takes code from the branch must be able to see what is fake.

## Other rules

- **Synthetic data only.** Made-up names, and NHS numbers in the 999 range. Never copy real patient details.
- **Send nothing new.** Do not add SMS, email or push sends. Do not add a job or change a job's arguments: the staging worker runs trunk's code, so a new job stays pending and a changed one fails.
- **Stay in `src/web`.** Do not change `src/infrastructure`, `.github/workflows`, secrets or app settings, and do not add packages unless the person agrees.
- **Show what is sample data.** Put a visible "Preview: sample data" label on any screen that shows faked values.

## Follow the existing design

- Find a page that does something similar and follow it.
- Use the shared components in `src/web/Ivo.Server.Shared/Components` (each one's doc comment says how). Do not use the components in `src/web/BannedComponents.txt`. Where a shared component lacks an option, add it to the component.
- Follow `src/web/AGENTS.md`.
- Use the `nhs-writing-style` skill for any text on screen.

## Testing and pushing

The aim is a working preview quickly. A preview builds on draft pull requests too.

1. Open the pull request as a draft and push as soon as `dotnet build src/web/Ivo.slnx` passes. Push again after each change that builds, so the preview stays current.
2. Add a couple of tests that show the feature works and does not crash: for example, a bUnit test that the new page section renders, and one for the service method behind it. Follow the test conventions in `src/web/AGENTS.md`.
3. Run only the tests you added, with a filter, such as `dotnet test src/web/Ivo.slnx --filter "FullyQualifiedName~PreferredVisitTime"`. Do not run the full suite.
4. Leave the pull request as a draft unless the person asks you to mark it ready. Marking it ready starts the full CI run.

## Before you hand over

In the pull request description, list each thing that is faked, how and where. Remind the person to remove the `preview` label when they have finished with the preview, which deletes it.

## Sources

- Ivo Coordinate repository: "Preview deploys" in `docs/infrastructure-runbook.md`, `.github/workflows/preview.yml`, and `src/web/AGENTS.md`.
- Ivo Health team decision, December 2026: previews must not change the database, following an AI-made database change on a preview branch.
