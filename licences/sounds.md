# Where the sounds come from

Every recording here is CC0 (public domain): free to use, change and sell, with
no credit required. Only the recordings the site uses are kept. They were
converted to one-channel 32 kHz WAV, then trimmed, tuned, filtered and evened
out by `build.mjs`. All downloaded on 22 December 2026.

Licence text: https://creativecommons.org/publicdomain/zero/1.0/

| Folder in `source` | Pack | Author | Downloaded from | Licence checked in |
| --- | --- | --- | --- | --- |
| `subspaceaudio-512-sound-effects` | 512 Sound Effects (8-bit style) | Juhani Junkala (SubspaceAudio) | https://opengameart.org/content/512-sound-effects-8-bit-style | `INFO.txt` in the pack, and the download page |
| `kenney-interface-sounds` | Interface Sounds 1.0 | Kenney (www.kenney.nl) | https://opengameart.org/content/interface-sounds | `License.txt` in the pack, and the download page |
| `kenney-ui-sounds` | 51 UI sound effects | Kenney (www.kenney.nl) | https://opengameart.org/content/51-ui-sound-effects-buttons-switches-and-clicks | The download page says CC0. `readme.txt` in the pack allows personal and commercial use, credit optional |

Both Kenney packs were uploaded to OpenGameArt by Kenney's own account.

Kenney's Impact Sounds pack was planned but isn't used: it couldn't be
downloaded from a source by Kenney that allowed it. Knocks are made in code.

## Recordings used

- **subspaceaudio-512-sound-effects**: Blip1, Blip2, Blip4, Blip6, Blip7, Blip8, Blip9, Blip10, Blip11, coin_cluster1, coin_double1, coin_double4, coin_double5, coin_double7, coin_single1, coin_single2, coin_single5, damage3, impact3, impact10, jump7, jump10, menu_move1, menu_move3, menu_select1, pause2_in, pause2_out, pause7_in, powerup8, powerup12, powerup13, powerup15 (each file originally began `sfx_`)
- **kenney-interface-sounds**: click_001, click_002, confirmation_001, confirmation_002, drop_002, drop_003, drop_004, error_005, error_006, glass_001, glass_002, glass_004, glass_005, maximize_006, maximize_008, maximize_009, minimize_008, minimize_009, open_001, pluck_001, pluck_002, question_004, select_001, select_002, switch_003, switch_004, switch_005, tick_001, toggle_004
- **kenney-ui-sounds**: rollover3, switch16, switch24

## Made in code

Every `tone` and `noise` in `recipes.mjs`, which is nearly all of the Cozy
Adventure style and every short tune. The tunes are original: simple runs of
notes, not taken from any game or song.
