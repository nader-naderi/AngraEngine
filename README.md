# AngraEngine

A C#/.NET 7 game-engine architecture experiment using SFML.Net 2.5.0. Its key engineering goal was to separate reusable engine code from a sample game.

## Source structure

- `AngraEngine.sln`: solution containing two projects.
- `AngraEngine/`: engine project; the Game class manages a rendering window, events, timing, updates and drawing.
- `TheTestGame/`: sample game project with its own entry point and project reference to the engine.

The two-project split is important evidence of architectural intent. The historical commit explicitly notes unresolved communication between the engine and game after separation, so it is not presented as a completed SDK or verified runtime.

## Reproduce

With .NET 7 SDK and a GUI/native SFML environment, attempt:

```sh
dotnet restore AngraEngine.sln
dotnet build AngraEngine.sln
dotnet run --project TheTestGame/TheTestGame.csproj
```

The build and launch have not been run in this review; dependency and integration issues remain possible. See [MIT license](LICENSE).
