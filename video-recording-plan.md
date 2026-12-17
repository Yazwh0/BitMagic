# Plan: video and audio recording to MP4

## Status

Built on `video-capture` branches in worktrees under `C:\Documents\Source\BitMagic-video` (emulator, compiler, debugger, X16M, VSC, docs), uncommitted. Steps 1 to 6 are done, and the docs (step 7) apart from a changelog entry. Where the build differs from the plan below:

- **A callback, not an exit.** The core calls a `frame_done` function pointer at vsync (`Emulator.FrameDone` event) instead of returning `FrameDone` from `Emulate()`, so no run loop (X16D, X16E, tests) needed changing, and the debugger keeps `Frame_Count_Breakpoint` to itself. The asm saves every register and aligns the stack, so it suits managed code on either ABI. Not tried on Linux.
- **The state grew by 8 bytes at the end.** Snapshot files are now version 2; version 1 files are padded when read.
- **Two files then a mux, not pipes into one ffmpeg.** Video goes to ffmpeg's stdin, encoding to a temporary `.video.mkv`; the worker writes the audio to a `.audio.wav`; stopping muxes them into the MP4 (`-c:v copy`, AAC at 48kHz). No named pipes, so nothing platform specific, and a failure keeps both files. The emulator thread copies each frame's audio as well as its layers, so the ring buffer can't lap.
- **Dropped frames are repeated frames,** so the video keeps its timing. `VideoRecordingResult.RepeatedFrames` counts them.
- **Breakpoint actions became `.capturevideo`** (start, stop, call), a compiler debug action like `.debugload`. `call` uses a stack breakpoint (`RecordingManager.CallReturn`) on the slot the RTS lands on, never overwriting a step's, and checks every stack breakpoint hit, so a step out on the same slot still stops it. The `$9FB5` register was dropped: the emulator stays like the hardware.
- **Whole session wins:** while `wholeSession` is recording, `.capturevideo` is ignored. DAP and MCP stop still stop it.
- **Fixes on the way:** `CompileState.GetDebugData` numbered actions with its own per-compile counter while `DebugActionManager` is shared by the session, so any file after the first could point at the wrong action; it now uses the action's id. `HandleDebuggerBreakpoint` stopped after the first action on a line; every action now runs.
- **ffmpeg's stdin is always redirected.** The mux inherited X16D's stdin, which is the DAP channel, and ate requests sent while it ran.
- **The extension** gets `bm_videoRecording` events (start, stop, and finished with the file), shows a status bar button (camera, or red REC) and offers to open the MP4.

Measured: the emulator thread spends a median 0.58ms a frame in the hook (95th percentile 0.74ms), 3.4% of a frame. Unthrottled throughput with recording is within run-to-run noise.

Still to do: a changelog entry, trying it in VSCode itself, and Linux.

## Goal

Record the emulator's display and audio to an MP4, either:

- **for the whole session**: from launch until the debug session ends, set in the launch config; or
- **under fine control**: started and stopped by a `.capturevideo` debugger verb in the source, a VS Code command or the MCP.

No registers or other debug extensions the X16 program can see: the emulated machine stays like the hardware, and all control is from the debugger side.

Recording must not slow the emulation. The emulator thread does the minimum (copy a frame, queue it); compositing, encoding and disk writes happen on other threads.

## What exists

- `AudioRecorder` (`BitMagic.X16Emulator/AudioRecorder.cs`) already records on its own thread from the core's audio ring buffer, so it counts emulated samples and ignores mute, throttling and pauses.
- `ScreenRequestHandler.Render` (`BitMagic.X16Debugger/CustomMessage/LayerView.cs`) blends the six VERA layers into RGBA on the CPU, the same way the window does.
- `Vera.Frame_Count` and `Frame_Count_Breakpoint`: the core can already return to C# at the end of a given frame.
- Audio recording is wired through DAP (`startAudioRecording` / `stopAudioRecording`), X16M (`start_audio_recording`) and the extension; video follows the same path.

## Design

### Timing

Everything is timed in emulated time, never wall clock:

- video: one frame per VERA frame, 25MHz / (800 x 525) = 59.5238fps, given to ffmpeg as the rational `25000000/420000`;
- audio: samples from the ring buffer at 48828.125Hz.

Both come from the same clock, so they stay in sync whatever speed the emulator runs at, and nothing is recorded while it's stopped at a breakpoint. The recording starts on a frame boundary; audio starts from the sample written at that boundary.

### Getting frames off the emulator thread

The core runs inside `Emulate()` and only returns on events; the window samples `Display` asynchronously, so it tears. For a clean recording:

1. While recording, the core returns at each vsync with a new `EmulatorResult.FrameDone` (built on the `Frame_Count_Breakpoint` check, but a separate flag so it doesn't fight the debugger's own use).
2. The emulator thread copies the visible 640x480 of the six layers (about 7.4MB) into a pooled buffer, queues it, and goes straight back into `Emulate()`. A memcpy that size is well under a millisecond, against a 16.8ms frame.
3. The audio write position at that moment is queued with the frame, so the encoder knows exactly which samples belong to it.

Later optimisation if the copy shows up: double buffer `Display` and swap the pointer at vsync instead of copying.

### Recorder threads

```
emulator thread ──frame + audio pos──▶ bounded queue ──▶ composite thread ──RGB──▶ ffmpeg stdin (video)
                                                                 └──── audio samples ──▶ ffmpeg (audio pipe)
```

