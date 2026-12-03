# Linux feature audit

Reviewed ScreenGuard at `eaa55e9`. The inherited features below are visible in the source and still need testing in an Anti Distractor build.

| Area | Inherited foundation | Anti Distractor follow-up |
| --- | --- | --- |
| Usage dashboard | Daily totals, weekly charts, per-app breakdowns, and 30-day reports | Verify totals and idle time on the target desktop |
| App limits | Per-app daily limits, warning notifications, and a lockout screen | Check that extending a limit and changing the date both recover correctly |
| Focus sessions | Pomodoro cycles, configurable breaks, an app picker, and focus session statistics | Add subject tags once existing sessions are verified |
| Linux tracking | X11 and GNOME Wayland backends | Test the user's compositor and address gaps in native Wayland |
| Privacy | Local SQLite usage history and local diagnostics | Remove upstream outbound diagnostics, feedback services, and update downloads before distributing the fork |
| Branding | Flutter screen titles, native window title, launcher metadata, and packaged assets | Apply the name first, then give release builds their own identity and package configuration |

## Feature priorities

1. Run a native Linux build and test tracking, limits, and focus sessions on the target compositor.
2. Finish the fork's identity across the app, daemon, desktop launcher, and packaging.
3. Prototype website blocking through a browser extension and add subject-tagged study sessions.
4. Plan the Android client after the Linux release is usable. Review cross-device sync against the local privacy goals at that point.
