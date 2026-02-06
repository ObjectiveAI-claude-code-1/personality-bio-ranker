# personality-bio-ranker: Task Descriptions

This document lists and describes each task that the personality-bio-ranker function must perform. Every task is a `vector.completion` — an ensemble of LLMs votes on the input profiles as response options, producing a ranking vector. The tasks run in parallel, and the function's final output is the profile-weighted average of all task outputs.

Each task focuses on a different evaluative lens. By decomposing the evaluation into multiple specialized tasks, we get several benefits: each LLM ensemble can be prompted with a focused rubric, the profile weights can learn how much each lens matters relative to the others, and the final ranking reflects a multi-perspective consensus rather than a single monolithic judgment.

The responses for every task are the input profiles themselves. The prompt changes per task to direct the ensemble's attention to a specific quality.

---

## Task 1: Writing Quality

**What the ensemble evaluates:** The craft of the bio text itself — grammar, clarity, sentence flow, rhythm, and economy of language.

The ensemble is presented with all profiles and asked to vote for the profile whose bio demonstrates the strongest writing quality. This is the foundational evaluation. The prompt directs attention to:

- Whether the text is grammatically sound (distinguishing intentional informality from careless errors)
- Whether the meaning is clear and immediately comprehensible
- Whether the sentences have rhythm and variation — an arc rather than a flat list
- Whether the bio achieves density of meaning, saying much in little space, without padding or filler

This task establishes a baseline. A bio riddled with typos and incoherent phrasing will score poorly here regardless of how clever its ideas might be. A bio that reads smoothly and communicates precisely will score well even if it isn't the funniest or most original.

---

## Task 2: Humor and Wit

**What the ensemble evaluates:** The presence, quality, and effectiveness of humor in the bio.

The ensemble is presented with all profiles and asked to vote for the profile whose bio displays the most genuine, effective humor and wit. The prompt directs attention to:

- Whether the bio contains humor at all, and if so, whether it lands
- Whether the humor feels original rather than borrowed or formulaic
- Whether self-deprecation is calibrated (charming, not self-undermining)
- Whether the comedic timing works within the bio's structure — a well-placed line versus a forced punchline
- Whether the humor demonstrates intelligence and social awareness

This task captures a quality that is difficult to evaluate mechanically. The ensemble's probabilistic voting is well-suited here: a bio that is subtly witty may not win every individual LLM's vote, but it will accumulate probability mass across many voters, reflecting the genuine ambiguity of humor evaluation.

---

## Task 3: Warmth and Approachability

**What the ensemble evaluates:** The emotional tone of the bio — whether it feels welcoming, open, and inviting to a potential match.

The ensemble is presented with all profiles and asked to vote for the profile whose bio conveys the greatest warmth and approachability. The prompt directs attention to:

- Whether the tone feels open and inclusive rather than guarded or demanding
- Whether the language invites the reader in or holds them at a distance
- Whether the bio contains small human moments — vulnerability, enthusiasm, generosity of spirit
- Whether the overall emotional register feels like someone who would be pleasant to meet
- Whether the bio avoids hostility, complaints about dating, or lists of dealbreakers that make the reader feel screened

This task evaluates the affective dimension of self-presentation. Two bios can be equally well-written and equally witty, but one radiates warmth while the other radiates detachment. This task isolates that difference.

---

## Task 4: Authenticity and Genuineness

**What the ensemble evaluates:** Whether the bio feels like it was written by a real, specific person with a genuine voice — as opposed to something assembled from templates and cliches.

The ensemble is presented with all profiles and asked to vote for the profile whose bio feels most authentic and genuine. The prompt directs attention to:

- Whether the bio has a distinctive voice — idiosyncratic word choices, unexpected angles, a rhythm that does not match any formula
- Whether the details feel lived rather than performed — specific experiences rather than generic lifestyle claims
- Whether the bio's signals are coherent (tone, content, and pictures align into a consistent person)
- Whether the bio avoids recycled phrasing ("fluent in sarcasm," "partner in crime," "love to laugh")
- Whether the author seems comfortable being themselves rather than performing an idealized version

