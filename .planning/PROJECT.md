# What's Going On

## What This Is

A cross-platform hyperlocal social events app where people post spontaneous or planned events — BBQs, pickup games, parties, chill hangouts — and nearby users discover them on a Snapchat-style map or scrollable feed. Built mobile-first for iOS, Android, and web, targeted at young adults (18-30).

## Core Value

People can discover and join real social events happening near them right now.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Cross-platform app (iOS, Android, Web) — mobile-first
- [ ] User auth via phone number (SMS) with Google/Apple social login alternatives
- [ ] Event creation with title, description, photo, time + location, and optional category/vibe tags (BBQ, Sports, Party, Chill)
- [ ] Events can be public (anyone nearby sees them) or friends-only
- [ ] Host can set optional attendee cap per event
- [ ] Host can choose open RSVP or approval-required per event
- [ ] Snapchat-style map showing event dots with cover image — tap for preview card (photo, title, time, attendee count), tap again for full event page
- [ ] Scrollable feed of nearby events (sorted by proximity/time)
- [ ] Location-based discovery with configurable radius
- [ ] Push notifications for nearby events with user-controlled radius and frequency settings
- [ ] RSVP to events ("I'm coming") with quick message option
- [ ] Chill Meter rating system: after an event, attendees rate the host (1-5) and host rates attendees (1-5)
- [ ] Two profile ratings: host rating and attendee rating (averaged from all past events)
- [ ] User profiles showing both ratings, event history, and bio
- [ ] Follow model (follow anyone) + close friends (mutual acceptance required)
- [ ] Direct messages between users
- [ ] Group chat per event for attendee coordination
- [ ] Instagram-style bottom navigation bar

### Out of Scope

- Monetization / payments — not needed for MVP
- Event ticketing — adds complexity, defer to future
- Advanced moderation tools — basic reporting sufficient for MVP with friends
- Desktop-optimized layout — mobile-first, web is responsive mobile view
- Video/livestreaming — too heavy for v1

## Context

- MVP goal: functional app to put in friends' hands and validate the concept
- Codebase must be production-quality and extensible — will build toward App Store/Play Store publishing
- Mix of spontaneous ("BBQ in 2 hours") and planned events ("beach party this Saturday")
- Young adult audience means fast onboarding, visual-first design, casual tone
- Map is the hero feature — needs to feel as smooth as Snapchat Map

## Constraints

- **Platform**: Cross-platform framework (React Native / Expo or Flutter) — one codebase for iOS, Android, web
- **MVP scope**: Keep it lean enough to validate, solid enough to extend
- **Location**: Real-time geolocation required — needs background location handling on mobile
- **Backend**: Needs real-time capabilities for chat and notifications

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Phone + social login auth | Young adult audience expects fast onboarding, phone is primary identifier | — Pending |
| Follow + close friends model | Balances openness (discover strangers' events) with privacy (friends-only events) | — Pending |
| Optional attendee cap + per-event approval | Gives hosts full control without forcing complexity on casual events | — Pending |
| Chill Meter 1-5 dual rating | Simple enough to rate quickly, dual rating (host/attendee) creates accountability both ways | — Pending |
| Preview card on map tap | Keeps map browsing fast — don't lose the map context for every tap | — Pending |

---
*Last updated: 2026-03-01 after initialization*
