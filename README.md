# Happy Birthday

A generative typographic art animation in Python (`turtle` + `tkinter`) that builds a multi-tiered birthday cake with cherries and striped candles out of multilingual `"Happy Birthday"` phrases, then animates flickering flames, candle blow-out smoke, bite-by-bite cake removals, and plate clearance.

## How It Works

### 1. Cake Geometry & Multilingual Phrase Packing (`PARTS`, `build`, `PHRASES`)
- Defines a layered cake structure (`plate`, `base`, `mid`, `top`) with rounded corners (`half_w` and `spans`) and row-by-row horizontal intervals (`intersect`).
- Packs `"Happy Birthday"` translations across 25 languages (`PHRASES`) in shuffled cycles using bold `Arial` sizes (`SIZES = (9, 10, 11, 12)`), justifying lines across each span and adding cherries (`●`) and striped candles (`|`).
- Colors each phrase by cake tier (`PAL`), top cream/drip zones (`CREAM`, `drip`), inner fill (`FILL`), and edge highlights, rendering each item with a shadow, a subtle halo, and a main text layer (`make`).

### 2. Flame Flicker, Blow-Out & Smoke (`flicker`, `blow_step`, `finish_blow`, `update_smoke`)
- Draws five candle flames (`CANDLE_X`), each composed of a soft glow oval, an outer flame, and an inner core.
- Flickers flames periodically (`flicker`), leans and shrinks them progressively during each blow-out window (`blow_step` over `BLOW_N` frames), removes extinguished flames (`finish_blow`), lifts each candle upward (`lift_candle`), and animates rising, drifting smoke puffs (`update_smoke`).

### 3. Shimmer, Bites & Cleanup Loop (`shimmer`, `bite`, `finish_eating`, `tick`)
- Periodically highlights a random active item with a brief `FLASH` tint (`shimmer`).
- After the candles are blown out (`EAT_START`), removes chunks of the cake and cherries in radial bite clusters (`bite`) every `BITE_GAP` frames until the cake is eaten, then clears the plate (`finish_eating`) and exits once all removal and smoke animations finish.

## Requirements

- Python 3.x (uses standard library `math`, `random`, `turtle`, and `tkinter`).

## Usage

python3 Birthday.py

## Aperçu

![Aperçu](Imgs/preview.png)
