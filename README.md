# AI-Powered Interactive Digital Library
## Product Concept, Functional Behaviour & Feature Specification

**Document purpose:** Product foundation and functional guidance for the development team and AI development agents.

---

# 1. Product Overview

## 1.1 What are we building?

We are building an AI-powered interactive digital library that transforms traditional book reading into a personalized, immersive and interactive experience.

A conventional digital library allows users to discover books and read their contents. Our platform goes further.

Readers should be able to:

1. Discover books across different genres.
2. Explore the world, characters, events, mysteries and deeper meanings of a book before reading.
3. Read the book through AI-adapted writing that matches their personal preferences.
4. View the relevant original passage behind any AI-adapted content.
5. Experience meaningful illustrations and AI-generated visual representations.
6. Ask questions about the story through an intelligent conversation assistant.
7. Adjust the writing style and individual passages whenever they want.
8. Continue reading without losing the story's continuity or their reading progress.

The central idea is to make the original story more accessible and engaging through AI without changing what the author actually wrote or intended.

## 1.2 Core product philosophy

The original book is the foundation of the entire experience.

AI is responsible for adapting the presentation, helping readers understand the story, exploring its content and enhancing the reading experience.

It must not independently rewrite the underlying story into a different narrative.

For example, suppose the original book describes a character entering an abandoned castle during a storm.

A reader who prefers immersive writing might receive a detailed atmospheric description. Another reader who prefers concise writing might receive a shorter, simpler description.

Both experiences must communicate the same scene, events and important details.

**The story remains the same. The way the reader experiences it changes.**

## 1.3 Initial content scope

The initial library can focus on public-domain books.

This gives us an opportunity to build and refine the reading experience using established literary works while maintaining access to their original source material.

---

# 2. Library Discovery

## 2.1 Purpose

The library is the starting point of the platform.

Readers should be able to browse books naturally, discover unfamiliar stories and open a dedicated exploration experience for each book.

## 2.2 Functional behaviour

The library should be organized into genres.

Examples:
- Fantasy
- Mystery
- Adventure
- Romance
- Science Fiction
- Horror
- Historical Fiction
- Classic Literature

Each book card should display:

- Book cover.
- Book title.
- Author.
- Genre.
- Short description.
- An option to explore the book.

Selecting a book opens its dedicated book exploration page.

## 2.3 Expected behaviour

The library should provide enough information to help readers identify books they may enjoy.

However, the library description should not replace the deeper exploration experience.

The book exploration page is where the AI begins investigating the actual contents of the selected book.

---

# 3. Intelligent Book Exploration

## 3.1 Purpose

Before starting a book, readers should have an opportunity to explore its interesting elements.

Instead of presenting only a conventional synopsis, the platform allows readers to investigate different dimensions of the book.

The experience should feel like discovering the world of a story rather than simply reading its description.

## 3.2 Exploration categories

The book exploration interface contains five primary categories.

### A. Explore the World

**Objective:** Help readers understand the environment and fictional world in which the story takes place.

The AI should investigate:

- Locations and geographical settings.
- Environments and landscapes.
- Architecture and important places.
- Cultures and traditions.
- Historical background.
- Social structures.
- Rules of the fictional world.
- Atmosphere and environmental characteristics.

For example, if a story takes place in a fictional kingdom, the exploration experience might introduce its important locations, the kingdom's environment, its culture and the characteristics that make the world interesting.

The AI should connect these discoveries to actual descriptions and events in the book.

### B. Meet the Characters

**Objective:** Introduce the people who shape the story.

The AI should investigate:

- Character introductions.
- Physical descriptions.
- Personality and behaviour.
- Motivations and goals.
- Relationships.
- Important dialogue.
- Actions and decisions.
- Character development throughout the story.

The exploration experience should help readers understand why a character is interesting and what makes their role important.

It should distinguish between information already revealed and information that belongs to later parts of the story.

### C. Explore the Journey

**Objective:** Give readers an understanding of the narrative journey without unnecessarily revealing its major surprises.

The AI should identify:

- Important events.
- Initial conflicts.
- Challenges faced by characters.
- Turning points.
- Major decisions.
- Connections between events.
- Changes in the direction of the story.

The result should communicate the nature of the journey and create curiosity about what happens next.

It should not become a complete chapter-by-chapter spoiler summary.

### D. Uncover the Mysteries

**Objective:** Highlight interesting unknowns, clues and unusual details within the book.