- **Composite thread**: blends the layers into 640x480 RGB (`Render` without the debug overlays), returns the buffer to the pool, writes to ffmpeg.
- **Audio**: read from the ring buffer by frame range, so it's exactly aligned to the video. The ring holds about 10.7s, far more than the queue will ever lag.
- **ffmpeg**: one process, raw video on stdin and PCM on a named pipe, `libx264 -preset veryfast -pix_fmt yuv420p` and AAC at 48kHz (it resamples from 48828). Output is fragmented MP4 (`-movflags +frag_keyframe+empty_moov`) so a crash still leaves a playable file.

**Back pressure.** The queue is bounded (default about 2 seconds, around 900MB if it fills). If it fills, the default is to **drop and count** frames so emulation is never slowed; the stop response reports the dropped count. A `"recordingLossless": true` option blocks the emulator instead, for when accuracy matters more than speed. Since time is emulated, blocking costs nothing in the recording itself.

**Scaling.** Default is 640x480. Optional `scale: 2` gives a nearest-neighbour 1280x960 inside ffmpeg (`-vf scale=iw*2:ih*2:flags=neighbor`), which video sites compress far better than 640x480 pixel art.

### ffmpeg dependency

ffmpeg isn't bundled (it's about 80MB, with GPL/LGPL terms). X16D looks for it on PATH or in an `ffmpegPath` setting, and gives a clear error if it can't find it. Audio-only recording stays as WAV and doesn't need it.

## Control

### Whole session (launch config)

```json
"record": {
    "path": "recordings/run-{date}.mp4",
    "scale": 2,
    "lossless": false
}
```

Recording starts before the first instruction runs and stops when the session ends: disconnect, terminate, or X16D shutting down. `{date}` and `{n}` placeholders avoid overwriting earlier runs.

### `.capturevideo` debugger verb

A bmasm directive, like `.debugload` and `.exception`. It emits no code: it attaches a debug action to the next line, so the X16 program and the emulated machine are unchanged.

```
    jsr init_scene
    .capturevideo start "intro.mp4"
main_loop:
    ...
    .capturevideo stop
```

- `.capturevideo start [filename]`: start a recording; the filename is optional, falling back to the launch config's `record.path` (with `{n}`/`{date}`), relative to the project.
- `.capturevideo stop`: finish the file.
- `.capturevideo call [filename]`: on the first line of a routine; records until that call returns (X16D's stack tracking spots the matching RTS), so one directive captures "this routine".

The recording begins at the next frame boundary after the line is hit.

How it fits what's there:

- **Compiler**: a new `DebugActionType.CaptureVideo` and `CaptureVideoAction` (in `BitMagic.Compiler/DebugAction.cs`), created by the directive through `DebugActionManager` exactly as `.debugload` does. The next emitted line gets `DebugConstants.DebugAction` and the action id in its debug data.
- **X16D**: one more branch in `HandleDebuggerBreakpoint` (`X16Debug.cs`). A line that only has a debug action already continues without stopping and never reaches VS Code as a breakpoint, so a user breakpoint on the same line still stops as normal.
- **Fix on the way**: that loop `break`s after a `DebugLoadAction` or `ExceptionAction`, so only the first action on a line runs. Make it carry on down the chain so `.debugload` and `.capturevideo` can share a line.
- **Settings stay in one place**: scale, lossless and so on come from the launch config `record` block; the directive only says when, and optionally where.

Other debug modes (Prog8, Oscar64 C) don't go through the bmasm compiler, so they'd need their own equivalent later (a pragma or a marker their mode reads); not part of this.

### Commands and MCP

- DAP `startRecording` / `stopRecording` (path, scale, lossless), returning path, frames, dropped frames, seconds.
- X16M `start_recording` / `stop_recording`, as with audio; useful for an agent capturing a test run.
- VS Code: "BitMagic: Start Recording" / "Stop Recording" commands and a status bar item showing the time recorded while it runs.

## Edge cases

- **Snapshots and rewind**: restoring a snapshot while recording jumps the frame count. Treat it as a cut: carry on recording from the restored state (the video simply jumps).
- **Reset / SMC power off**: keep recording; the frames are whatever the display shows.
- **Session ends unexpectedly**: drain the queue, close ffmpeg's stdin, wait for it to exit (with a timeout). Fragmented MP4 keeps whatever was written if that fails.
- **Two recordings at once**: not allowed. Starting when one's running is an error, except a `.capturevideo start` hit while recording, which is ignored (logged to the debug console).
- **`.capturevideo call` re-entered** (recursion, or an interrupt calling it): only the outermost call stops the recording.
- **Audio-only recording alongside**: independent, both can run.

## Steps

1. Core: `FrameDone` result and the record flag in the state; emulator tests for one return per frame and none when off.
2. `VideoRecorder` in BitMagic.X16Emulator: frame pool, bounded queue, composite thread, ffmpeg process and audio pipe. Tests that encode a few frames (skipped when ffmpeg isn't present).
3. X16D: run-loop handling of `FrameDone`, DAP requests, launch config `record`, end-of-session shutdown.
4. `.capturevideo` directive: compiler action, X16D handling, the action chain fix, `call` via the stack tracker; tests in the compiler and the debugger.
5. X16M tools, extension commands and status bar item.
6. Docs page and changelog.

## Measure before and after

Run a demo unthrottled with and without recording and compare frames per second. The target is under 5% slower with recording on (the copy plus one return from `Emulate()` per frame).
