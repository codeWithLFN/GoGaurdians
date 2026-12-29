# GoGuardian

**One Panic Button. All Responders. Faster Help.** is the product vision for a South African community-safety prototype.

GoGuardian is an Expo and React Native mobile application concept intended to help people find safety resources, contact trusted people, share location, and access contextual guidance. This repository contains the mobile client, not a deployed emergency dispatch network. **Do not rely on this prototype or its AI responses to summon emergency services.**

## Current repository scope

- Personal login, registration and password-reset screens, with a personal app and AI assistant in the main navigation.
- Personal safety screens and UI modules including family map, location sharing, reports, smart routes, profile and panic controls.
- Shared community alert, emergency contact and communication components.
- Client-side API services and optional AI integration; these require separate services and configuration. Live responder dispatch, USSD coordination, and production backend/database are not provided by this repository.
- Business authentication screens exist in a separate folder; they are not wired into the main navigation in `App.js`.

## Technology

Expo SDK 54, React Native 0.81, React 19, React Navigation, Firebase client SDK, Axios, Expo location/contacts/SMS, and React Native Maps. The package manifest and the local configuration are the source of truth for exact dependencies.

## Getting started

Install Node.js compatible with Expo SDK 54 and run from the repository root:

```bash
npm ci
cp .env.example .env
npm start
```

Configure only test services in the local `.env` using the supplied template; Firebase, maps, Gemini and external API settings may be needed depending on the flow. Never put production credentials in a client bundle; restrict client-visible keys and use server-side integrations for production. Some API code targets external services, so setting the template alone does not provide a working backend.

Use `npm run android`, `npm run ios`, `npm run web` or `npm run start:dev` for the corresponding Expo workflows. Native permissions and development builds may be required for some features. Device-level testing is necessary for contacts, location, SMS, and biometrics.

## Repository structure

| Path | Purpose |
|---|---|
| [App.js](App.js) | Navigation entry point |
| [PersonalUse/](PersonalUse/) | Personal screens, components and services |
| [BusinessUse/](BusinessUse/) | Business authentication screens |
| [components/](components/) | Shared UI |
| [docs/](docs/) | Folder guide and documentation |

See [folder structure](docs/folder-structure.md) for more details.

## Project vision and future work

The broader product concept was inspired by the challenges of coordinating emergency support, including support for people affected by gender-based violence. Its proposed future scope includes multi-responder coordination, USSD, integrated incident reporting, map-based safety awareness, and a dispatch dashboard. These are goals rather than confirmed integrations or commitments from responders.

This is a hackathon/development prototype. Validate delivery, access controls, emergency response arrangements, consent and location-data handling before any real-world use.