The AI should investigate:

- Unexplained situations.
- Recurring objects.
- Unusual character behaviour.
- Suspicious conversations.
- Hidden clues.
- Unanswered questions.
- Repeated symbols and details.
- Connections between seemingly unrelated events.

For example, if a character repeatedly mentions an unusual object, the agent should recognize that recurring detail and introduce it as something worth paying attention to.

It should not reveal the object's eventual significance in spoiler-free exploration.

### E. Explore Deeper Meanings

**Objective:** Help readers discover the ideas and concepts explored through the story.

The AI should investigate:

- Recurring themes.
- Symbols and metaphors.
- Character decisions that reflect deeper ideas.
- Contrasting situations.
- Important conversations.
- Repeated narrative patterns.
- Social, philosophical or emotional ideas expressed through the book.

The AI should connect its interpretations to actual events and passages.

It should distinguish an interpretation from an explicitly stated fact. It must not present a speculative interpretation as something the author definitively confirmed.

## 3.3 How the exploration agent should work conceptually

The agent must examine the book's actual content rather than generating generic introductions from its title or description.

For every exploration category, it should:

1. Understand what information the category requires.
2. Investigate relevant sections throughout the book.
3. Identify meaningful passages, characters, events or recurring details.
4. Connect related information that appears in different parts of the story.
5. Determine which discoveries are suitable to reveal without spoilers.
6. Present the discoveries in an engaging and understandable format.
7. Maintain a connection to the source passages supporting those discoveries.

The result should be a collection of meaningful discoveries, not an unsupported collection of AI-generated facts.

## 3.4 Exploration interaction

When a reader selects a category, the AI should provide:

- An engaging introduction to the selected topic.
- Interesting discoveries from the book.
- Relevant characters, events or details.
- Why the discovery is interesting.
- An invitation to explore or begin reading.

Readers should be able to move between exploration categories without losing the selected book context.

## 3.5 Spoiler handling during exploration

The exploration experience should default to spoiler protection.

For example, if a character is introduced early but their real identity is revealed much later, the initial character introduction must not expose that identity.

The AI should distinguish between:

- Information available at the beginning of the book.
- Information revealed progressively as the story develops.
- Information that belongs to future events.

A reader who has not started reading should not accidentally receive a complete explanation of the book's mysteries.

---

# 4. Immersive AI-Adaptive Reading

## 4.1 Purpose

This is the central feature of the platform.

Readers should experience a book through AI-adapted writing that matches their preferences while preserving the original narrative.

The interface should resemble an actual digital book rather than a conventional chatbot or scrolling document.

## 4.2 Reading interface

The reading interface should provide:

- A two-page book spread.
- Realistic page-turn interaction.
- Comfortable typography and spacing.
- Readable text.
- Integrated illustrations where appropriate.
- Access to reading controls and AI assistance.

The reader should be able to turn pages naturally and continue through the book.

## 4.3 AI writing adaptation

When preparing a page, the AI should understand the original passage and its surrounding story context.

It then presents the passage according to the reader's preferences.

Possible adaptation dimensions include:

| Dimension | Example |
|---|---|
| Vocabulary | Simple or advanced |
| Sentence structure | Short and direct or complex |
| Descriptive depth | Minimal or detailed |
| Tone | Neutral, emotional or atmospheric |
| Pacing | Fast-moving or slower |
| Dialogue | Natural or closer to formal literary expression |
| Emotional intensity | Subtle or expressive |
| Environmental description | Brief or immersive |

These preferences influence the presentation of the story.

They do not authorize the AI to change the story itself.

## 4.4 Rules for generating adapted content

The AI must preserve:

- The sequence of original events.
- Character identities and relationships.
- Character motivations and established personalities.
- Important actions and decisions.
- Important dialogue and its meaning.
- Clues, objects and recurring details.
- The cause-and-effect relationships between events.
- The emotional and narrative meaning of important scenes.

The AI may restructure sentences, simplify vocabulary, improve readability or expand descriptions based on information already supported by the source.

It must not:

- Invent a new event.
- Change who performs an action.
- Create a relationship that does not exist.
- Change the outcome of an event.
- Add unsupported dialogue.
- Reveal future events prematurely.
- Contradict established descriptions.
- Remove important clues merely to make writing shorter.

If the source is ambiguous, the adaptation should preserve that ambiguity instead of inventing an explanation.

