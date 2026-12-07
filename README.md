# Cognitive Loaders — Final High-Fidelity Zoom Redesign

## Peer-review improvements

- Replaced the ambiguous **Start video / Stop video** control with **Turn camera on / Turn camera off**, a camera icon, accessible pressed state, and an explicit simulated preview on the user's video tile. No real camera or microphone permissions are requested.
- Replaced the vague **Meeting overview → What others can see** panel with a more scannable **Your meeting status** panel. Distinct camera, microphone, and screen-sharing icons plus explicit On / Off / Muted / Not sharing labels explain separately what others can see versus hear.
- Clearer screen sharing wording: **Audience preview** and **Start sharing** rather than jargon such as **Go live**.

## Other refinements based on usability findings

- Made **Request to join** visible on each noncurrent breakout-room card.
- Shows **Host room management** first when testing as host.
- Prevents duplicate room-transfer requests while a request is pending.
- Requires an explicit **Destination** when moving a participant, preventing accidental moves to their original room.
- Shows actual On/Off labels for screen-sharing settings and preserves selections when switching the source before starting.
- Updates Sarah's host label when the test role changes, to avoid showing two hosts.

## Test scenarios

1. In Participant mode, click **Record** and request recording permission.
2. Click **Turn camera on** and verify the local tile and right-side status row update. Turn it off.
3. Click **Share screen**, check the audience preview, set computer audio and notification preferences, then **Start sharing**. Switch the shared window without stopping.
4. Open **Rooms**, request to join Design, and view the pending request.
5. Select **Host** via the Test role dropdown. Open Rooms → Manage participant assignments, choose **Kamil**, choose **Design** explicitly, and move him.
6. Click **Reset demo** between sessions.

## Limitations

All camera, microphone, recording, AI, participant, and screen-sharing behavior is **simulated**.