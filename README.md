# SF Street Race

Drive anywhere you like around a cartoon San Francisco. On the home screen, pick who you want to be:

- **🚔 Police:** pick a police vehicle, turn your siren on and off with S (or the 🚨 SIREN button; brake with the ↓ arrow), catch speeding cars (they show as flashing red dots on the map) and send backup after speeders. Nobody chases you.
- **🏎️ Speeder:** pick a getaway ride (sports car, muscle car, taxi, motorbike, van, cable car, rocket car or fighter jet). If the police spot you speeding, they'll chase you. Get far enough away to escape and earn a nitro boost. If they box you in while you're slow, you get pulled over.

Your choice is remembered.

Tap **❓ HOW TO PLAY** on the home screen for a guide to what every button does.

**Multiplayer online:** as many players as you like can join one game (the host's device and connection set the real limit). Tap 👥 MULTIPLAYER ONLINE. The host taps HOST A GAME and the computer makes a 6-letter code. Everyone else taps JOIN A GAME and types that code. When everybody is in, the host presses START. The computer picks one random player to be the speeder and everyone else is police (only in online games; solo games still use your own choice on the home screen). The cops are on the police side: they chase the speeder, and police players can call backup and turn on a siren. The speeder tries to escape. If the police box the speeder in while they're slow, they get pulled over. Nobody can join after START. The host's device runs the cops and traffic, so the host should keep the game open. The code is scrambled before it's used, so it's never sent anywhere as typed. Online play loads [PeerJS](https://peerjs.com) (only when you tap MULTIPLAYER ONLINE) and uses its free public server to connect the devices. With very many players it may get slow, and it may not work on every network.

**Speeders:** two cars race around the city and show up as flashing **red dots** on the map while they're speeding (they slow down for a few seconds now and then). Catch one by staying right next to it for a moment. It pulls over and you score a catch.

**Play:** https://bexhearty.github.io/paulos-game/

## Controls
- **Phone / tablet:** touch anywhere on the left half of the screen and the joystick appears under your thumb. The screen stays awake while you play, and the game avoids notches and the home bar. It plays best sideways.
- **iPad / touch:** joystick bottom-left. In the 3D views: up = go, down = brake/reverse, left/right = steer.
- **Computer:** ↑ gas, ↓ brake/reverse, ← → steer (or WASD). P = pause, M = mute, C = change camera view.
- **Camera views** (📷 button or C): **3D Chase** (behind your car, the default) and **3D Driver seat**. There are no from-above views.

3D uses [three.js](https://threejs.org) r128 (MIT), included as `three.min.js`.

**Jump:** tap JUMP (or press Space) to hop over traffic and other cars.

**Rocket car:** the fastest vehicle. Tap 🚀 (or press B) to blast off; it recharges in a few seconds.

**Fighter jet:** drive it on the road, get up to takeoff speed, then tap TAKE OFF (or Space). In the air it flies like a real plane: up/down sets the throttle (it stays where you leave it), left/right banks the wings to turn, and ▲ / ▼ (or E / Q) pitch the nose to climb or dive. Fly too slowly and you'll stall. Tap LAND to glide down gently (come in too steep and it's a hard landing). Formations of jets also fly over the city every so often.

**Hidden coins:** 45 gold coins are hidden around San Francisco, Marin and Mill Valley. Some are on the road, some float in the air (jump!), and some sit on rooftops and towers where only the fighter jet can reach them.

**Mill Valley:** cross the Golden Gate Bridge, follow Highway 101 past Sausalito and over the Richardson Bay Bridge to Mill Valley, with redwoods and Mount Tam behind it.

**Police garage:** every vehicle you can pick is a police vehicle: cruiser, muscle car, motorbike, S.W.A.T. van, rocket cruiser, a police helicopter and a police jet.

**Police chopper:** no runway needed. Tap TAKE OFF (or Space) and it lifts straight up. Up/down moves it forward and back, left/right turns it, and it hovers in place when you let go. Hold ▲ / ▼ (or E / Q) to climb and descend, and tap LAND to come down gently on an open road. It can't stall, but it's slower than the jet, and buildings still block low flying.

**Send backup:** tap 📻 BACKUP (or press R). The game pauses and shows the map. Tap one of your police cars, then tap the speeder you want it to chase (speeders show as red or orange rings). Send up to 3 cars. They chase their speeder for 40 seconds, and a speeder with a car on them takes much longer to escape. A car that is already chasing someone can't be sent. The radio recharges for 15 seconds before you can call again.

Change vehicles in the garage on the start screen or from the pause menu.

It's a single `index.html` with no build step and no dependencies.
