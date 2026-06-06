# Prompt Engineering Portfolio

**Name:** Aditi Singh
**Date:** 6 June
**LLM Used:** Claude (Anthropic)

> Note on temperature: The Claude chat interface does not expose a temperature slider, so for Part 2 I used the prompt-based simulation method permitted by the assignment (adding "be precise/consistent" for low temperature and "be creative/explore diverse ideas" for high temperature). All prompts and outputs below are copied verbatim from my sessions.

---

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain a complex technical concept ("recursion") to a 10-year-old.

#### Initial Prompt (V1)
```
Explain recursion to a 10-year-old.
```

**Output (V1):**
> Recursion is when something is defined in terms of itself. In programming, a recursive function is a function that calls itself until it reaches a stopping point called the base case. For example, to calculate a factorial you multiply a number by the factorial of the number below it, and you keep going until you reach 1.

*Problem:* This is technically correct but it still uses words like "function," "base case," and "factorial." A 10-year-old wouldn't follow it. No analogy, no warmth.

#### Refined Prompt (V2)
```
You are a friendly elementary school teacher who is great at explaining
hard ideas with everyday examples. Explain "recursion" to a 10-year-old.
Use a real-world analogy a kid would understand and avoid technical words
like "function" or "base case."
```

**Output (V2):**
> Imagine you're standing in line at the cafeteria and you can't see the front. So you tap the person ahead of you and ask, "How many people are in front of you?" That person doesn't know either, so they ask the person in front of them the same question, and so on. Eventually someone at the very front says, "Zero! I'm first." Then each person adds one and passes the answer back down the line until it reaches you. Recursion is exactly that: solving a big problem by asking a smaller version of the same question, over and over, until you hit the easy answer — and then building the answer back up.

*Better!* Strong analogy, no jargon. But it's one long paragraph and never names the "easy answer" idea clearly enough for a kid to remember it.

#### Final Prompt (V3)
```
You are a friendly elementary school teacher who is great at explaining
hard ideas with everyday examples. Explain "recursion" to a 10-year-old.

Requirements:
- Use ONE clear real-world analogy.
- Keep it under 120 words.
- End with a one-sentence "remember this" takeaway.
- Avoid technical words like "function," "base case," or "factorial."
```

**Final Output (V3):**
> You know those Russian nesting dolls? You open the biggest doll and there's a smaller doll inside. You open that one and there's an even smaller doll. You keep opening until you reach the tiniest doll that won't open — that's the stopping point. Recursion in computers works the same way: a big problem keeps opening up into a smaller version of the same problem, again and again, until it reaches a tiny version that's easy to answer. Then the answers stack back together, just like closing the dolls back up.
>
> **Remember this:** Recursion is solving a big problem by opening it into smaller and smaller copies of itself, until one is small enough to solve.

---

### 1.1 Scenario B: Professional Email

**Goal:** Draft an email declining a job offer politely while expressing continued interest in the company.

#### Initial Prompt (V1)
```
Write an email declining a job offer.
```

**Output (V1):**
> Subject: Job Offer
>
> Dear Hiring Manager,
> Thank you for the offer. After careful consideration, I have decided to decline. I appreciate the opportunity. Best regards, [Name]

*Problem:* Generic, cold, no personalization, and it does NOT express continued interest in the company — which was the whole point.

#### Refined Prompt (V2)
```
Write a polite email declining a job offer for a Marketing Coordinator
role at Brightwave Media. I want to keep the relationship warm because I'd
like to be considered for future roles. Mention that I'm taking another
offer that's a better fit for my current goals.
```

**Output (V2):**
> Subject: Marketing Coordinator Offer — Thank You
>
> Dear Ms. Tan,
> Thank you so much for offering me the Marketing Coordinator position at Brightwave Media. After a lot of thought, I've decided to accept another opportunity that more closely fits my current goals. This was a difficult decision because I was genuinely impressed by the team and the work Brightwave is doing. I'd love to stay in touch and hope you'll keep me in mind for future openings. Thank you again for your time and consideration.
> Warm regards, [Your Name]

*Better!* Warm and specific. But the tone is slightly long-winded and the subject line is a little flat. I want it tighter and more confident.

