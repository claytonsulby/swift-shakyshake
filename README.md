# swift-shakyshake

A SwiftUI iPhone app that makes Shakespeare style insults. Shake the phone to spin three columns of words into a new insult, then see the line each word comes from, its play and a quote, and send it by text message. Uses a Secretary Hand style font and SwiftUIX.

Active: 2020 to 2026.

## What's here

| Path | What it is |
| --- | --- |
| `momshake/Model.swift`, `Insult.swift` | The three insult word lists, each with its source quote, line and link |
| `momshake/ContentView.swift`, `MainOverlay.swift` | Main screen, the shake animation, insult details and the message composer |
| `momshake/Onboarding.swift` | First launch "Shake to begin" screen |
| `momshake/UIWindow+Shake.swift` | Turns the device shake gesture into a notification |
| `momshake/secretaryhandmodern.ttf`, `Font+Custom.swift` | The custom font |

To run it, open `momshake.xcodeproj` in Xcode and run the `momshake` scheme on an iPhone or simulator (use Device, Shake in the simulator).

## Status

Archived in December 2026 in a repo cleanup.