## 4.5 View Original Context

Every AI-adapted page should retain a relationship with the relevant original book passages.

Readers should have an option to view the original context behind the content currently displayed.

For example:

The original passage contains a long description of a character entering a room.

The AI adapts it into a shorter, more readable paragraph.

The reader can select **View Original Context** and inspect the original passage that supports that adapted paragraph.

This interaction should:

1. Identify the relevant original passage or passages.
2. Display the source wording.
3. Preserve the source's position or reference in the book.
4. Allow the reader to return to the adapted reading page.

This is not a separate original-book reading mode.

The reader continues using the AI-adapted reading experience and accesses original passages whenever necessary.

A single adapted paragraph may correspond to multiple original passages, and a single original passage may support multiple adapted paragraphs. The relationship should not be assumed to be strictly one-to-one.

---

# 5. Dynamic Sliding Context Window

## 5.1 Purpose

The AI needs to understand previous story events before generating the next page.

However, the entire book should not have to remain in the active context throughout the reading experience.

We introduce a dynamic sliding context window to manage immediate story continuity and prepare upcoming reading content.

This feature has two connected responsibilities:

1. Use previous pages to generate the next page or spread.
2. Summarize completed pages that leave the window so their story information remains available later.

Both responsibilities are essential.

## 5.2 Understanding the window

Imagine a reader is currently viewing page 5.

A possible sliding window could contain:

- Previous pages: 2, 3 and 4.
- Current page: 5.
- Upcoming pages: 6, 7 and 8.

This is only an example. The actual window size and whether its units represent individual pages or two-page spreads can be decided during implementation planning.

The important concept is that the AI works with a limited, continuously moving section of the book.

## 5.3 Generating the next page

Suppose the reader is currently viewing page 5 and is about to turn to page 6.

Before generating page 6, the AI should understand the relevant preceding content.

It uses the previous pages inside the active window to understand:

- What has just happened.
- Which characters are present.
- What each character knows.
- What conversations have occurred.
- What objects or clues are currently relevant.
- What emotional or narrative situation the characters are in.
- What must continue naturally into the next page.

It then generates the adapted version of page 6 using the reader's current preferences.

The upcoming page must feel like a continuation of the previous page, not an independent piece of writing.

## 5.4 Background preparation

The reader should not have to wait for AI generation every time they turn a page.

While the reader is viewing the current spread, the AI should prepare the upcoming reading content in advance.

For example:

- Reader is viewing pages 5–6.
- The AI prepares pages 7–8.
- As the reader progresses, the AI prepares the next upcoming spread.

The objective is to make page turning feel immediate.

However, preparing upcoming pages must not cause their future information to leak into the content currently being read.

## 5.5 How the window moves

As the reader progresses:

1. The reader completes the current pages.
2. The window advances.
3. Newly relevant pages enter the active window.
4. Older completed pages leave the active window.
5. The information from those completed pages is summarized.
6. The window continues moving forward.

This is a continuous process throughout the book.

## 5.6 What happens to pages leaving the window?

Pages that leave the active window should not simply be discarded.

Their important story information must be preserved through progressive summarization and individual page information.

For example:

The reader has completed pages 1–10.

Pages 1–5 have already left the window and contributed to the previous story summary.

When pages 6–10 leave the window, their important information is added to that previous summary.

The updated summary now represents the story from pages 1–10.

This updated summary becomes part of the context used for generating later pages.

The purpose is to retain the story's accumulated history without keeping every previous page inside the active context.

## 5.7 Important distinction: generated versus read

The system must distinguish between:

- Pages already generated.
- Pages currently being viewed.
- Pages actually completed by the reader.
- Pages skipped by the reader.

A generated page should not automatically be considered read.

The reading progression and progressive story summary must respect the reader's actual progress.

This prevents the AI from assuming that the reader knows information from pages they have not visited.

---

# 6. Progressive Story Summary and Individual Page Information

## 6.1 Why this feature is necessary

The sliding window only contains a limited section of the story.

When the reader reaches page 200 or 350, the AI still needs to understand important events that occurred much earlier.

A progressive story summary maintains an accumulated understanding of the story as reading progresses.

However, a summary alone may not preserve every detail.

We therefore need to retain individual page or spread information as well.

## 6.2 Progressive story summary

The summary is updated continuously.

It is not a collection of unrelated summaries where the latest one replaces everything that came before.

Instead, each update combines:

- The previously accumulated summary.
- Important new information from the completed pages that have left the window.

Example:

| Reading progression | Updated summary covers |
|---|---|
| First completed section | Pages 1–5 |
| Next completed section | Pages 1–10 |
| Next completed section | Pages 1–15 |
| Later progression | Pages 1–20 |

The exact interval depends on the sliding window.

The summary should preserve important story developments, including:

- Events that have occurred.
- Character relationships and changes.
- Important decisions.
- Unresolved conflicts.
- Important objects and clues.
- Revealed information.
- Questions that remain unanswered.
- Relevant consequences of previous events.

It should represent the story as the reader has progressed, not include future events.

## 6.3 Individual page information

A cumulative summary may compress details.

For example, an unusual key may appear briefly on page 12 and become important on page 350.

The summary might retain that the key was discovered but lose its exact description, who discovered it or the circumstances of its discovery.

Therefore, individual page or spread information should remain accessible.

Each completed page or spread should retain useful information such as:

- Important events.
- Characters involved.
- Objects introduced.
- Important dialogue.
- Character actions.
- New clues.
- Changes in relationships.
- Relevant original passages.

This information allows the AI to investigate earlier sections whenever a specific detail becomes relevant.

## 6.4 How the two work together

Consider the reader reaching page 350.

The AI needs to generate the next page.

It first needs an understanding of the accumulated story, which is provided by the progressive summary.

Now suppose the next scene refers to an object introduced on page 12.

The accumulated summary may not contain enough detail about that object.

The AI should be able to retrieve the individual page information and corresponding original passage from page 12.

This gives us two complementary capabilities:

**Progressive summary:** Understand the overall journey of the story so far.

**Individual page information:** Recover specific details from earlier parts of the book.

The original source remains available as the final reference.

Neither the progressive summary nor individual page information should replace the original book.

## 6.5 When readers revisit or jump to earlier pages

If a reader revisits an earlier page, the platform should restore its previously generated content where available.

If the reader jumps to a distant page, the AI should not assume that the reader has experienced all intervening pages.

It should consider the actual reading history and use the relevant earlier information without exposing skipped future events.

The system should distinguish between the book's complete narrative and the reader's currently established knowledge.

---

# 7. Story Spoiler — Intelligent Story Conversation Assistant

## 7.1 Purpose

Story Spoiler is an intelligent conversation assistant that allows readers to ask questions about the book while reading.

It should understand the story rather than behave like a general chatbot that only knows the current paragraph.

Its purpose is to help readers investigate characters, events, clues, relationships and narrative connections.

## 7.2 What Story Spoiler should understand

Story Spoiler should be able to work with:

- The current reading position.
- The current adapted page.
- The relevant original passages.
- Previously completed pages.
- Progressive story summaries.
- Individual page information.
- The book's complete content when the selected spoiler setting permits it.

It should use the most relevant information to answer the reader's question.

## 7.3 Example interactions

**Question:** Why did the character behave strangely in this scene?

Expected behaviour:
- Examine the current scene.
- Investigate the character's earlier actions and conversations.
- Identify relevant information revealed so far.
- Explain the likely reason with supporting story context.
- Avoid revealing future information in spoiler-free mode.

**Question:** Have we seen this symbol before?

Expected behaviour:
- Search earlier story information for the symbol.
- Identify previous appearances.
- Explain where it appeared and the context in which it was introduced.
- Distinguish similar-looking but unrelated details.

**Question:** Why is this object important?

Expected behaviour:
- Investigate the object's introduction and previous appearances.
- Identify related events and clues.
- Explain its established significance.
- Respect the current spoiler setting.

**Question:** Does this character become important later?

Expected behaviour depends on the selected spoiler mode.

The assistant must not reveal future developments in spoiler-free mode.

## 7.4 Spoiler modes

### Spoiler-Free Mode

The assistant may use only information revealed up to the reader's current reading position.

It must not disclose future events, identities, explanations or outcomes.

### Hint Mode

The assistant may investigate later parts of the book but should provide limited hints.

It should guide the reader toward a discovery without directly revealing the complete answer.

### Full Spoiler Mode

The assistant may investigate the entire book and explain future events, hidden connections, character outcomes and the complete meaning of mysteries.

## 7.5 Separation from normal reading

Story Spoiler's spoiler permissions must not change the normal reading-generation rules.

For example, a reader may enable Full Spoiler Mode to ask about the ending.

