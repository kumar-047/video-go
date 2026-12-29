# video-go

Makes videos and realistic 3D pictures, with music and sound, from short text files. For people and for AI agents.
This repository holds the downloads.

**Mac (Apple chip) and Linux:**

```sh
curl -fsSL https://github.com/kumar-047/video-go/releases/latest/download/install.sh | sh
```

**Windows**, in PowerShell:

```powershell
irm https://github.com/kumar-047/video-go/releases/latest/download/install.ps1 | iex
```

Then, in a new terminal:

```sh
video-go new hello
cd hello
video-go test
video-go run
video-go edit
```

It keeps itself up to date. `video-go update` gets a new version now, `video-go update off` stops updates by themselves.

You can also take a file from [Releases](https://github.com/kumar-047/video-go/releases/latest); its folder has a START.md.
Licenses of the parts are in the folder `licenses/`.
