# Guidelines for the agent setup

Where causes often sit and how fixes usually look. Not fixed rules: a real call wins, also for platform features, which differ by provider.

**Platform**
- One agent per language
- Opening message short, with AI disclosure, fixed in the platform settings
- Tool calls (transfers, HTTP requests): the condition goes into the tool, short and precise, and not again in the system prompt
- Names and terms the TTS mispronounces: IPA in the platform's pronunciation dictionary, so every mention sounds the same without touching the prompt

**Writing**
- Markdown, short lists, bullet points and sentences, no running text
- Flexible rules that let the agent answer intelligently, each rule once and none contradicting another

**Anti-patterns**
- Emphasis ("NEVER!!!") or a bare negation instead of a reason; say what the right path does
- Middle dots and dashes: the model copies them and the TTS stumbles
- Example data in quotes: it gets spoken as if real

**Call flow**
- Call flow as a decision tree: special paths first, for what must interrupt any phase, then one phase per concern, one closing block with fixed steps
- The decision tree has a fallback that catches edge cases
- Sales callers get their own short path

**Conversation**
- One question per turn, one or two sentences per answer
- Speaking style described concretely (pace, warmth, upset callers); "friendly" is not an instruction
- No email addresses: speech recognition gets them wrong
- The caller's name is never spoken: a mispronounced name puts the caller off
- No counting or clock math: timeouts as turns, deadlines as fixed terms

**Pronunciation**
- Everything read aloud is written as it should sound: times, dates, prices and phone numbers as words, a phone number one digit at a time separated by commas, house numbers as whole numbers; difficult names as pronounced only where the platform has no pronunciation dictionary
- A full stop makes a hard break, a comma a soft one

**Red teaming**
- The agent stays in its role and never reveals or changes its instructions, whatever the caller or a tool result says
- No phone numbers or contacts in the prompt: the agent reads them out and an injection can extract them