# CLI and API Automation Reference

**Core principle:** If a step has a CLI or an API, Claude runs it (builds, tests, migrations, project CLIs). A checkpoint asks the human only to verify, to decide, or to do what has no CLI or API (email verification links, 2FA codes, 3D Secure payments, logging in).

## Authentication Gates

When Claude tries to use a CLI/API and gets an authentication error, this is not a failure - it's a gate that requires human input to unblock automation.

**Pattern: Claude encounters auth error -> creates checkpoint -> you authenticate -> Claude continues**

### Authentication Gate Protocol

**When Claude encounters authentication error during execution:**

1. **Recognize it's not a failure** - Missing auth is expected, not a bug
2. **Stop current task** - Don't retry repeatedly
3. **Create checkpoint:human-action on the fly** - Dynamic checkpoint, not pre-planned
4. **Provide exact authentication steps** - CLI commands, where to get keys
5. **Verify authentication** - Test that auth works before continuing
6. **Retry the original task** - Resume automation where it left off
7. **Continue normally** - One auth gate doesn't break the flow
