# Verification

Verified matching GBDK builds and controller replays in PyBoy and the Cabinet core.

Expected SHA-256 is `be7abdb31cdbdf4a7e5bef747885ffc4f45f8ce44eb8ec3b0a7eae2be0cf1952`.

The progress, setback and retry routes start from power-on with PyBoy 2.7.0. Each pair in tests/traces.json contains held buttons and a frame count. An empty button string represents idle input. The check compares rendered RGB pixels against the captured frames listed in tests/keyframes.json. A changed ROM needs fresh evidence. Physical cartridge boot, controls and sound have not been tested.
