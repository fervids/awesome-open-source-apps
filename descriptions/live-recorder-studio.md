Live Recorder Studio is a Windows 10/11 desktop application for previewing and recording TikTok LIVE streams as local MP4 files. It can watch a list of tracked creators, start recordings automatically when they go live, and run several recordings at once. A built-in player, trim editor, optimizer, and repair tool work on local files; FFmpeg is bundled for conversion.

## Cookies and live detection

TikTok often reports accounts as offline when requests have no signed-in session. Before relying on live detection or auto-record, open the Cookies page (Alt+3) and use the built-in cookie helper to create a local cookie profile. It stores the session on your PC. Without cookies, checking may still work for some accounts, but detection is less reliable.

## Telemetry and privacy

Anonymous telemetry is on by default. It sends a random installation ID, app version, recording counts and durations, coarse hardware and error details, and the TikTok handles of creators you track. It does not send stream URLs, filenames, cookies, or recording content. You can turn it off in Settings -> Send anonymous telemetry, or set `TLR_TELEMETRY=0`. Turning it off deletes queued events on the PC and asks the collector to erase the installation record. Recordings and cookie profiles stay local.

## License and download

The source code is available under the MIT license at https://github.com/fervids/Live-Recorder-Studio. The installer and portable Windows zip are on the GitHub releases page, and the website is https://studio.ianlab.net.eu.org/.
