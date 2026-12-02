# OneYaad

A community platform for Jamaicans in Canada. Choose a city, find staff-reviewed resources, see what’s happening nearby, and connect with neighbours through Asks and Offers.

**[Open OneYaad](https://oneyaad.ca/)** · [Ottawa guide](https://oneyaad.ca/ottawa/) · [Toronto guide](https://oneyaad.ca/toronto/) · [Android preview](https://oneyaad.ca/android.html) · [Web user guide](https://oneyaad.ca/user-guide)

![OneYaad landing page with the Ontario city selector and links to its city guides](screenshots/oneyaad-city-onboarding.jpg)

## Why I built it

Finding local help can mean searching across government websites, community groups, and event calendars. I built OneYaad to give people one place to start. Visitors can explore without an account. Members can post an Ask or Offer, respond privately, and suggest resources or events for review.

## Explore the Ottawa experience

1. Open [OneYaad](https://oneyaad.ca/), choose **Ottawa**, and select **Enter my Yaad**.
2. Open [Discover](https://oneyaad.ca/discover) to browse local resources and see which listings staff have reviewed.
3. Open [Events](https://oneyaad.ca/events) to browse upcoming gatherings, or [Connect](https://oneyaad.ca/connect) to see what neighbours are asking for or offering.

![OneYaad’s Ottawa directory on desktop, with topic filters and staff-reviewed resource cards](screenshots/oneyaad-ottawa-discover.jpg)

| Events on the mobile website | Gather in the native Android preview |
| --- | --- |
| <img src="screenshots/oneyaad-mobile-events.jpg" alt="Mobile OneYaad website with Ottawa event date filters, a festival flyer, and bottom navigation" width="270"> | <img src="screenshots/oneyaad-native-android.jpg" alt="Native OneYaad Android Gather screen with a Carivibe Street Festival listing" width="270"> |

The web screenshots were captured from the live site while signed out. The Android image is from the [official preview page](https://oneyaad.ca/android.html). Listings change over time.

## What I built

- **City-based discovery.** The selected city scopes browsing. A member’s home city governs where they can post and submit, so they can still explore another city.
- **Participation and review.** Guests can look up resources and events. Members sign in to post, respond, message, or submit listings. A staff review workflow supports the public directory.
- **Web and native Android experiences.** The responsive web client and native Android app use the same API. I also added accessibility checks for screen-reader, contrast, and voice-access workflows.

### Architecture

```mermaid
flowchart LR
    WEB[Blazor WebAssembly] --> API[ASP.NET Core API]
    ANDROID[Android · Kotlin and Jetpack Compose] --> API
    API --> DATA[(SQL Server)]
```

This repository contains the public case study and screenshots. OneYaad’s application source is maintained privately.

