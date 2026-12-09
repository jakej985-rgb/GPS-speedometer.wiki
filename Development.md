# Development

## Code layout

`app/src/main/java/com/example/gpsspeedometer/`:

- `ui/`: Compose screens and view models. `main` holds the speedometer, `trips` the trip history and detail, `settings` the options, `map` the map and its tile sources, `components` the shared widgets, `theme` the colours.
- `speedlimit/`: the speed limit lookup, the cache and the diagnostics log.
- `location/` and `service/`: GPS updates and the foreground tracking service.
- `logic/`: trip recording and speed maths.
- `data/`: Room database, data classes and the settings store.
- `domain/`: shared models.
- `di/`: dependency wiring.

## Tests

Unit tests live in `app/src/test/`:

- `SpeedLimitRepositoryTest`: lookup, cache, retention and the clear action.
- `TripsViewModelTest` and `TripManagerTest`: trip recording and the trip list.
- `AppTileSourcesTest`: map tile sources.

Run them with `./gradlew testDebugUnitTest`.

## CI

- `ci.yml` has two jobs: **Run Unit Tests & Lint** and **Build Debug & Release APKs**. The second one signs the release build with a throwaway key, so a broken release path fails on the pull request.
- `Auto Version Bump & Release` calls `ci.yml` as its gate, then bumps the version and publishes a release. See [Release workflow](Release-Workflow).
- `main` is protected: a change lands through a pull request with green checks. See [Branches](Branches).
