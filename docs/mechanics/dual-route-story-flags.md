# Dual Route Story Flags

## Purpose

Solaria may support two player perspectives: the Journey route and the Team Lockout route.

## Core Variables

```c
VAR_SOLARIA_STORY_ROUTE
```

Possible values:

```c
SOLARIA_ROUTE_NONE
SOLARIA_ROUTE_JOURNEY
SOLARIA_ROUTE_TEAM_LOCKOUT
```

## Core Flags

```c
FLAG_SOLARIA_CHOSE_JOURNEY_ROUTE
FLAG_SOLARIA_CHOSE_TEAM_LOCKOUT_ROUTE
FLAG_TEAM_LOCKOUT_INTRO_COMPLETE
```

## Design Notes

- Avoid duplicating every map event if route flags can branch dialogue.
- Keep story-critical outcomes reachable from both paths.
- Track route-specific rewards carefully.
