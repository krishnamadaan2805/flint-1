# Recommendation System Behavior

This recommendation system is built for the college dating app backend and combines multiple scoring strategies to surface the best matches.

## Overview

The service returns top candidate profiles for a logged-in user by combining:

- Content-based filtering
- Collaborative filtering
- Behavior-based scoring
- Context-based scoring

The endpoint is:

- `GET /api/recommendations/:userId`

Query parameters:

- `page` (default `1`)
- `limit` (default `20`, max `50`)

## Candidate Generation

Candidates are filtered by:

- gender preference
- age range within ±3 years
- same college
- not the requesting user
- not already swiped by the user
- not already matched with the user

The system fetches a maximum of 200 candidates for scoring.

## Content-Based Scoring

Content score compares candidate profile attributes against the requesting user's profile:

- shared `interests`
- shared `personalityTraits`
- same `branch`

The score is computed with a lightweight overlap-based formula:

- `55%` interest overlap
- `30%` personality trait overlap
- `15%` branch match

## Collaborative Filtering

The system identifies users who liked the same profiles as the requesting user and boosts candidates liked by those similar users.

This is a simple co-occurrence model and does not require a heavy ML pipeline.

## Behavior-Based Scoring

Behavior score uses historical interactions to favor candidates who are:

- frequently liked by others
- frequently viewed by the requesting user

It computes a like ratio and interaction frequency, plus a small view-based boost.

## Context-Based Scoring

Context score uses location and profile context:

- distance: closer users receive a higher score
- branch boost: same branch adds a positive signal

Distance is normalized over a 50km radius.

## Final Scoring Formula

The final ranking score is a weighted combination:

- `0.35 * contentScore`
- `0.30 * collaborativeScore`
- `0.25 * behaviorScore`
- `0.10 * contextScore`

## Output Behavior

The endpoint returns recommended profiles sorted by final score.

Each recommended item includes:

- final `score`
- score `breakdown`
- profile payload with fields such as `name`, `age`, `gender`, `branch`, `year`, `interests`, `personalityTraits`, and `location`

## Behavior Notes

- If the requesting user does not have a profile, the endpoint returns an error.
- The system avoids repeated candidates by filtering out already swiped and matched users.
- The model is designed to scale with MongoDB queries and avoid O(n²) scoring through candidate prefiltering.

## Future Enhancements

Possible future improvements include:

- Redis caching for recommendations
- richer context signals like event attendance or online status
- decay of old interaction signals over time
- popularity adjustments for cold-start candidates
