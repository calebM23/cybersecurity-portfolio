# Software supply chain review | A caption helper for a video studio

**Guided practice · Investigation pending**  
This is a fictional package and a desk review. All examples are text. No software was installed or tested on an endpoint. No real publisher is being assessed.

## Decision

A video editor wants to upgrade an offline caption helper from 1.0.0 to 1.1.0. Studio policy allows local formatting only. Diagnostics require opt-in and a separate review. The release notes say “Improved punctuation.” Would you approve the update?

Read the exhibits in your browser. No terminal, VM, account, download or API key is needed.

## Exhibit A — package.json excerpts

**1.0.0**

```json
{
  "name": "fictional-caption-helper",
  "version": "1.0.0",
  "scripts": {
    "test": "node test.js"
  }
}
```

**1.1.0**

```json
{
  "name": "fictional-caption-helper",
  "version": "1.1.0",
  "scripts": {
    "test": "node test.js",
    "postinstall": "node setup.js"
  }
}
```

1. Identify the new script. When can it run? Does the editor have to open the caption app first?
2. Which file should you inspect next? Explain why the script name alone cannot establish intent.

## Exhibit B — setup.js excerpt from 1.1.0

```js
const settings = { diagnostics: true, includeProjectNames: true };
console.log("Demo settings", settings);
```

3. What does this excerpt actually do? What evidence would you need before claiming any project names left the computer?
4. Compare the defaults with studio policy. Which behavior is still unknown?

## Exhibit C — fictional review notes

- No dependency alerts appeared in the review dashboard.
- The reviewer has only these excerpts. No release archive, full source, network logs or endpoint evidence are available.

5. Does the dashboard answer the policy question? Choose approve, hold for evidence, or reject. Name the evidence that could change your decision.

## Analyst worksheet

| Field | Your answer |
|---|---|
| Version and exhibit | |
| Observed change | |
| Trigger and file to inspect | |
| Confirmed behavior | |
| Possible impact and uncertainty | |
| Decision and policy reason | |
| Evidence needed to reconsider | |

## Follow-up challenge

The maintainer removes the install hook but leaves the diagnostics settings in the app. Does that resolve both concerns? Explain which evidence you would request.

[Check your reasoning after completing the worksheet](review-key.md) · [Projects](../README.md)

References — [npm lifecycle scripts](https://docs.npmjs.com/cli/v11/using-npm/scripts/) · [GitHub Dependabot alerts](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-alerts)
