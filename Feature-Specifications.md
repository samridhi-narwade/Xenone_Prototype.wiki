# Feature Specifications

## 1. Passive Capture (Slack & Discord)
Team members react to important messages using a 📌 emoji.

### How It Works
1. Message is reacted with 📌
2. Bot captures text, sender, channel, timestamp
3. Message is embedded and stored in vector database
4. Bot confirms capture with ✅

### Why It Works
- Uses existing Slack/Discord behavior
- No context switching
- Metadata preserved for retrieval

---

## 2. AI-Powered Q&A with Confidence Scoring
Team members query knowledge using `/ask`.

### How It Works
- Semantic retrieval over captured messages
- AI answers generated only from retrieved sources
- Confidence score based on number of matching sources
- Source links provided for verification

### Confidence Examples
- **High confidence (3 sources):** Verified decision with citations
- **Low confidence (0 sources):** Explicitly flags missing knowledge

---

## 3. One-Click Exit Brief Generator
Automatically generates a structured handoff document.

### Includes
- Key decisions with reasoning
- Lessons learned
- Warnings and pitfalls
- Unfinished work
- Contacts and references

### Output
- Clean, structured PDF
- Generated via dashboard or slash command