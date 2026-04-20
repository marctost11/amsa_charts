# AMSA Soccer League Charts

A tiny Jupyter notebook that plots cumulative points and league position over the
course of a season, directly from a Python dictionary.

## Data shape

The notebook reads a single dict called `points` whose keys are team names and
whose values are lists of cumulative points after each matchday:

```python
points = {
    "Lions":  [3, 6, 6, 9, 12],
    "Bears":  [0, 1, 4, 4, 7],
}
# points["Lions"][2] == 6  -> Lions had 6 points after matchday 3
```

All lists must have the same length (= number of matchdays played so far).

## Weekly workflow

1. Open your league results page and copy its contents (HTML or plain text).
2. Paste it into ChatGPT / Claude along with the prompt below.
3. Copy the dict the LLM returns and paste it into the **Data** cell of
   [`playground.ipynb`](playground.ipynb).
4. Run the notebook.

### LLM prompt

> You are given the HTML/text of a soccer league results page. Using standard
> scoring (win = 3, draw = 1, loss = 0), compute each team's cumulative points
> after each matchday and output ONLY a Python dict literal of the form
> `{"TeamName": [p_after_md1, p_after_md2, ...], ...}`. Every list must have the
> same length, equal to the number of matchdays played. Do not include any
> prose, comments, or code fences.

## Team crests

The cumulative-points chart labels each team with its crest instead of a text
name. Drop one PNG per team into a `crests/` folder using the slug of the team
name (lowercase, non-alphanumeric characters collapsed to `_`):

| Team | Expected file |
|---|---|
| ATX United - Red | `crests/atx_united_red.png` |
| ATX United - White | `crests/atx_united_white.png` |
| ATX United - Gold | `crests/atx_united_gold.png` |
| Caledonians | `crests/caledonians.png` |
| TBD FC | `crests/tbd_fc.png` |
| Austin Thunder | `crests/austin_thunder.png` |
| Lokomotiv Zilker | `crests/lokomotiv_zilker.png` |
| Austin Athletic Club | `crests/austin_athletic_club.png` |
| VTX United FC | `crests/vtx_united_fc.png` |
| Merit FC | `crests/merit_fc.png` |

Recommended: square, transparent-background PNG, at least 128x128. If a file is
missing the chart falls back to a colored dot with the team's initial, so it
always renders.

## Setup

```bash
pip install -r requirements.txt
jupyter notebook playground.ipynb
```
