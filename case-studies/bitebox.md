# BiteBox

**Cooking videos in, structured recipes out**

| | |
| --- | --- |
| **Status** | Archived |
| **Period** | 2024 |
| **Role** | Independent project |
| **Stack** | Go, SwiftUI, MongoDB, AWS Transcribe, OpenAI API, Docker |

## Summary

Cooking videos are not recipes. Ingredients flash on screen, measurements hide in captions, and instructions are scattered through the narration. BiteBox is a Go REST API and SwiftUI app that turn a video into ingredients, instructions, dietary tags and allergen warnings.

This is an earlier and smaller project than the others here. The part worth describing is one decision about avoiding work.

## Product decisions

**Give people the recipe, not a transcript.** The text of a video is still a mess to cook from. BiteBox separates ingredients from instructions so they can be used in a kitchen.

**Include what people check before cooking.** Dietary tags, allergen warnings, substitutions and serving sizes are part of the recipe, because they help decide whether to make it at all.

## Check for captions first

Transcribing audio is an extra external call that takes time and costs money. Many videos already have captions, so BiteBox looks for those first and uses AWS Transcribe only when there are none.

```mermaid
flowchart LR
    V["Cooking video"] --> Q{"Captions available?"}
    Q -- Yes --> T["Plain text"]
    Q -- No --> A["AWS Transcribe"]
    A --> T
    T --> L["LLM extracts<br/>structured recipe"]
    L --> D[("MongoDB")]
    D --> P["SwiftUI app"]
```

Both paths end in plain text, so the extraction step doesn't need to know where the text came from.

**Trade-off:** caption quality varies, and a poor caption track can be worse than a fresh transcript. I didn't record latency or cost figures, so I can't say how much the shortcut saved.

## Limits

Dietary tags and allergen warnings come from a language model reading a transcript. They can miss an ingredient that is shown but never mentioned, so they are a convenience and not safety information.

[Back to all case studies](../README.md)
