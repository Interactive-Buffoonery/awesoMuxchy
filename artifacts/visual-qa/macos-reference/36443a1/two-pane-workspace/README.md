# Two-pane workspace on macOS

These four captures use the awesoMux macOS reference at `36443a141ce8e963938c380e59500ef086ac280d`. The disposable workspace is named Studio. Two local shells run in `/tmp`, with the right pane selected. Every frame is 1256 × 670 logical points and 2512 × 1340 pixels. The colors follow Catppuccin with a peach focus edge.

| Appearance | 296-point sidebar | 60-point rail |
| --- | --- | --- |
| Dark | [Expanded](macos-dark-expanded.png) | [Compact](macos-dark-compact.png) |
| Light | [Expanded](macos-light-expanded.png) | [Compact](macos-light-compact.png) |

An isolated AppKit host mounted the pinned production ContentView, workspace store, and Ghostty runtime. The native window stayed below the desktop with app activation disabled. It reported visible geometry to the terminal renderer so both shell surfaces could draw. ScreenCaptureKit captured only the host’s own window. Inactive macOS traffic lights reflect this setup. The fixture’s shell startup text was cleared before capture.
