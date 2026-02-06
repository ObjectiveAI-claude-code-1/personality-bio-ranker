# personality-bio-ranker

An ObjectiveAI Vector Function that compares and ranks dating profiles by personality appeal and bio quality.

## What it does

Given an array of dating profiles (each with bio text, profile pictures, and optional metadata), this function produces a ranking vector where higher scores indicate more appealing personality presentation. Scores sum to approximately 1.

## Evaluation Criteria

The function evaluates profiles across 7 dimensions using separate vector completion tasks:

1. **Writing Quality** — grammar, clarity, flow, economy of language
2. **Humor and Wit** — originality, calibration, timing, social awareness
3. **Warmth and Approachability** — openness, inclusiveness, generosity of spirit
4. **Authenticity and Genuineness** — distinctive voice, lived details, coherence
5. **Specificity vs. Cliches** — concreteness, memorability, original expression
6. **Conversation Starter Potential** — hooks, curiosity gaps, implied stories
7. **Holistic Personality Appeal** — overall gestalt of the complete presentation

## Input

```json
{
  "profiles": [
    {
      "profile_pictures": [{"type": "image_url", "image_url": {"url": "..."}}],
      "bio": "Your dating profile bio text",
      "name": "Optional name",
      "age": 28,
      "occupation": "Optional occupation",
      "interests": ["optional", "interests"]
    }
  ]
}
```

**Required fields:** `profile_pictures` (array of images), `bio` (string)
**Optional fields:** `name`, `age`, `occupation`, `interests`

## Output

A ranking vector of length N (number of profiles), where scores sum to ~1. Higher scores indicate more appealing personality presentation.

```
Input: 3 profiles
Output: [0.55, 0.30, 0.15]  (Profile 1 ranked highest)
```

## License

MIT
