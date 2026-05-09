# PeeKaboo API Key Setup

You cannot use someone else's Supabase or API keys. Create your own keys, paste them into `.env`, then restart the dev server.

## Minimum Setup For ChatGPT/Copilot-Style Answers

Start with this one key:

```env
NEXT_PUBLIC_GROQ_API_KEY=your_groq_key_here
```

Get it from the Groq console: https://console.groq.com/

This powers the top **AI Answer** card. The app now uses `llama-3.3-70b-versatile` for that answer.

## Google Search And Images

Needed for:

```env
NEXT_PUBLIC_GOOGLE_API_KEY=
NEXT_PUBLIC_GOOGLE_SEARCH_ENGINE_ID=
```

Official docs:
- Google API keys: https://cloud.google.com/docs/authentication/api-keys
- Google Programmable Search JSON API: https://developers.google.com/custom-search/v1/overview

Create a Google Cloud project, enable Custom Search JSON API, create an API key, then create a Programmable Search Engine and copy its Search engine ID.

## YouTube

Needed for:

```env
NEXT_PUBLIC_YOUTUBE_API_KEY=
```

Official docs: https://developers.google.com/youtube/v3/getting-started

Create a Google Cloud project, enable YouTube Data API v3, then create an API key.

## Reddit

Needed for:

```env
NEXT_PUBLIC_REDDIT_CLIENT_ID=
NEXT_PUBLIC_REDDIT_CLIENT_SECRET=
```

Create an app at: https://www.reddit.com/prefs/apps

Use a script/web app type, then copy the client ID and secret.

## RapidAPI Modules

Needed for Play Store, Quora, Facebook Ads, and X/Twitter modules:

```env
NEXT_PUBLIC_PRAPID_API_KEY=
NEXT_PUBLIC_QRAPIDAPI_KEY=
NEXT_PUBLIC_FRAPIDAPI_KEY=
NEXT_PUBLIC_XRAPID_API_KEY=
```

RapidAPI key docs: https://docs.rapidapi.com/docs/keys-and-key-rotation

You may use the same RapidAPI app key for all four if the subscribed APIs are available under the same RapidAPI account/app. Subscribe to the specific APIs used by each module, then paste the key into the matching variable.

## Run

```powershell
npm install
Copy-Item .env.example .env
npm run dev
```

After editing `.env`, always stop and restart `npm run dev`.
