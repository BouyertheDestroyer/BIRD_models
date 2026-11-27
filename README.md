# BIRD models

Create models in Roblox Studio and use them in the game [BIRD](https://www.roblox.com/games/3633505977/BIRD).

## BIRD Link pairing (for tools and AI agents)

BIRD Link connects a tool or AI agent to one player's BIRD account, so it can do what that player can do in BIRD's menus. To get a BIRD Link code:

1. Open https://bird.games/link/start (a plain GET: no key, no body). It answers with a code such as `BIRD-7Q4-KM2` and a token URL.
2. Show the player the code and tell them: open BIRD on Roblox → your profile → 🔗 → enter this code.
3. Open the token URL it gave you (`https://bird.games/link/token?device_code=…`). If it says "not approved yet", open it again every 5 seconds, or once the player says they entered the code. Then it shows an access token.
4. Use the token: send `Authorization: Bearer <access_token>`, for example `GET https://bird.games/api/v1/me`.

Full instructions, the POST equivalents and what a linked tool can do: [bird.games/link](https://bird.games/link).

To create a model, edit our [template place](https://www.roblox.com/games/16445466869/Model-Examples). The place includes instructions to publish your model to the Roblox Toolbox then register it in BIRD.

<img src="https://github.com/user-attachments/assets/230b78a2-1cde-4976-bdd1-6131c47e7b1f" width="600" />

See [BIRD Systems](BIRDsystems.md) and [Map Models](MapModels.md) to make advanced models.

## Payouts

Anyone who makes a model players like can [earn Robux](Payouts.md).

<img src="https://github.com/user-attachments/assets/19bf3074-c911-46f6-97d2-64b0da53780a" width="600" />

See ![BIRDsystems](BIRDsystems.md) add advanced functionality to your models.
