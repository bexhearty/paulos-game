# SF Street Race

Drive anywhere you like around a cartoon San Francisco. You play the police now, so no one chases you.
Explore, collect coins and call in backup.

**2 player online (co-op):** pick your vehicle, tap 👥 2 PLAYER ONLINE, and agree on a passcode (4+ letters or numbers). One player taps HOST A GAME and types it, then the other taps JOIN A GAME and types the exact same passcode. Only devices with the same passcode can play together. You share the same city, see each other on the map (cyan dot) and work together: either of you can catch speeders (one shared count) and call backup. The host's device runs the cops and traffic, so the host should keep the game open. The passcode is scrambled before it's used, so it's never sent anywhere as typed, but pick something hard to guess. Online play loads [PeerJS](https://peerjs.com) (only when you tap 2 PLAYER) and uses its free public server to connect the two devices. It may not work on every network.

**Speeders:** two cars race around the city and show up as flashing **red dots** on the map while they're speeding (they slow down for a few seconds now and then). Catch one by staying right next to it for a moment. It pulls over and you score a catch.

**Play:** https://bexhearty.github.io/paulos-game/

## Controls
- **iPad / touch:** joystick bottom-left. In the 3D views: up = go, down = brake/reverse, left/right = steer. In the map views: point it where you want to go.
- **Computer:** ↑ gas, ↓ brake/reverse, ← → steer (or WASD). P = pause, M = mute, C = change camera view.
- **Camera views** (📷 button or C): **3D Chase** (behind your car, the default), 3D Sky, 3D Driver seat, Top down map, City map.

3D uses [three.js](https://threejs.org) r128 (MIT), included as `three.min.js`.

**Jump:** tap JUMP (or press Space) to hop over traffic and other cars.

**Rocket car:** the fastest vehicle. Tap 🚀 (or press B) to blast off; it recharges in a few seconds.

**Fighter jet:** drive it on the road, get up to takeoff speed, then tap TAKE OFF (or Space). In the air it flies like a real plane: up/down sets the throttle (it stays where you leave it), left/right banks the wings to turn, and ▲ / ▼ (or E / Q) pitch the nose to climb or dive. Fly too slowly and you'll stall. Tap LAND to glide down gently (come in too steep and it's a hard landing). Formations of jets also fly over the city every so often.

**Hidden coins:** 45 gold coins are hidden around San Francisco, Marin and Mill Valley. Some are on the road, some float in the air (jump!), and some sit on rooftops and towers where only the fighter jet can reach them.

**Mill Valley:** cross the Golden Gate Bridge, follow Highway 101 past Sausalito and over the Richardson Bay Bridge to Mill Valley, with redwoods and Mount Tam behind it.

**Police garage:** every vehicle you can pick is a police vehicle: cruiser, muscle car, motorbike, S.W.A.T. van, rocket cruiser, a police helicopter and a police jet.

**Police chopper:** no runway needed. Tap TAKE OFF (or Space) and it lifts straight up. Up/down moves it forward and back, left/right turns it, and it hovers in place when you let go. Hold ▲ / ▼ (or E / Q) to climb and descend, and tap LAND to come down gently on an open road. It can't stall, but it's slower than the jet, and buildings still block low flying.

**Request backup:** tap 📻 BACKUP (or press R). The game pauses and shows the map. Tap up to 3 police cars, then SEND. They turn on their sirens, drive to you and escort you for 40 seconds. The radio recharges for 15 seconds before you can call again. Cars that are busy chasing you can't be called.

Change vehicles in the garage on the start screen or from the pause menu.

It's a single `index.html` with no build step and no dependencies.