That does not mean the next AI-generated reading page should include information from the ending.

The reading experience and the conversation assistant have different responsibilities and must respect their own information boundaries.

---

# 8. Adaptive Writing and Content-Level Adjustments

## 8.1 Purpose

Readers should not be locked into one writing style for an entire book.

Their preferences may change as they progress, and they should be able to modify the writing whenever they feel that the current presentation does not suit them.

This feature operates at two levels.

## 8.2 Global writing preferences

Readers can customize the overall presentation of the book.

Possible controls include:

- Writing tone.
- Vocabulary complexity.
- Sentence length.
- Descriptive depth.
- Narrative pacing.
- Emotional intensity.
- Dialogue presentation.
- Environmental descriptions.

For example:

A reader initially selects detailed, immersive storytelling.

After reading several chapters, they decide that the descriptions are too long and want faster pacing.

They change their preferences.

The AI should apply the new preferences to upcoming unread pages.

Previously generated pages should remain saved and unchanged.

If the reader explicitly wants earlier pages adapted again, they can request regeneration.

## 8.3 Specific passage adjustment

Global preferences are not enough.

Sometimes the reader may like the overall writing style but dislike one particular paragraph or scene.

The reader should be able to select a specific portion of AI-generated content and request an adjustment.

Examples:

- "Simplify this paragraph."
- "Make this dialogue more natural."
- "Reduce unnecessary descriptions."
- "Make the environment more immersive."
- "Explain this scene more clearly."
- "Make this less dramatic."
- "Keep the meaning but improve the sentence structure."

The AI should revise only the selected content unless the instruction requires a wider change.

## 8.4 Rules for passage modification

The revised content must:

- Preserve the original event.
- Preserve important facts.
- Preserve the intended meaning.
- Maintain consistency with surrounding paragraphs.
- Avoid adding unsupported details.
- Follow the reader's instruction.

A reader requesting simpler writing should not receive a changed story.

A reader requesting more immersive descriptions should not receive invented events or locations.

## 8.5 Preference consistency

When the reader changes global preferences, upcoming pages should use the new settings.

The platform should preserve which preferences were used for previously generated content.

This helps avoid unexpectedly changing pages that the reader has already experienced.

---

# 9. AI Visual Storytelling

## 9.1 Purpose

Books can contain illustrations, visual descriptions and scenes that readers may find difficult to imagine.

The platform should enrich the reading experience through original illustrations and AI-generated visual representations.

Visuals should be connected to the actual story rather than being random decorative images.

## 9.2 Two types of visual content

### A. Original book illustrations

Some books contain illustrations created as part of the original publication.

These should be preserved and displayed in their relevant positions.

The platform should respect the original artwork and its relationship with the text.

AI-generated illustrations should not unnecessarily replace original illustrations.

### B. AI-generated illustrations

When a book does not contain an illustration for a meaningful scene, the AI can generate one using the story's descriptions and context.

Possible visual subjects include:

- Characters.
- Locations.
- Environments.
- Important objects.
- Significant events.
- Major confrontations.
- Emotionally important scenes.

For example:

The text describes a traveller entering a dense forest and discovering an abandoned stone castle.

The AI can generate a visual representation of that moment using the established description of the forest, the castle and the scene.

## 9.3 Identifying when illustrations are useful

The AI should not generate an image for every page.

It should identify moments where an illustration adds meaningful value.

Examples:

**Character introduction:** A visual representation helps readers understand an important character.

**New location:** A landscape or environment illustration helps readers imagine the setting.

**Important event:** A scene illustration helps communicate a significant moment.

**Important object:** A visual representation helps readers recognize a recurring object or clue.

**Major confrontation:** A larger illustration can make an important scene more immersive.

The objective is to support the reading experience, not interrupt it.

## 9.4 Visual consistency across the book

One of the most important requirements is visual consistency.

If a character appears on page 10 and reappears on page 150, their visual identity should remain recognizable.

The AI should preserve established details such as:

- Physical appearance.
- Distinctive features.
- Hair and clothing where established.
- Recognizable accessories.
- Important environmental characteristics.
- Recurring object appearances.

If the source describes a change in clothing or appearance, the illustration should reflect that change.

If the source does not provide a particular visual detail, the AI may use a reasonable interpretation, but that interpretation should remain consistent across later illustrations.

Visual interpretation must never contradict explicit source descriptions.

## 9.5 Reader visual preferences