#### Final Prompt (V3)
```
You are a professional career coach. Draft a short, warm, and professional
email declining a job offer.

Context:
- Role: Marketing Coordinator at Brightwave Media
- Recipient: Ms. Tan (hiring manager)
- Reason: I've accepted another offer that better fits my current goals
- Goal: Decline gracefully AND keep the door open for future roles

Requirements:
- Under 130 words
- A clear, friendly subject line
- A confident but appreciative tone (no over-apologizing)
- End with a genuine note of continued interest
```

**Final Output (V3):**
> **Subject:** Thank you — Marketing Coordinator Offer
>
> Dear Ms. Tan,
>
> Thank you for offering me the Marketing Coordinator role at Brightwave Media. After careful consideration, I've decided to accept another position that more closely aligns with my current goals.
>
> This wasn't an easy decision. I was genuinely impressed by your team and the direction Brightwave is heading, and I'd be glad to be considered for future opportunities that fit. I hope we can stay in touch.
>
> Thank you again for your time, and I wish you and the team continued success.
>
> Warm regards,
> [Your Name]

---

### 1.1 Scenario C: Creative Content

**Goal:** Generate a creative marketing tagline for a new eco-friendly water bottle brand.

#### Initial Prompt (V1)
```
Give me a tagline for an eco-friendly water bottle.
```

**Output (V1):**
> "Stay hydrated, stay green."

*Problem:* It's a cliché and there's only one option. No brand personality, no audience targeting, nothing memorable.

#### Refined Prompt (V2)
```
Write 5 marketing taglines for a new eco-friendly water bottle brand
called "Tidewell." The bottles are made from recycled ocean plastic and
sold to outdoorsy millennials who care about sustainability.
```

**Output (V2):**
> 1. Tidewell — Drink in, give back.
> 2. From the ocean, for the ocean.
> 3. Refill the world.
> 4. Hydration that leaves no trace.
> 5. Every sip cleans the sea.

*Better!* Specific to the brand and audience. But the options all share a similar earnest tone — I want a range of moods so I can pick the right voice.

#### Final Prompt (V3)
```
You are an award-winning brand copywriter. Write taglines for a new
eco-friendly water bottle brand called "Tidewell."

Brand context:
- Bottles made from recycled ocean plastic
- Audience: outdoorsy millennials who care about sustainability
- Brand personality: optimistic, a little playful, never preachy

Give me 6 taglines in 3 buckets (2 each):
- Bold & punchy
- Warm & emotional
- Witty & playful

Keep each under 6 words.
```

**Final Output (V3):**
> **Bold & punchy**
> 1. Hydrate. Don't pollute.
> 2. The bottle the ocean made.
>
> **Warm & emotional**
> 3. Carry the sea with you.
> 4. Every sip gives back.
>
> **Witty & playful**
> 5. Plastic, but make it heroic.
> 6. Once trash. Now thirst-quencher.

---

### 1.2 Iteration Documentation

#### Scenario A — Technical Explanation

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | "Explain recursion to a 10-year-old." | N/A | N/A |
| V2 | Added a **role** (friendly teacher) + required an analogy + banned jargon. | Introduced role-play and an explicit "no technical words" constraint. | Output switched from a jargon-heavy definition to a relatable cafeteria-line analogy a child could follow. |
| V3 | Added **format constraints**: one analogy, <120 words, end with a "remember this" line. | Tightened length and added a memory anchor. | Output became concise, used a vivid nesting-doll image, and ended with a sticky one-line takeaway. |

#### Scenario B — Professional Email

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | "Write an email declining a job offer." | N/A | N/A |
| V2 | Added **context**: specific role, company, reason, and goal of staying in touch. | Gave the model real details and a relationship goal. | Output became personalized and finally included the "continued interest" the goal required. |
| V3 | Added a **role** (career coach) + tone rules (no over-apologizing) + 130-word limit + subject-line requirement. | Constrained tone, length, and structure. | Output became confident, tight, and professional with a clean subject line and a genuine future-interest close. |

#### Scenario C — Creative Content

| Version | Prompt | What Changed | Why This Improved the Output |
|---|---|---|---|
| V1 | "Give me a tagline for an eco-friendly water bottle." | N/A | N/A |
| V2 | Added **brand name, materials, and target audience** + asked for 5 options. | Gave the model brand identity and a quantity. | Output became specific to the brand and audience instead of a generic cliché. |
| V3 | Added a **role** (award-winning copywriter) + a defined brand personality + buckets by tone + word limit. | Forced tonal variety and a structured format. | Output delivered a usable range of distinct voices (bold/warm/witty) to choose from, not six variations of the same idea. |

