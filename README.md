# VoiceDrop

[Visit VoiceDrop](https://voicedrop.cloud) · [About the developer](https://github.com/AlanDanielGP)

I built VoiceDrop so viewers can send audio clips to a live stream and streamers can decide what goes on air.

## A clip from two perspectives

**For viewers**, the starting point is a streamer's public page. They can submit audio without creating an account.

**For streamers**, a submission is a request to review a clip. They can decline it, or approve it and choose when to play it through their streaming overlay.

```mermaid
flowchart TD
    A[Viewer opens streamer page] --> B[Submit audio]
    B --> C{Streamer review}
    C -->|Decline| D[Keep off air]
    C -->|Approve| E[Ready to play]
    E --> F[Play on stream]
```

## Design decision

A streamer may want to accept a clip during a conversation but wait for a break to play it. Separating approval from playback gives the streamer control over both content and timing.

## My contribution

I developed the viewer page, streamer dashboard and browser overlay using TypeScript, Next.js and React.

This repository is a public product walkthrough. The application source remains private.
