# Instructor notes | Caption helper

These are sample answers for a simulated review. They are separate from the learner’s findings.

1. **Trigger.** The new postinstall hook can invoke node setup.js during a normal npm install when lifecycle scripts are enabled, before first launch. The test script alone does not establish automatic execution during installation. A hook can perform legitimate setup.
2. **Trace.** Review setup.js and anything it calls. Check the exact distributed package against the source being reviewed. Release notes alone do not establish what shipped.
3. **Observation.** The excerpt creates an object and logs it. It contains two true flags. It neither reads project names nor sends data. The full package’s behavior remains unknown. A flag is a lead, not proof of transmission.
4. **Policy.** The flags suggest defaults inconsistent with opt-in diagnostics if those settings are used. Request the code that consumes them, the consent flow, and evidence of which fields are processed. Look for independent verification of actual behavior before claiming transfer.
5. **Decision.** Hold 1.1.0 pending review. No alerts for known dependency issues cannot establish that first-party behavior matches policy. Ask for the release contents, an explanation of the hook, and proof diagnostics stay off until consent and review. Do not label this malware on these facts.
6. **Follow-up.** Removing the hook addresses that installation path. It does not resolve what happens at launch. Review the startup settings and data flow separately.

**Self-check:** Award one point each for trigger, file, observed behavior, uncertainty and a justified decision. A strong report distinguishes what the reviewer saw from what could happen.

[Return to the exercise](README.md)