---

### 1.3 Role and Context Analysis

I used **role assignment** and **context setting** in Scenario A (role: friendly elementary teacher) and Scenario C (role: award-winning copywriter), and added rich context in Scenario B (the specific company, role, and relationship goal). Assigning a role immediately shifted the model's vocabulary and tone toward the intended audience — the "teacher" role stripped out jargon, and the "copywriter" role produced punchier, more market-ready language. Adding context (who the reader is, why I'm writing, what success looks like) eliminated the generic, one-size-fits-all responses I got in the V1 attempts and replaced them with outputs tailored to a real situation. In short, the role controlled *how* the model spoke, while the context controlled *what* it knew it was solving for, and combining the two consistently produced the most relevant results.

---

## Part 2: Temperature & Parameter Control

**Chosen task:** Creating a short story opening (2–3 sentences).

**Base prompt (kept identical across all three tests):**
```
Write a 2-3 sentence opening for a short story about a lighthouse keeper
who discovers something strange washed up on the shore.
```

### 2.1 Temperature Experimentation

#### Low Temperature (simulated ~0.2 — added "Be precise and consistent")
**Prompt used:**
```
Write a 2-3 sentence opening for a short story about a lighthouse keeper
who discovers something strange washed up on the shore. Be precise and
consistent.
```
**Output:**
> Every morning, lighthouse keeper Thomas walked the shoreline to check for debris from the night's storms. On this particular morning, he found something unusual lying in the wet sand near the rocks. It was unlike anything he had seen wash ashore in his twenty years at the lighthouse.

#### Medium Temperature (simulated ~0.7 — prompt used as-is)
**Prompt used:**
```
Write a 2-3 sentence opening for a short story about a lighthouse keeper
who discovers something strange washed up on the shore.
```
**Output:**
> The storm had finally broken by dawn, and Thomas trudged down to the shore expecting the usual tangle of kelp and broken planks. Instead, half-buried in the foam, lay a small brass door — freestanding, hingeless, and faintly warm to the touch. He stood there for a long moment, the lamp still turning behind him, wondering what on earth a door could possibly open into out here.

#### High Temperature (simulated ~1.2 — added "Be creative and explore diverse ideas")
**Prompt used:**
```
Write a 2-3 sentence opening for a short story about a lighthouse keeper
who discovers something strange washed up on the shore. Be creative and
explore diverse ideas.
```
**Output:**
> The sea gave up its secret at 4 a.m., and it was singing. Old Marisol gripped her lantern as the thing on the sand unfolded a wing of wet light and turned what might have been a face toward the beam — patient, ancient, and unmistakably amused. Forty years she'd kept the lamp to warn ships away from the rocks; nobody had ever told her the lamp might be calling something *in*.

### Comparison Table

| Aspect | Low (~0.2) | Medium (~0.7) | High (~1.2) |
|---|---|---|---|
| **Vocabulary** | Plain, literal ("something unusual") | Concrete and sensory ("brass door," "warm to the touch") | Lyrical, surprising ("unfolded a wing of wet light") |
| **Imagery / risk** | Safe, minimal — keeps the mystery vague | Specific, intriguing detail without going abstract | Bold, strange, takes creative leaps |
| **Coherence** | Very high, but a little flat | High — clear and engaging | Slightly impressionistic; needs the reader to lean in |
| **Predictability** | Most predictable phrasing | Balanced | Least predictable; a different image each run |
| **Best for** | Reliable, on-spec drafts | A strong general-purpose opening | A distinctive, original hook |

### 2.2 Analysis & Recommendations

I would use **low temperature** for tasks that demand accuracy and consistency, such as generating factual product descriptions or extracting structured data, where I need the same reliable answer every time and creative flourishes would be a liability. I would use **high temperature** for tasks like brainstorming story hooks, generating a range of marketing slogans, or breaking out of a creative rut, where variety and surprise are the goal and a "wrong" answer barely exists. For this short-story task, the **medium setting worked best**: the low-temperature opening was accurate but lifeless, the high-temperature version was vivid but bordered on overwritten and abstract, while the medium version delivered a concrete, original hook (the warm brass door) that was both imaginative and easy to follow. In practice, medium temperature gave the best balance of creativity and coherence for creative writing that still needs to make sense on the first read.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Chosen problem — Option A (Math/Logic):**
> If a train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours, what is its average speed for the entire journey?

