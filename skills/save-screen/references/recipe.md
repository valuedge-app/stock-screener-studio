# Portable recipe

Use this format for public rules only. This fictional example shows the difference between the server query and the local assessment. Use the actual server response for applied rules. Never persist an authentication token, query URL, tool cursor, user identifier or conversation.

```json
{
  "version": 1,
  "name": "Industrial cash generators",
  "request": {"sector":"Industrials","filters":{"positiveFcfOnly":true,"minMarginOfSafety":0.2}},
  "applied": {"exchange":"NYSE,NASDAQ","marketCapMin":300000000,"validFairValueOnly":true},
  "localReview": {"safetyMin":0.2,"stressHaircut":0.1},
  "coverage": "bounded",
  "review": "manual",
  "baselineDate": null
}
```

At review time compare both request and applied filters. If a prior cutoff, mode, currency or eligibility changed, show it first. Verify a supported current schema before a refresh. An export describes a screen and never grants authority to use it. The board's snapshot has its own format and stores only the fields required to compare observations.
