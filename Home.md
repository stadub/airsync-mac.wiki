I’ve extended AirSync for macOS with improvements to wireless connectivity, keyboard input, audio routing, media controls, and Android mirroring. All seven feature PRs are merged into [the integration branch](https://github.com/stadub/airsync-mac/tree/integration/airsync-customizations).

1. **More reliable wireless connections**

   AirSync reuses an existing authorized wireless ADB connection before retrying outdated ports. Connection information follows the discovered device, without hardcoded addresses. Reconnection avoids unnecessary ADB resets, and scripted connection requests no longer block the main interface.

   ![Connection screenshot](https://github.com/user-attachments/assets/554068af-a4d8-4d9a-81d8-a874728d7e00)

   [PR #1](https://github.com/stadub/airsync-mac/pull/1)

2. **Keyboard input that follows the Mac**

   Typing inside the embedded Android view reaches the phone instead of the application list or search field. Both embedded and separate mirrors can follow the Mac’s keyboard layout, including switching between English and Russian. Key releases and modifier state are preserved across focus changes.

   ![Keyboard settings screenshot](https://github.com/user-attachments/assets/23f40a69-3fe6-45b6-a4fa-ebef2d53560b)

   [PR #2](https://github.com/stadub/airsync-mac/pull/2)

3. **Phone, Mac, or simultaneous audio playback**

   Added audio routing between **Phone**, **Mac**, and **Both**, with access from the menu-bar sound controls. Configurable buffering smooths wireless playback; a 200 ms buffer resolved the interrupted playback observed during testing.

   Audio changes reopen AirSync-owned separate mirror windows while preserving their launch settings. Closing a mirror cancels pending restarts, preventing an unwanted window from reopening. Wireless mirroring also includes stay-awake handling while the phone runs on battery.

   ![Audio routing screenshot](https://github.com/user-attachments/assets/e39af975-48fc-406c-b1ae-28f4def2e0dd)

   ![Audio settings screenshot](https://github.com/user-attachments/assets/23f40a69-3fe6-45b6-a4fa-ebef2d53560b)

   [PR #3](https://github.com/stadub/airsync-mac/pull/3)

4. **Live media progress and correct playback controls**

   Media notifications match the active player, display a live timeline, and update Play/Pause/Stop controls with playback state. Progress resets when the track changes. Richer Wi-Fi metadata takes priority over Bluetooth updates, and media commands are sent through one transport to avoid duplicate actions.

   ![Player shown above the separate phone window](https://github.com/user-attachments/assets/7e559aec-3a1f-4b20-901f-410fe6f8c696)

   [PR #4](https://github.com/stadub/airsync-mac/pull/4)

5. **Consistent menu-bar dismissal**

   The AirSync menu-bar panel closes through a repeated status-icon click, an outside click, Escape, or its explicit Close button. Fixed the timing issue that could immediately reopen the panel.

   ![Menu-bar screenshot](https://github.com/user-attachments/assets/8fe43e53-aaa7-4bdb-9a26-055271cf4743)

   [PR #5](https://github.com/stadub/airsync-mac/pull/5)

6. **A cleaner application grid**

   Application columns fit within the available width, including space for padding and the scrollbar. Tiles have consistent heights and readable two-line names. Natural alphabetical sorting provides stable ordering, and the bottom toolbar stays within the window.

   ![Application grid screenshot](https://github.com/user-attachments/assets/81a847c8-e8c9-4032-b7ea-498186de7607)

   [PR #6](https://github.com/stadub/airsync-mac/pull/6)

7. **Customizable controls across mirroring modes**

   Added configurable headers and navigation controls for embedded mirrors, separate phone windows, and desktop mirrors. Buttons can be shown, hidden, and reordered, with independent desktop layouts.

   Controls include battery status, sound, Now Playing, Wi-Fi connection details, file sharing, file browsing, notifications, and clipboard transfer. Navigation can include Back, Home, Recent Apps, notifications, Quick Settings, panel collapse, screen rotation, and sharing actions.

   The embedded Android image grows with its frame. AirSync remembers the last mirroring method per device and can restore it on reconnect. Mirror/Close state stays accurate, while video bitrate, maximum size, DPI, and window-position options are grouped into expandable settings.

   Separate windows have their own header and footer panels, accessible layout editors, and a phone-name drag area that keeps button clicks working.

   ![Separate phone layout](https://github.com/user-attachments/assets/0b3b2e3b-3891-4935-9784-0ee0e56b4557)

   ![Button editors](https://github.com/user-attachments/assets/7e559aec-3a1f-4b20-901f-410fe6f8c696)

   ![Larger embedded mirror](https://github.com/user-attachments/assets/2d7db298-f84f-4750-adce-01ef224c24ad)

   ![Desktop layout illustration](https://github.com/user-attachments/assets/767f7484-4d71-4357-9945-582365852d2c)

   [PR #7](https://github.com/stadub/airsync-mac/pull/7)

The implementation also received a structural cleanup: shared controls and editors, typed preferences, serialized mirror lifecycle handling, and continuously drained process output with bounded logs. Nine automated tests cover core behavior, preferences, layout persistence, and drag/button interaction.

The screenshots use AI-added red outlines where applicable. The desktop overview includes a reconstructed navigation footer to illustrate panel placement.
