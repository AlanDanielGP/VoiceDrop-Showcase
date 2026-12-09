# VoiceDrop

[Live product](https://voicedrop.cloud) · [Alan Daniel Gómez Peña](https://github.com/AlanDanielGP)

Viewers send audio clips without creating an account. Streamers review them before playing them on air. I built the web application, upload flow, moderation queue, streaming overlay and payment integration.

**233 registered streamers** · **15,826 clips submitted**  
Cumulative product figures as of December 2026. Submissions count clips sent, regardless of playback.

## From browser to broadcast

```mermaid
flowchart TD
    V[Viewer] -->|Request upload URL| A[Next.js API]
    A -->|Presigned URL| V
    V -->|Upload audio directly| S[Amazon S3]
    A -->|Validate uploaded object| S
    A -->|Record valid submission| D[(MySQL via Prisma)]
    M[Streamer dashboard] -->|Review pending clips| A
    A -->|Deliver queued clips| O[Browser overlay]
```

### Why the upload and the submission are separate

Sending audio directly to S3 keeps file transfers off the application server. The trade-off is that uploading a file and creating a database record are separate operations. The backend checks the uploaded object before adding a pending clip to the dashboard and removes invalid uploads.

### Why approval and playback are separate

A streamer may approve several clips while speaking and play them later. The dashboard records the moderation decision independently of the overlay's playback queue.

```mermaid
flowchart LR
    P[Pending] -->|Reject| R[Rejected]
    P -->|Approve| A[Approved]
    A --> Q[Queued]
    Q --> O[Overlay playback]
```

This diagram summarizes the user-facing flow.

### Paid clips

I integrated Stripe so viewers can buy Drop Coins. Sending a paid clip costs one Drop Coin. The platform has processed real purchases.

## Implementation

| Area | Tools |
| --- | --- |
| Dashboard and overlay | React, TypeScript, Tailwind CSS |
| Application and API | Next.js App Router |
| Data and storage | Prisma, MySQL, Amazon S3, AWS SDK v3 |
| Payments | Stripe |

This public case study documents the design. The production source code and user data remain private.