Readers should be able to customize how illustrations look.

Possible preferences include:

- Watercolor.
- Cinematic digital painting.
- Realistic representation.
- Artistic illustration.
- Illustration detail level.
- Frequency of visual content.

Where the book leaves room for interpretation, readers may also provide preferences about character or environment appearances.

These preferences should guide future illustrations without changing established story facts.

## 9.6 Visual integration with reading

The reading interface should support two presentation styles.

**Illustrated Book Layout**

Smaller illustrations appear naturally alongside the text, similar to a traditionally illustrated book.

**Cinematic Scene Layout**

Larger illustrations appear for significant scenes, sometimes occupying a substantial part of the two-page spread.

The platform should use both where appropriate.

A normal descriptive passage does not always need an illustration.

A major scene may benefit from a larger visual presentation.

## 9.7 Background visual preparation

Visual generation should be coordinated with upcoming reading content.

While the reader is viewing the current spread, relevant illustrations for upcoming scenes can be prepared in advance.

This should follow the same general principle as background text preparation.

The reader should not have to wait for an illustration after turning the page.

## 9.8 Visuals and story understanding

The visuals should remain connected to the original story.

For example, if the original text describes a ruined stone castle, the AI should not generate a magnificent golden palace.

If a character has already been visually established, a later illustration should respect that appearance.

The visual content is an interpretation of the book, not an independent source of new story facts.

---

# 10. Reading History and Persistence

## 10.1 Purpose

The reader's experience should continue across sessions.

When a reader closes the book and returns later, the platform should restore the previous reading experience instead of starting over.

## 10.2 What should be preserved?

The platform should retain:

- Current reading position.
- Pages actually read.
- Pages generated but not yet read.
- Skipped pages.
- Previously generated adapted content.
- Original passage references.
- Global writing preferences.
- Specific passage adjustments.
- Visual preferences.
- Generated illustrations.
- Reading progression and story summary.

## 10.3 Revisiting previously generated content

If the reader returns to a previously generated page, the saved version should be displayed.

It should not be unnecessarily regenerated.

This preserves consistency and prevents the reader from seeing a different version of the same page without requesting a change.

## 10.4 Changing preferences after returning

If the reader changes their writing preferences after returning to the book, those preferences should apply to upcoming unread content.

Previously generated content should remain unchanged unless the reader requests an adjustment or regeneration.

## 10.5 Reading progress and story memory

Only content that the reader has actually completed should be treated as completed reading history.

Pages that were generated in advance but never visited should not automatically be included as knowledge the reader has experienced.

Skipped pages should also be treated carefully.

The system must preserve the difference between the book's narrative progression and the reader's personal reading progression.

---

# 11. How the Features Work Together

The platform is not a collection of independent AI features.

The features should share a common understanding of the selected book while maintaining their individual responsibilities.

Consider the following example.

A reader opens a mystery novel.

### Step 1: Exploration

The reader selects Uncover the Mysteries.

The exploration agent investigates recurring clues, unusual objects and unexplained events throughout the book.

It introduces a few interesting discoveries without revealing their future explanations.

### Step 2: Beginning the book

The reader starts reading.

The platform presents the first two-page spread using the reader's selected writing preferences.

Relevant original passages remain accessible through View Original Context.

### Step 3: Continuing the story

As the reader progresses, the sliding context window maintains immediate story continuity.

The AI prepares upcoming pages while the reader is viewing the current spread.

### Step 4: Preserving previous information

Completed pages leave the active window.

Their important information contributes to the progressive story summary.

Individual page information remains available for recovering exact earlier details.

### Step 5: Visual storytelling

An important character appears.

The platform presents a relevant illustration.

When that character appears again, the visual representation remains consistent.

### Step 6: Reader adjustment

The reader finds a paragraph too descriptive.

They select it and ask the AI to simplify it.

The AI revises that passage without changing the underlying scene.

### Step 7: Story conversation

The reader notices an unusual symbol and asks Story Spoiler whether it appeared earlier.

The assistant investigates previous pages and explains its earlier appearances.

Its answer follows the reader's selected spoiler mode.

### Step 8: Returning later

The reader closes the book.

When they return, the platform restores the previously generated pages, visual content, reading position and preferences.

The story continues from where the reader left off.

---

# 12. Functional Rules and Expected AI Behaviour

These rules define the expected behaviour of the product across all features.

## 12.1 Original-source integrity

