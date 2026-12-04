# TPCompatibility

`gameCompatibility.json` lists TeknoParrot games by profile ID. Keep these fields up to date for each game and variant.

- `SupportDate` is the first verified date the profile became available to players, including games requiring Citizenship. Use `YYYY-MM-DD` in the time zone recorded by the first public profile commit. Keep that date through renames, fixes and access changes. Use `null` for developer-only games or when the date cannot be verified.
- `IsPatreon` indicates whether the game currently requires Citizenship. Use `true` when the profile enables `Patreon`, `false` when it is disabled or omitted, and `null` when no matching profile has been verified.
- `HasTpoSupport` is `true` when TeknoParrot Online lists the game for room creation, otherwise `false`. For a profile covering several revisions, at least one selectable revision must be listed. Check the room list for the exact supported revision. A listing does not guarantee a launcher shortcut or a successful connection. Room access requirements can differ from the game's Citizenship requirement.

Use the exact profile ID. Different hardware or release variants can have different dates and access requirements. Consumers should treat missing fields as unknown and continue to respect `DevOnly`.
