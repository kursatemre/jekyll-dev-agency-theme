---
layout: case-study
title: "Balık Cepte: AI-Powered Fishing App"
client: "Balık Cepte (an OrionSoft product)"
category: "Mobile App"
tags: [React Native, Expo, Next.js, Claude AI, Cloudflare, RevenueCat, iOS, Android]
date: 2026-03-28
last_modified_at: 2026-12-08
featured_image: "https://i.hizliresim.com/iax850q.png"
project_url: "https://balikcepte.app/"
excerpt: "An AI-powered fishing app built and published by OrionSoft. Launched on 28 March 2026, it has passed 15,000 users and entered the top 20 of the Turkish App Store Sports category."
results:
  - value: "15,000+"
    label: "Users (December 2026)"
  - value: "Top 20"
    label: "Turkish App Store, Sports"
  - value: "~67%"
    label: "Lower AI cost per prediction"
technologies:
  - Expo / React Native
  - Next.js
  - Claude Sonnet (Anthropic API)
  - Cloudflare Workers
  - RevenueCat
  - Open-Meteo API
  - EAS Build
description: "OrionSoft's AI-powered fishing app: over 15,000 users, top 20 in the Turkish App Store Sports category, live on iOS and Android."
---

## Project Summary

Balık Cepte is an AI-powered fishing app for shore anglers. It is OrionSoft's own product: we handled every step ourselves, from idea and design to development, App Store and Google Play releases, user acquisition and the revenue model.

For a selected fishing spot, the app combines weather, sea, pressure and solunar data into an hour-by-hour catch score and delivers a personalised AI forecast with Claude. It launched on 28 March 2026, runs on iOS and Android, and passed 15,000 users by December 2026.

## Challenge

- **Personal forecasts, not generic advice:** Anglers want to know whether fish will bite at their own spot.
- **AI cost:** Every forecast is a language model call, so cost could grow quickly with the user base.
- **Retention:** Early analysis showed that most users never added their first spot.
- **Two stores, small team:** Shipping iOS and Android from one codebase with regular updates.

## Solution

### AI forecast engine

The forecast system runs on Claude Sonnet. It combines solunar periods, pressure trend, wind, waves and water temperature into a 0–100 score with an explained forecast for every hour of the day, and it also takes the user's own catch history into account. Prompt caching and model selection cut the AI cost per forecast by about 67%.

### A product simplified by data

When SQL analysis showed that a long sign-up flow was losing users, we shortened the 7-step onboarding and reduced the home screen to a score card, a map and an AI forecast button.

### Infrastructure

The app ships to iOS and Android from a single Expo / React Native codebase. The backend and data run on Cloudflare. Subscriptions are managed with RevenueCat through the App Store and Google Play, and user and revenue metrics are tracked in an access-restricted admin dashboard.

### Website and SEO

[balikcepte.app](https://balikcepte.app/) is a Next.js content site on Cloudflare that grows with species and region guides. Its guide pages were indexed by Google within two weeks of launch and started earning search impressions.

## Features

- Hour-by-hour catch score with a 7-day view
- AI catch forecast and AI chat guide powered by Claude
- Map, spot logging and heat map
- Photo-based catch logging with auto-filled details, plus tackle logging
- Lure and bait suggestions based on conditions
- Community catch feed, points, leaderboards and competitions
- Push notifications at high-score hours
- Legal size and fishing ban warnings
- Subscriptions and forecast packs

## Results

- Launched on 28 March 2026; over 15,000 users by December 2026
- Top 20 in the Turkish App Store Sports category
- Live on iOS and Android, earning revenue through subscriptions
- About 67% lower AI cost per forecast

## Store Links

- **App Store**: https://apps.apple.com/tr/app/balik-cepte/id6765955082
- **Google Play**: https://play.google.com/store/apps/details?id=com.balikcepte.app
- **Web**: https://balikcepte.app/
