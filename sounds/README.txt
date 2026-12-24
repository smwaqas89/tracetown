Drop-in sound slots
Put a recording here as <name>.wav and list the name in index.json, for example ["ocean","settle"].
Names: orbit, room, road, ocean, rack, draw, launch, contact, return, return-air, settle, settle-b.
Format: WAV, PCM 16 or 24 bit (or 32-bit float), mono or stereo, any sample rate. It is mixed to mono, resampled to 48 kHz and peak-normalised to -3 dBFS, then played at the same fader as the synthesised sound it replaces.
Loops (orbit, room, road, ocean, rack, return, return-air) must loop cleanly on their own.
