# Getting Even

**Your Even G2. Your voice.**  
The voice interface your glasses were missing.

A little less phone. A little more in view.

**[Explore Getting Even](https://www.actiwerks.com/getting-even/)** · **[Try the iPhone beta](https://testflight.apple.com/join/FNpWBtwq)**

## Your content, within speaking distance

Getting Even provides a lightweight voice OS for your Even G2: a consistent way to open content, move through it, capture information and ask AI.

Prepare a recipe, import a document or generate a collection with AI on your iPhone. Then put your phone away and read on your glasses, one manageable piece at a time. Say “next” to continue, “back” to revisit something, or “close” to return to the previous level.

The same voice interface lets you dictate notes, create reminders and have conversations with Gemini. Your iPhone and the Getting Even website provide convenient places to organize and edit your content.

Getting Even is an independent project by [Actiwerks](https://www.actiwerks.com), created by Pavel Lahoda. It is not affiliated with or endorsed by Even Realities.

## Try it on your glasses

You will need:

- **Even G2 glasses** and the **Even Realities app**, with the glasses connected.
- An **iPhone** with Getting Even installed.
- **Approved Even Hub developer access** to configure the AI Agent integration.
- An internet connection when using Getting Even on the glasses.

Getting Even currently connects through the **AI Agent configuration in the Even Realities app**. It does not appear as an Even Hub application tile.

### 1. Install Getting Even

[Join the TestFlight beta](https://testflight.apple.com/join/FNpWBtwq) and open the app. Getting Even creates your profile automatically.

### 2. Set up the glasses connection

Open **Profile → Connect Even G2** and follow the guide.

This includes obtaining the required access through [Even Hub](https://hub.evenrealities.com/login) and configuring the Agent URL and your personal Even Token in the Even Realities app.

Your Even Token belongs to your profile. Keep it private.

### 3. Add something to read

Create a collection in Getting Even, add an item and enter some text or steps. You can also import content instead of entering it manually.

Give the collection a name you can comfortably say aloud. Wait for it to synchronize, then invoke the configured AI Agent on your glasses and say the collection’s name.

A collection containing a single item opens that item directly.

### 4. Explore the voice interface

Use “next” and “back” to navigate, “close” to return, and “help” to discover the commands available at your current level.

The signed-in website also provides a command reference reflecting your available features and collections.

AI setup is optional. You can start using your own content without connecting an AI provider.

## A five-minute tour

**Follow something with your hands free.**  
Create a recipe collection with several steps. Open it on your glasses and move through the instructions by voice.

**Turn an idea into a collection.**  
Enter a prompt in a collection’s AI setup and configure the ChatGPT or Claude Shortcut. Run it from Getting Even, review the generated content and synchronize it to your glasses.

**Ask a question, then follow up.**  
Connect Gemini in the app and ask a question from your glasses. Read the answer in chunks, then continue the conversation. Saved contexts can tailor the answers—for example, turning Gemini into a language-practice partner.

**Capture something for later.**  
Dictate a note or create a reminder. Review and correct it on your iPhone or the web. Reminder notifications are available on the iPhone when you explicitly enable them.

## How it works

Getting Even separates preparing content from using it. The iPhone app handles editing, imports and configuration; the server maintains content and voice interaction state; the glasses present the information you ask for.

```mermaid
flowchart LR
    G["Even G2"]
    E["Even Realities app<br/>and voice / Agent service"]
    S["Getting Even server<br/>Commands · interaction state · content"]
    I["Getting Even for iPhone<br/>Prepare · edit · configure"]
    W["Getting Even website<br/>Desktop content and account access"]

    G <-->|"Voice interaction / display"| E
    E <-->|"Recognized commands / text replies"| S
    I <-->|"Content and settings sync"| S
    W <-->|"Account and content"| S

    classDef ge fill:#edf3ff,stroke:#0057ff,color:#172338;
    class S,I,W ge;
```

### Two complementary ways to use AI

**Gemini conversations** start on the glasses. Getting Even sends the question and applicable context to Gemini, then makes the response available through the usual reading commands. Follow-ups can include the recent conversation.

**ChatGPT and Claude Shortcuts** generate collection content from the iPhone. The result returns to Getting Even, where it can be reviewed, edited and synchronized for reading on the glasses.

```mermaid
flowchart LR
    subgraph Conversation["AI conversations on the glasses"]
        A["Glasses question"] --> B["Getting Even server"]
        B <-->|"Question, context and conversation"| C["Gemini"]
        B --> D["Answer split for glasses navigation"]
    end

    subgraph Preparation["AI-generated collections on the iPhone"]
        P["Collection prompt"] --> Q["Apple Shortcuts"]
        Q --> R["ChatGPT or Claude app"]
        R --> T["Result returned to Getting Even"]
        T --> U["Collection saved and synced"]
    end
```

These are different integration paths. The Shortcuts bridges use the provider apps on your iPhone; they do not connect those providers directly to the glasses. Provider availability, account requirements and access to current information depend on the service and integration you use.

### Designed around short voice interactions

- **Consistent navigation:** familiar commands work across different kinds of content.
- **Readable chunks:** longer text is divided into manageable pieces for the glasses.
- **Review before committing:** dictated content can be checked and corrected.
- **Preparation on the phone:** collections, notes and reminders support offline editing and synchronize when connected and the app can run.
- **Context that carries forward:** the server tracks where you are in an interaction, so navigation can remain brief.

### Possible future integration

The Even Realities Enterprise SDK is a possible future integration route for Getting Even. The current version uses the AI Agent connection described above; an Enterprise SDK version is not part of this release.

## Development and the Even Realities hackathon

Getting Even began as an independent project before the hackathon. Substantial development continued during the event, particularly around AI integration: adding ChatGPT and Claude through Apple Shortcuts to generate collections, and developing Gemini context handling for more useful conversations.

The submission brings these capabilities together with a voice-controlled interface for Even G2, an iPhone companion app and a hosted service. It uses the AI Agent integration rather than an Even Hub application tile.

An important goal of participating is to meet people who use the glasses in everyday life, gather practical feedback and explore how this interaction model could develop within the Even Realities ecosystem.

## Feedback and testing

Feedback from people with actual glasses is especially valuable. Does the voice interface feel natural? Are instructions comfortable to read? Where does recognition or navigation interrupt what you are trying to do?

Use **Feedback** in the Getting Even app or on the signed-in website to share your experience. If an interaction fails, the app also offers optional diagnostic recording, with an opportunity to review and edit the captured information before sharing it.

Please do not post personal tokens, private content or unreviewed diagnostic recordings in public issues.

## About this repository

This repository contains the public project overview, architecture and testing instructions for Getting Even. The application and server source code are not published here.

To try the hosted service, follow the setup instructions above. For the latest product information, visit **[Getting Even](https://www.actiwerks.com/getting-even/)**.