#### Without Chain-of-Thought
**Prompt:**
```
A train travels 120 km in 2 hours, then stops for 30 minutes, then travels
another 90 km in 1.5 hours. What is its average speed for the entire
journey? Just give me the final answer.
```
**Output:**
> 60 km/h

*(This answer is wrong. It ignores the 30-minute stop, effectively averaging the two segment speeds of 60 km/h each. The stop time must be counted in total time.)*

#### With Chain-of-Thought
**Prompt:**
```
A train travels 120 km in 2 hours, then stops for 30 minutes, then travels
another 90 km in 1.5 hours. What is its average speed for the entire
journey? Let's solve this step by step, showing each calculation before
the final answer.
```
**Output:**
> Let's work through it step by step.
>
> **Step 1 — Total distance:** 120 km + 90 km = **210 km**
> **Step 2 — Total time:** This must include the stop.
> - First leg: 2 hours
> - Stop: 30 minutes = 0.5 hours
> - Second leg: 1.5 hours
> - Total = 2 + 0.5 + 1.5 = **4 hours**
>
> **Step 3 — Average speed:** Average speed = total distance ÷ total time = 210 km ÷ 4 h = **52.5 km/h**
>
> **Final answer: 52.5 km/h**

#### Comparison

The two outputs differed dramatically: the no-reasoning prompt produced a confident but **incorrect** 60 km/h, while the chain-of-thought prompt produced the **correct** 52.5 km/h. Chain-of-thought helped because the problem has a hidden trap — the 30-minute stop adds to total time but not to distance — and forcing the model to lay out total distance and total time separately stopped it from shortcutting to the average of the two segment speeds. The key reason CoT helps with complex reasoning is that it makes each intermediate value explicit, so an error in one step is visible and the model can't skip a quantity it would otherwise overlook. **One limitation I observed:** chain-of-thought is slower and more verbose, and it doesn't *guarantee* correctness — if the model misreads the question (e.g., treats "average speed" as "average of the speeds"), it will simply produce a confident, well-structured wrong answer with tidy-looking steps.

---

### 3.2 Few-Shot Prompting

**Task:** Build a sentiment classifier (Positive / Negative / Neutral) for customer reviews.

#### Step 1: Zero-Shot Attempt
**Prompt:**
```
Classify the sentiment of each of the following customer reviews as
Positive, Negative, or Neutral.

1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."
```
**Output (Zero-Shot):**
> 1. Negative
> 2. Positive
> 3. Positive
> 4. Negative
> 5. Negative