This is the most subjective task and the one where ensemble diversity is most valuable. Different LLMs with different personality prompts will have different authenticity detectors. Their probabilistic votes, weighted and combined, produce a more robust assessment than any single model could.

---

## Task 5: Specificity vs. Generic Cliches

**What the ensemble evaluates:** The concreteness and originality of the bio's content — whether it contains specific, memorable details or only generic statements that could apply to anyone.

The ensemble is presented with all profiles and asked to vote for the profile whose bio is the most specific, detailed, and free of cliches. The prompt directs attention to:

- Where each bio's claims fall on the specificity gradient (from "I like music" to "I drove to another state for a band I found on a random playlist")
- Whether the bio passes the "describe to a friend" test — could you retell what makes this person distinctive?
- Whether cliched phrases are present and how much of the bio they consume
- Whether the details are concrete enough to be memorable after reading dozens of other bios

This is the most measurable of the six criteria. Specificity is relatively objective — a bio either names a particular taco stand or it doesn't. The ensemble can detect the difference between "I love food" and "I'm on a mission to find the best birria tacos in every city I visit" with high agreement.

---

## Task 6: Conversation Starter Potential

**What the ensemble evaluates:** How effectively the bio gives a potential match something to respond to — hooks, questions, implied stories, and curiosity gaps.

The ensemble is presented with all profiles and asked to vote for the profile whose bio most makes them want to start a conversation. The prompt directs attention to:

- Whether the bio contains hooks — unusual claims, intriguing gaps, mild provocations, or open questions
- Whether it reveals enough to be interesting while leaving enough unsaid to invite follow-up
- Whether it contains implied stories that a reader would naturally ask about
- Whether the tone sets up a natural conversational dynamic (playful inviting playfulness, earnest inviting earnestness)
- Whether reading the bio sparks a specific message idea, rather than leaving the reader with nothing to say beyond "hey"

This task evaluates the bio's functional purpose. A dating bio exists to generate first messages. A bio can be beautifully written, funny, warm, authentic, and specific — but if it doesn't give anyone a reason to reach out, it has failed at its job. This task measures that final, pragmatic dimension.

---

## Task 7: Holistic Personality Appeal

**What the ensemble evaluates:** The overall gestalt — which profile, considering everything together (bio, pictures, all available context), presents the most appealing personality?

The ensemble is presented with all profiles and asked to vote for the profile with the most appealing overall personality presentation. The prompt directs attention to:

- The complete picture: text, images, and any metadata considered as a whole
- Which profile would most make a reader want to swipe right based on *personality* (not physical appearance)
- Which bio most successfully makes its author feel like a real, interesting, likeable person
- The intangible quality that separates a profile you scroll past from one you stop and read twice

This task exists because the whole is greater than the sum of its parts. The previous six tasks decompose the evaluation into focused lenses, but a great bio's magic often lies in how those qualities combine and interact. A bio that is moderately good on every individual dimension may be less compelling than one that is extraordinary on two dimensions and average on the rest. This holistic task captures that integrative judgment.

---

## How the Tasks Combine

All seven tasks run in parallel. Each produces a ranking vector over the input profiles (scores summing to ~1). The function's profile weights then combine these seven vectors into a single final ranking via weighted average.

The decomposition is designed so that:

1. **Tasks 1-6** each isolate a single criterion from the ESSAY, giving the profile weights fine-grained control over how much each dimension matters.
2. **Task 7** captures the holistic impression that no single criterion fully explains.
3. **Redundancy is intentional.** The holistic task will partially overlap with the criterion-specific tasks. This is a feature: if the profile learns that the holistic task correlates well with desired outputs, it can upweight it; if the criterion-specific tasks are more predictive, they can dominate instead.

The profile weights are the mechanism by which the function learns the right balance. Different training datasets might produce very different weight distributions — a coaching-oriented dataset might emphasize writing quality and specificity, while a match-prediction dataset might weight humor and warmth more heavily.
