## Visual Studio
1. Open WindBot.sln and build it.
2. Copy or link cards.cdb next to the exe.

## Mono (Linux and MacOSX)
1. Install [Mono](http://www.mono-project.com/) .
2. `xbuild /property:Configuration=Release /property:OutDir=windbot-exe`
3. Copy or link cards.cdb next to the exe.
4. If you got many CS0518 errors, try adding `/property:TargetFrameworkVersion="v4.5"` to parameteres.