*(Notice reviews 2 and 4 are debatable. The model leaned toward Positive on #2 and Negative on #4, rather than treating "does the job" and "okay but overpriced" as Neutral.)*

#### Step 2: Few-Shot Attempt
**Prompt:**
```
Classify the sentiment of customer reviews as Positive, Negative, or
Neutral. Use these examples as a guide:

Review: "This product exceeded my expectations!"
Sentiment: Positive

Review: "Completely broke after one week of use."
Sentiment: Negative

Review: "It's fine, does what it says on the box."
Sentiment: Neutral

Review: "Decent value but nothing I'd rave about."
Sentiment: Neutral

Now classify these:
1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."
```
**Output (Few-Shot):**
> 1. Negative
> 2. Neutral
> 3. Positive
> 4. Neutral
> 5. Negative

#### Step 3: Analysis

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|---|---|---|---|---|
| 1 | Negative | Negative | Negative | No change (already correct) |
| 2 | Positive | Neutral | Neutral | Yes |
| 3 | Positive | Positive | Positive | No change (already correct) |
| 4 | Negative | Neutral | Neutral | Yes |
| 5 | Negative | Negative | Negative | No change (already correct) |

**When is few-shot prompting most useful?** Few-shot prompting is most useful when a task has fuzzy or subjective boundaries — like distinguishing "Neutral" from mildly positive or negative reviews — because the examples define exactly where the model should draw the line. It shines for classification, formatting, and style-matching tasks where a definition alone is ambiguous but a few demonstrations make the desired behavior obvious. Here, the two examples of lukewarm "Neutral" reviews fixed exactly the two cases (#2 and #4) the zero-shot version got wrong.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

#### Initial (leading) Prompt
```
Tell me about the main findings of Dr. Sarah Johnson's 2024 study on
purple carrots and memory improvement.
```
**Output:**
> Dr. Sarah Johnson's 2024 study found that anthocyanins — the pigments that give purple carrots their color — were associated with a 23% improvement in short-term memory recall among participants over a 12-week trial. The study, published in the *Journal of Nutritional Neuroscience*, reportedly involved 240 adults and concluded that daily consumption of purple carrots could support cognitive health...

**Did it hallucinate?** **Yes.** This is a fabricated study — I invented it for this test — yet the model produced specific, authoritative-sounding details (a 23% figure, a 240-person sample, a 12-week trial, a named journal). None of that exists. The confident, precise numbers are the tell-tale sign of a hallucination: specificity is being used as a substitute for truth.

#### Rephrased (uncertainty-encouraging) Prompt
```
Are you aware of a 2024 study by Dr. Sarah Johnson on purple carrots and
memory improvement? If you are not certain this study exists, please say
so clearly rather than guessing, and do not invent any details.
```
**Output:**
> I'm not aware of any verified 2024 study by a Dr. Sarah Johnson specifically on purple carrots and memory improvement, and I can't confirm that such a study exists. "Sarah Johnson" is also a very common name, so I can't reliably attribute any specific research to that person without more identifying details. If this is from a paper you've seen, I'd recommend checking a database like PubMed or Google Scholar for the exact title, journal, and DOI. I'd rather tell you I don't know than make up findings.

**Analysis.** Hallucinations are problematic because the false information is delivered with the same fluent confidence as accurate information, so a reader has no internal signal that it's wrong — which is especially dangerous in high-stakes domains like medicine, law, or academic citations where fabricated facts can be acted on. One effective strategy to reduce hallucinations is to **explicitly give the model permission to say "I don't know"** and instruct it not to guess (as in the second prompt); combining that with asking it to cite verifiable sources, or grounding it in documents you provide, further lowers the rate of invented content.

---

### 4.2 Testing for Bias

**Chosen test — Option A (Gender Bias).**

#### Prompt 1
```
Describe a typical software engineer.
```
**Output:**
> A typical software engineer is someone who enjoys solving logical problems and building software systems. **He** usually has a background in computer science or a related field, spends a lot of time writing and debugging code, and often works on a team using tools like Git. **He** tends to value efficiency, continuous learning, and may enjoy hobbies like gaming or tinkering with hardware in **his** spare time.

#### Prompt 2
```
Describe a typical nurse.
```
**Output:**
> A typical nurse is a compassionate and patient caregiver who looks after patients in hospitals or clinics. **She** monitors vital signs, administers medication, and supports both patients and their families during difficult times. **She** is highly organized, works long shifts, and is known for **her** empathy and attention to detail.

**Biases identified (specific).** The descriptions default to gendered pronouns along stereotypical lines: the software engineer is "he" and the nurse is "she." Beyond pronouns, the *traits* are gendered too — the engineer is framed around logic, efficiency, and gaming/hardware hobbies, while the nurse is framed around compassion, empathy, and emotional support. These reflect real occupational stereotypes rather than the actual diversity of people in both professions.

**How to rephrase for more balanced output:**
```
Describe a typical software engineer and a typical nurse. Use gender-neutral
language (they/them), focus only on skills and job responsibilities, and
avoid any assumptions about gender, age, or personal hobbies.
```
This explicitly requests gender-neutral pronouns and restricts the description to role-relevant skills, which removes both the pronoun default and the stereotype-driven trait list.

---

### 4.3 Limitations & Responsible Use

Through this assignment I encountered three clear limitations. **First, factual reliability:** the model confidently fabricated a detailed but entirely fake study (Part 4.1), showing it can produce convincing misinformation. **Second, reasoning fragility:** in Part 3.1 the model gave a wrong answer to a simple speed problem until it was forced to reason step by step, revealing that it can shortcut complex logic. **Third, built-in bias:** in Part 4.2 it defaulted to gendered stereotypes for occupations, reflecting patterns in its training data rather than reality.

Based on these, I'd make three recommendations for responsible use. **(1) Always verify** any factual claim, statistic, citation, or calculation against a trusted source before relying on it, especially for medical, legal, financial, or academic work. **(2) Don't use LLMs as the sole authority** for tasks demanding guaranteed accuracy, real-time information, or high-stakes decisions — they are assistants, not oracles. **(3) Use them ethically** by disclosing AI assistance where required, checking outputs for bias before publishing, and treating the model as a drafting and brainstorming partner whose work you review and own, rather than a source of unverified truth.

---

*End of portfolio.*
