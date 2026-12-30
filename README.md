# Goblin Heist test build

This is a test version, not the finished game. Expect bugs.

## Download

Get your file from **Releases** on the right side of this page.

| Computer | File |
| --- | --- |
| Windows 64-bit (Intel or AMD) | `GoblinHeist-Windows.zip` |
| Linux 64-bit (Intel or AMD) | `GoblinHeist-Linux.tar.gz` |

## Start on Windows

1. Unzip the whole file into a folder.
2. Open `GoblinHeist.exe`.
3. Windows may warn about an unknown app, because the game is not signed. Only go on if you got it from here.

## Start on Linux

```sh
tar -xzf GoblinHeist-Linux.tar.gz
cd GoblinHeist-Linux
./GoblinHeist
```

It needs a graphics card with Vulkan or OpenGL and an up to date driver. If it shows a black picture or does not start, try:

```sh
./GoblinHeist -force-glcore
```

The log is in `~/.config/unity3d/Goblin/Goblin Heist/Player.log`. Send that file if something goes wrong.

## Play together

1. Both players need the same version.
2. Pick **Play**, then **Play online**.
3. Paste the invite line the other player sent you and connect.
4. Make or pick a crew, press ready, and the leader starts.

Keep the invite private: it has the password in it.
