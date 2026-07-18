<img src="https://github.com/ivn-srg/prtf-ai-control-centre-android/blob/main/screenshots/logo_app.png" alt="Logo" style="width: 50px; height: 50px;"/>

# AI Control Centre Android

## Overview

This project is a local-first Android client for working with multiple LLM providers from one mobile workspace.

The app stores provider keys, projects, threads, messages, and a cached model catalog on the device. Network requests go directly to provider APIs without a separate backend server for the application.

The current version supports `OpenRouter`, `Groq`, and `SiliconFlow`, with streaming chat, model selection, A/B model comparison inside a thread, and provider quota diagnostics.

## Product Context

The idea came from a practical workflow problem: LLM usage often gets split between different providers, model catalogs, quotas, chats, and histories.

The app brings these flows into one local mobile workspace.

The app covers:
- connecting provider API keys
- organizing work by projects and threads
- chatting with selected models
- streaming assistant responses
- comparing two models on the same prompt
- saving the winning compare result back into the thread
- checking provider quota and diagnostic data
- keeping app data local to the device

## My Role

This was a solo project.

I handled:
- product idea
- user flow structure
- Android app architecture
- Jetpack Compose UI
- local storage
- API integration
- provider abstraction
- app-level technical decisions

## Gallery

<img src="https://github.com/ivn-srg/prtf-ai-control-centre-android/blob/main/screenshots/Screen_recording_20260502_200433.gif" alt="app demo" width="250">

<img src="https://github.com/ivn-srg/prtf-ai-control-centre-android/blob/main/screenshots/Screenshot_20260502_201123.png" alt="initialize screen" width="250"><img src="https://github.com/ivn-srg/prtf-ai-control-centre-android/blob/main/screenshots/Screenshot_20260502_194604.png" alt="projects screen" width="250"><img src="https://github.com/ivn-srg/prtf-ai-control-centre-android/blob/main/screenshots/Screenshot_20260502_194805.png" alt="project detail screen" width="250"><img src="https://github.com/ivn-srg/prtf-ai-control-centre-android/blob/main/screenshots/Screenshot_20260502_194920.png" alt="thread screen" width="250"><img src="https://github.com/ivn-srg/prtf-ai-control-centre-android/blob/main/screenshots/Screenshot_20260502_195019.png" alt="compare setup screen" width="250"><img src="https://github.com/ivn-srg/prtf-ai-control-centre-android/blob/main/screenshots/Screenshot_20260502_195112.png" alt="compare results screen" width="250"><img src="https://github.com/ivn-srg/prtf-ai-control-centre-android/blob/main/screenshots/Screenshot_20260502_195237.png" alt="settings screen" width="250"><img src="https://github.com/ivn-srg/prtf-ai-control-centre-android/blob/main/screenshots/Screenshot_20260502_195243.png" alt="provider diagnostics screen" width="250">

## Tech stack

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Material 3](https://img.shields.io/badge/Material%203-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white)
![Room](https://img.shields.io/badge/Room-0F9D58?style=for-the-badge&logo=android&logoColor=white)
![DataStore](https://img.shields.io/badge/DataStore-1A73E8?style=for-the-badge&logo=android&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-48B983?style=for-the-badge&logo=square&logoColor=white)
![OkHttp](https://img.shields.io/badge/OkHttp-24292F?style=for-the-badge&logo=square&logoColor=white)
![kotlinx.serialization](https://img.shields.io/badge/kotlinx.serialization-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![MVVM](https://img.shields.io/badge/MVVM-FF6D00?style=for-the-badge&logo=android&logoColor=white)
![Clean Architecture](https://img.shields.io/badge/Clean%20Architecture-263238?style=for-the-badge&logo=android&logoColor=white)

## Project architecture

The project uses `MVVM` and a feature-based Clean Architecture style.

The structure separates product flows from infrastructure layers so the app can keep provider integration, local storage, and UI screens maintainable as the workflow grows.

Architecture snapshot:

- `:app` handles the application entry point, top-level navigation, dependency wiring, `New Chat`, and `Model Picker`.
- `:core-model` contains domain models, repository contracts, route constants, shared error types, and provider enums.
- `:core-ui` contains the app theme, reusable Compose components, typography, spacing, and markdown rendering helpers.
- `:data-storage` contains Room entities, DAO objects, mappers, local repository implementations, DataStore preferences, secure key storage, and demo workspace seeding.
- `:data-network` contains Retrofit and OkHttp provider services, DTOs, mappers, and unified repositories for models, chat, compare, and quotas.
- `:feature-setup` contains the first-run provider setup flow.
- `:feature-projects` contains project list and project detail flows.
- `:feature-chat` contains thread UI, prompt sending, message history, and streaming assistant responses.
- `:feature-compare` contains the two-model comparison flow and winner persistence.
- `:feature-settings` contains provider key management, quota diagnostics, and local data controls.

## What I Did

I implemented the app end to end, including:
- first-run provider setup
- encrypted local API key storage
- Room-based local workspace with projects, threads, messages, and cached models
- model catalog loading with local fallback
- model picker for chat and compare modes
- streaming chat responses
- A/B compare flow for two models
- saving the selected compare result back into the thread
- provider quota and diagnostic snapshots
- settings flows for key management and local data cleanup

## What This Project Shows

This case is relevant for:
- API-driven Android development
- local-first mobile application architecture
- multi-provider LLM integration
- secure local handling of provider keys
- Jetpack Compose product UI
- B2B-style productivity workflows
- mobile tools for structured AI work

It also supports my positioning at the intersection of Android development, AI tooling, and workflow-oriented product design.

## Links

- **Project code**: The code is located <a href="https://github.com/AI-Control-Center-Mobile/Android-CCMobile">here</a>.
