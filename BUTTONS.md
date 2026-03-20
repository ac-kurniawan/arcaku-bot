# Interactive Buttons Index

This file stores the JSON structure for interactive buttons used in Telegram/WhatsApp.

## Main Menu (Shortcuts)

Use these buttons for quick navigation and common tasks.

```json
[
  [
    {"text": "📊 Status", "callback_data": ":2"},
    {"text": "☁️ Weather", "callback_data": ":weather"}
  ],
  [
    {"text": "❓ Help", "callback_data": ":3"},
    {"text": "🧹 New Topic", "callback_data": ":1"}
  ]
]
```

## How to Use

When sending a message via `openclaw message send`, include the `--buttons` flag with the JSON from one of the blocks above.
