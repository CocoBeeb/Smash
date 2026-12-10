# Smash Battleground

## Run locally

From this directory, install dependencies and start the game server:

```sh
npm start --prefix smiosh
```

Open `http://localhost:3000`. To play online with someone else, expose or forward
port 3000 so both players can open the same game URL.

## Original-world lore

Read [LORE.md](./LORE.md) for the stories of the original worlds and
backstories for all 211 original fighters.

## Online matches

1. Choose **Host Online**, enter a name, and select **Create Invite Room**.
2. Share the displayed 8-character room code and game URL. Anyone can join by
   entering a name (1–16 characters) and the code; there is no participant cap.
3. Each participant, including the host, chooses a fighter and locks in, or
   unchecks **Join the fight** to spectate. The host can start once at least two
   fighters are ready.
4. The host chooses the stage and starts the free-for-all match.

The host runs the game simulation; all participants send inputs for their
fighters and receive game-state updates. Players who join after the match starts
spectate until the next match. Fighter nametags show each participant's chosen
name. No accounts are required.

## Match controls

- There are 100 stages themed around the roster's series, plus seven handcrafted
  arenas, including The Sunken Crown. Stages have distinct names, layouts,
  detailed layered backgrounds, and original synthesized music.
  Stage sizes range from compact arenas around 620 units wide to sprawling
  arenas up to 2,000 units wide, and their blast-zone widths and heights scale
  with each stage instead of sharing nearly the same bounds. Blast zones leave
  at least 300 units beyond the stage edges for offstage approaches and
  edgeguards. The main ground and marked solid platforms block fighters from
  passing through their tops, sides, or undersides. Other upper platforms
  remain drop-through surfaces. Stages mix thin and thick rectangular
  platforms. Projectiles collide with solid platforms and ground; one-way
  platforms stop projectiles from above. Fighters launched into solid platforms
  or ground surfaces bounce off the impact surface and lose some horizontal or
  vertical speed while in hitstun. The camera follows active fighters and
  adjusts zoom to their spacing. An up special can be used once per airborne
  period.
- Every online fighter uses **WASD**, jumps with **Space**, attacks with **F**,
  and uses specials with **G**. Hold a movement direction with the special
  button for a directional special. Press **S** to drop through a platform.
- Local two-player controls remain separate: Player 1 uses **WASD** and Player 2
  uses **IJKL** or the arrow keys. Press **K/down** to drop through a platform.
- Mash movement, jump, attack, or special buttons to escape a grab.
- Fighter moves have distinct synthesized sounds, with separate cues for
  jumping, landing, charging, blocking, grabbing, and throwing.
- Press **H** during a match to toggle the active melee and projectile hitbox
  overlay.
- Choose a random fighter for the active selection cursor or a random stage
  from the match setup screen.
- In 1 Player vs CPU mode, use the add/remove controls to build a roster of
  up to seven CPU opponents. Select a CPU slot, choose its fighter, and set
  its behavior to Balanced, Aggressive, Ranged, or Aerial.
- Hold the attack button while grounded to charge a stronger smash attack.
  Aerial attacks are quicker and better for extending combos.
- Projectiles have a short cooldown to prevent repeated firing.
- Fighter weights are halfway closer to the roster average than before, with
  the average preserved.

## Local CPU matches

Choose **1 Player vs CPU**, then select up to seven CPU opponents. The first
CPU uses the fighter you select; additional CPUs use different fighters from
the roster. CPUs choose the nearest living opponent, so they can fight each
other as well as the player. Their AI styles vary: some close in aggressively,
some prefer projectiles and space, and others favor aerial attacks and platform
movement.