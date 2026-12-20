# RacingLaps

RacingLaps saves the laps you drive and shows them on [www.racinglaps.nl](https://www.racinglaps.nl): your sessions, lap times,
sectors, leaderboards per track and telemetry to compare laps.

This repository hosts the downloads of the RacingLaps desktop app, the collector that reads your game's
telemetry and sends it to RacingLaps.

## Supported games

| Game | How the collector gets the data | Runs on |
| --- | --- | --- |
| F1 23, F1 24, F1 25 | UDP telemetry over the network | Desktop app (Windows, macOS), Docker, Raspberry Pi |
| Assetto Corsa Competizione (ACC) | Shared memory on the gaming PC | Desktop app on Windows only |
| Assetto Corsa EVO | Shared memory on the gaming PC | Desktop app on Windows only |

ACC and AC EVO don't send telemetry over the network. The collector reads it from the game's memory, so it
has to run as the desktop app on the Windows PC you play on. Docker and the Raspberry Pi can't read these games,
not even Docker on the same Windows PC.

## Download

Get the latest version from the [releases](https://github.com/RacingLaps/racing-laps-telemetry-apps/releases/latest):

| File | For |
| --- | --- |
| `RacingLaps-win32-x64-<version>.zip` | Windows |
| `RacingLaps-darwin-arm64-<version>.zip` | Mac with Apple silicon (M1 and later) |
| `RacingLaps-darwin-x64-<version>.zip` | Mac with an Intel processor |

## Set up

1. Sign in on [www.racinglaps.nl](https://www.racinglaps.nl) and copy your API key from your account page (or use **Collector → Send API
   key** on the website).
2. Start the desktop app and paste the API key in its settings. Save.
3. Set up your game:
   - **F1 23 / 24 / 25**: in the game, open *Settings → Telemetry*, turn UDP telemetry on and enter the IP
     address and port that the app shows.
   - **ACC / AC EVO**: nothing to set in the game. Leave the **ACC / AC EVO** setting of the app on, and start
     the game on the same PC.
4. Drive. The app's status shows which game it receives and which session you're in.
5. On www.racinglaps.nl, pick your game at the top of the menu (F1 23, F1 24, F1 25, ACC or AC EVO) to see its
   sessions, laps and leaderboards.

## What you see per game

| | F1 | ACC | AC EVO |
| --- | --- | --- | --- |
| Sessions, laps, lap times | Yes | Yes | Yes |
| Sector times | Yes | Yes | No, the game doesn't report them |
| Telemetry (speed, throttle, brake, gear, …) | Yes | Yes | Yes |
| Leaderboards | Per track and session type | Per track, session type and car | Per track, session type and car |
| Other drivers in the classification | Yes | Only you | Only you |
| Car setup | Yes | No | No |
| AI difficulty | Yes | No | No |
| Flag lights (iFlag / WLED) and smart home webhook | Yes | Yes | Yes |

For ACC and AC EVO, out laps and in laps are kept in the session but left out of the leaderboards.

## Problems with ACC or AC EVO?

The app's settings page has a **Record 10 s sample** button in the ACC / AC EVO card. Press it while driving and
send the recording (in the app's `recordings` folder) with a description of the problem.
