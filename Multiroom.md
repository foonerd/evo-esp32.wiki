# Multiroom

The player is a room of an Evo multiroom group: an Evo device elected as the group's source-host sends the room's audio over the network, and this player plays it in step with the other rooms. Nothing is configured on the card for it; the device announces itself and the group's source-host finds it.

## How a room joins

With the network up the player announces itself on the local network as `_evo._tcp` (mDNS), the same service every Evo device announces, with its **Evo id** in the record: a UUID derived from the chip, the same across boots, cards and reflashes. The `Evo id` row at the bottom of Settings shows it. On the Evo device that runs the group, add this id to the group as a member; the source-host dials the player on port 7331, and when the group plays, the player plays.

While a source-host is sending, the player's face shows the room: the title line says *Evo multiroom*, the artist line names the source-host and the album line the group, the status strip says *Evo room*, and the position counts from the moment the room began. The art square shows the name card. Whatever the queue was playing is held: when the source-host says goodbye, drops the connection or falls silent for five seconds, the room ends and the queue plays again from the start of the track it was on.

## The controls while a room plays

| Control | Does |
| --- | --- |
| Play / pause | Holds the room and resumes it; what arrived while held is dropped, so the room is back in step when it resumes rather than behind. |
| Next, Previous | Give the sink back to the queue: the room ends, the queue moves as asked, and this connection from the source-host is not granted the sink again. A new connection (the source-host restarting, or the group's source-host changing) is. |
| Volume | The player's own, as always. |

A room cannot be seeked.

## Timing

Each frame the source-host sends is stamped with the source-host's clock. The player plays a frame 200 ms behind its stamp, anchored on the first frame's arrival, which is what Evo's Linux receiver does, so a Linux room and this room land together. The player answers the source-host's clock probes every five seconds; the offset it measures is reported but not yet applied to the schedule, as on the Linux receiver.

## What crosses the wire

PCM, 48 kHz, 16-bit stereo, 20 ms a frame, 192 KB/s. The player offers the plane's binary frame format (`bin1`) in its handshake; a source-host of this version sends it, an older one sends the JSON envelope and the player decodes that too. The device never claims to be a source-host and never dials: the Evo election picks a group's source-host as the lowest device id among the members, and this player's id begins with `f` so it never wins that.

## What it costs the board

About 4.5 KB of internal SRAM at idle for the listener and the announcement, and the frames in PSRAM while a room plays. The mDNS responder runs in PSRAM.
