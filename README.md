# StoryKid

**Live demo:** https://naovich.github.io/storykid/

Personalized AI bedtime stories for kids, powered by xAI Grok. Enter your child's name, age, and favourite theme, and get a unique story in seconds.

## Screenshot

```
┌─────────────────────────────────────────────┐
│                   📖                        │
│              StoryKid                       │
│  Personalized AI bedtime stories for        │
│  your little one                            │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │  Grok API Key                       │   │
│  │  [xai-.....................] [Save]  │   │
│  │  Get your free key at console.x.ai  │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  Child's Name          Age                  │
│  [Emma          ]      5  ◄───────────►    │
│                        years old           │
│                                             │
│  Story Theme                                │
│  [🐾 Animals] [🚀 Space] [🏰 Fairy] [🗺️ Adv]│
│                                             │
│  [     ✨ Create My Story     ]             │
│                                             │
│  ─────────────────────────────────────────  │
│  StoryKid — Powered by xAI Grok             │
│  Made with Grok                             │
└─────────────────────────────────────────────┘
```

## How it works

1. Get a free API key at [console.x.ai](https://console.x.ai/)
2. Enter your child's name and age (2–10)
3. Pick a theme: Animals, Space, Fairy Tale, or Adventure
4. Click **Create My Story** — Grok writes a personalized 400–600 word bedtime story with a title, 4–5 paragraphs, and a moral
5. Copy or print the story for bedtime

## Features

- Story form: child's name, age slider (2–10), theme selector
- Story output: title, paragraphs, moral in a highlighted box
- Copy to clipboard and print-friendly view
- Grok API key stored in `localStorage` only — never sent to any server
- No build step, no server, no dependencies — single HTML file

## Grok API Key

1. Get a free key at https://console.x.ai/
2. Paste it into the **Grok API Key** field and click **Save**
3. The key is stored only in your browser — it goes directly to `api.x.ai`, never through any other server

## Tech

Single HTML file, vanilla JS, zero dependencies.

- API: `https://api.x.ai/v1/chat/completions`, model `grok-3`
- Direct browser → API calls

## License

MIT
