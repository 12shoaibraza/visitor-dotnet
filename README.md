# visitor sign-in check for Windows .NET

Signs visitors into a building against a pre-approved list. Written in C#, targeting Windows .NET.

Reception captures a face, the match runs against expected visitors, and a badge prints on a hit.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Running it

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

Keep the engine files next to the built executable, or the service can't find them.

## Related

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Happy to take fixes — open an issue if something looks off.