The original book is the authoritative source.

Adapted text, exploration results, illustrations and conversation answers must not contradict established source information.

## 12.2 Grounded answers

The AI must distinguish between:

- Information explicitly stated in the book.
- Information inferred from multiple passages.
- Interpretations of themes or character behaviour.
- Information that is unknown or ambiguous.

It should not present guesses as confirmed facts.

## 12.3 Story continuity

Events, characters, objects and relationships must remain consistent across generated pages.

The AI should consider relevant earlier context before adapting a new passage.

## 12.4 Spoiler boundaries

Normal reading and spoiler-free exploration must respect the reader's actual progress.

Story Spoiler may access future content only according to its selected spoiler mode.

## 12.5 Reader preference boundaries

Reader preferences can change the presentation of the story but cannot authorize changes to its established facts or events.

## 12.6 Content preservation

Previously generated pages and illustrations should remain available.

A preference change should not silently overwrite the reader's existing experience.

## 12.7 Context preservation

The sliding window, progressive summary and individual page information must work together.

The AI should not depend exclusively on the current page or exclusively on a compressed summary.

## 12.8 Visual consistency

Illustrations must respect established character, location and object descriptions.

AI-generated visual interpretations should remain consistent across the book.

## 12.9 Reading-progress awareness

The system must distinguish between generated, viewed, completed and skipped content.

It should not assume that the reader knows everything the AI has generated.

---

# 13. Feature Boundaries and Responsibilities

The following distinctions are important for the development team.

| Feature | Primary responsibility |
|---|---|
| Library Discovery | Help readers discover books |
| Book Exploration | Investigate and introduce interesting elements of a book |
| AI-Adaptive Reading | Present the original story in personalized writing |
| View Original Context | Show the original source passages behind adapted content |
| Sliding Context Window | Maintain immediate context and prepare upcoming pages |
| Progressive Story Summary | Preserve accumulated story understanding |
| Individual Page Information | Recover specific details from earlier pages |
| Story Spoiler | Answer questions and investigate story details under spoiler controls |
| Adaptive Writing | Adjust global writing preferences and individual passages |
| AI Visual Storytelling | Enrich reading with relevant, consistent illustrations |
| Reading History | Preserve the reader's content, preferences and progression |

These features should cooperate, but their responsibilities should not become confused.

For example:

- Book Exploration creates curiosity before reading.
- Story Spoiler answers questions during reading.
- AI-Adaptive Reading generates the reading content.
- Progressive Story Summary maintains accumulated narrative context.
- View Original Context provides access to the author's original wording.
- AI Visual Storytelling enriches the presentation without changing the story.

---

# 14. Expected End Result

The finished product should feel like an intelligent digital library rather than a conventional e-book reader with a chatbot attached.

Readers should be able to explore a book before reading it, experience its story through personalized writing, visualize meaningful scenes, investigate its mysteries and ask questions whenever they need help.

The AI should understand the book as a connected narrative rather than treating every page as an isolated piece of text.

It should preserve the reader's progress, remember important story information, maintain visual consistency and respect the boundaries of the original book.

## Final Product Definition

**An AI-powered interactive digital library that transforms traditional book reading into a personalized and immersive experience through intelligent book exploration, adaptive storytelling, context-aware visual representation and a spoiler-aware story conversation assistant.**

The original book remains the source of truth. The AI adapts the experience around the reader, making the story more accessible, engaging and interactive without losing its identity.

---

# 15. Guidance for the AI Development Team

Treat this document as the product's functional foundation.

Before proposing an implementation, understand the purpose and boundaries of each feature.

When working on any feature:

1. Identify the reader problem it is intended to solve.
2. Understand the expected reader interaction.
3. Identify what information the AI needs to understand.
4. Define what the AI should produce or preserve.
5. Consider how the feature interacts with the rest of the platform.
6. Respect the original book and the reader's progress.
7. Identify situations where the feature could produce incorrect, contradictory or unwanted results.
8. Ensure that the final behaviour follows the product principles in this document.

Do not reduce the platform to a summarization system, a generic RAG chatbot or a simple AI paraphrasing tool.

The core product is the complete reading experience: exploration, personalized narrative, story continuity, visual storytelling, intelligent conversation and reader-controlled adaptation.

**Architecture, models, databases, retrieval strategies, agent orchestration and implementation decisions are separate planning stages. They should be discussed after the team has a shared understanding of this product specification.**
