# The Fortnightly

A news reader for the New York Times Top Stories API, written to practise clean architecture on Android: a domain layer with use cases, a repository that serves Room first and refreshes from the network, and Hilt for dependency injection.

![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)
![Hilt](https://img.shields.io/badge/DI-Hilt-34A853)
![Status](https://img.shields.io/badge/status-not%20maintained-lightgrey)

## Features

- Top stories from the NYT Top Stories API, cached in Room so the list loads offline
- Article detail, and the full story in an in-app WebView
- Bookmarks kept in the local database
- Navigation drawer with Home and Bookmarks

## How it's built

```
core/
├── data/        ArticleRepository + NetworkBoundResource (Room first, then network)
│   └── source/  RemoteDataSource (Retrofit) and LocalDataSource (Room)
├── domain/      Article model, IArticleRepository, ArticleUseCase / ArticleInteractor
├── di/          Hilt modules for network, database and repository
└── ui/          ArticleAdapter
home/ detail/ bookmark/   Fragments and ViewModels per screen
```

Kotlin · MVVM · Hilt · Room · Retrofit · LiveData · Navigation Component · Glide

## Running it

Get a free key at the [NYT Developer Portal](https://developer.nytimes.com/), put it in the `API_KEY` build config field in `app/build.gradle`, and run on API 21 or newer.

## Status

A one-week learning project from March 2021, not maintained since. It targets SDK 30, so expect to update Gradle and the libraries before it builds on a current Android Studio.
