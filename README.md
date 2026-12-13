# SF Street Race

Drive anywhere you like around a cartoon San Francisco. If the police spot you speeding, they'll chase you.
Get far enough away to escape and earn a nitro boost. If they box you in while you're slow, you get pulled over.

**Play:** https://bexhearty.github.io/paulos-game/

## Controls
- **iPad / touch:** joystick bottom-left. In the 3D views: up = go, down = brake/reverse, left/right = steer. In the map views: point it where you want to go.
- **Computer:** ↑ gas, ↓ brake/reverse, ← → steer (or WASD). P = pause, M = mute, C = change camera view.
- **Camera views** (📷 button or C): **3D Chase** (behind your car, the default), 3D Sky, 3D Driver seat, Top down map, City map.

3D uses [three.js](https://threejs.org) r128 (MIT), included as `three.min.js`.

**Jump:** tap JUMP (or press Space) to hop over traffic and police cars. Cops can't pull you over in mid-air.

**Rocket car:** the fastest vehicle. Tap 🚀 (or press B) to blast off; it recharges in a few seconds.

**Fighter jet:** drive it on the road, get up to takeoff speed, then tap TAKE OFF (or Space). In the air it flies like a real plane: up/down sets the throttle (it stays where you leave it), left/right banks the wings to turn, and ▲ / ▼ (or E / Q) pitch the nose to climb or dive. Fly too slowly and you'll stall. Tap LAND to glide down gently (come in too steep and it's a hard landing). Formations of jets also fly over the city every so often.

**Hidden coins:** 45 gold coins are hidden around San Francisco, Marin and Mill Valley. Some are on the road, some float in the air (jump!), and some sit on rooftops and towers where only the fighter jet can reach them.

**Mill Valley:** cross the Golden Gate Bridge, follow Highway 101 past Sausalito and over the Richardson Bay Bridge to Mill Valley, with redwoods and Mount Tam behind it.

**Police garage:** every vehicle you can pick is a police vehicle: cruiser, muscle car, motorbike, S.W.A.T. van, rocket cruiser, a police helicopter and a police jet.

**Police chopper:** no runway needed. Tap TAKE OFF (or Space) and it lifts straight up. Up/down moves it forward and back, left/right turns it, and it hovers in place when you let go. Hold ▲ / ▼ (or E / Q) to climb and descend, and tap LAND to come down gently on an open road. It can't stall, but it's slower than the jet, and buildings still block low flying.

**Request backup:** tap 📻 BACKUP (or press R). The game pauses and shows the map. Tap up to 3 police cars, then SEND. They turn on their sirens, drive to you and escort you for 40 seconds. The radio recharges for 15 seconds before you can call again. Cars that are busy chasing you can't be called.

Change vehicles in the garage on the start screen or from the pause menu. The garage is locked during a police chase.

It's a single `index.html` with no build step and no dependencies.
