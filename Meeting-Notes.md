A central repository for meeting notes to land before they get parsed and/or get their own wiki page, discussion, etc.

# Solving Edge City Social Tech: Initial Roundtable Discussion
**These are notes and other artifacts from an initial roundtable discussion organized by Oshyan Greene at Edge Esmeralda 2025**
https://edge-esmeralda-2025.sola.day/event/detail/15116
Participant list can be referenced in the event link above.

## Audio Recording and Transcript
Provided by Andrea Gallagher
https://recorder.google.com/1f5546e4-5a11-4e41-ae29-b14177567b77

## Notes written by Oshyan Greene

Timour is thinking about a profile system in EdgeOS that could be accessed (API)

### Pain Points

#### Identity, Profiles, Intros, etc.

* Telegram does a bad job of handling intros, surfacing/organizing them, etc.
* More effective and well-incorporated system for suggesting connections?
* Knowing who has participated in what?
* Currently each system has their own, need to establish and agree on a single common identity provider that is high security, privacy preserving, and in control of the org and each attendee.

#### Chat

* Ephemeral chat mixed with potential long-term evergreen content, no way to pull the good stuff out, pollutes AI chatbot potentially
  * Coordination chat is ephemeral (e.g. who is giving who a ride, etc.)

#### Calendar

* Put a display in the lobby at the Hub that shows today's/current/ongoing events!

#### Social Layer

* Calendar connection to Google is wonky, doesn’t handle updates well, etc.
* Lack of integration with Eddie
* Native mobile app (one is available in early state)
* Distinction between everyday events and unique ones, either not effective or not consistently used
* Highlighted events take up top of screen real estate and make people miss *their* events/other events
* Need 12/24hr option
* Change layout to show spaces and overlap better?
  * It’s hard sometimes to figure out how to optimally schedule an event to avoid overlap with others as much as possible
* AI for scheduling desired events?
* Tagging in Social Layer is a bit suboptimal, semi-arbitrary tags/names, can only pick 3, unclear sometimes what tags are best
* Being able to subscribe to category, tag, or room based calendar? Maybe not.
* Adjust layout, remove tabs to reduce friction and make things more visible

Github repo has issues area for you to report stuff

### Other Pain Points and Issues

New user arrival experience, “what’s happening that I’d be interested/want to do”, how to reduce new person overwhelm

## Additional Notes

Ryan created a Google Cal sync with Social Layer where you can subscribe to your events

Jack has been trying to update Eddie’s intro message to help with new folks’ experience

Ryan created a mobile app for Social Layer

Concern about systems that provide utility (e.g. Discourse profiles), but are not a standard

Social Layer moving to implement BlueSky ident, available perhaps in July

Social Layer also considering adding a forum system with Event as well as non-event discussions

What does “Location” mean to Edge/while you’re at Edge? Distinguish between where you live/are from, where you are staying, etc? Ben Woosley was working on something in this area.

### Malcom

you could learn a lot from checking out how Lighthaven does their event, they have calendar, online app for connecting people with AI? Calendar shows you at a glance where open blocks are, which is helpful.

## Questions and Action Items

[] Ask World about privacy-preserving, progressive disclosure identity as a service

[] Who is the identity and profile provider and are they also the directory provider?

[] What are the acceptable conversation/discussion providers/tools

[] How best to plug into the org’s existing feedback mechanisms

[] How to continue this discussion and the overall efforts to improve things with org involvement, etc.

[] What is the customer base for this space and collection of systems as a whole?

[] What is the proper scope of EdgeOS, does it encompass “profiles” and “directory”, if not, what does?

# Meeting Discussion: Collective Intelligence, AI, Muse app, etc.
**This is a summary of key talking points, insights, etc. derived via Claude AI from an audio transcript provided by Jack Mielkie, recorded at an Edge Esmeralda 2025 event.**

## Participants/Speakers (incomplete list)

* Sam Gbafa
* Jack Mielki
* Andrea Gallagher (unconfirmed)

## Key Concepts & Tools
### Eddie (Telegram Bot)

* Community knowledge repository where members teach it information about local spots, events, etc.
* Simple text-based memory system that updates when explicitly instructed
* Integrated with Edge Esmeralda Telegram chat history for context

### Muse (AI Scribe App)

* Records and transcribes conversations with auto-generated summaries
* Creates shared knowledge vaults for community collaboration
* Features "Magic Library" that builds knowledge graphs from unstructured content
* Exports to Obsidian for visualization

### Knowledge Graph Approaches

* Obsidian-style: Human-readable, double-bracket linking, LLM-friendly
* RDF-style: More granular relationship mapping between entities but complex to navigate

## Core Ideas
**Collective Intelligence Architecture**: Building systems where individual contributions aggregate into community knowledge that benefits everyone.

**Ambient Data Capture**: Using AI to extract meaningful entities and relationships from natural conversations without manual structuring.

**Knowledge Synthesis Pipeline**: Record → Transcribe → Extract Entities → Build Connections → Make Searchable

## Questions Raised

* How easily can these systems adapt to new information and connections?
* What's the optimal balance between automated vs. manual knowledge curation?
* How do different knowledge graph structures affect usability?

## Philosophical Thread
One participant connected this to creating "altars for organizational spirits" - using external representations to channel collective energy beyond individual intentions. The AI systems serve as similar mediating structures for group intelligence.
##Technical Challenges

* LLM reliability in entity extraction
* Knowledge base persistence and accuracy
* Integration between different tools (bot, app, visualization)
* Handling contradictory or outdated information

No concrete action items were established, but the demonstration served as proof-of-concept for community knowledge capture workflows.