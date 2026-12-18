# Significant Earthquakes 1965 to 2016: Where, How Big and How Deep?

Exploration of 23,412 seismic events of magnitude 5.5 or higher recorded between 1965 and 2016. It looks at how many earthquakes happen each year, how big and how deep they are, and where they happen.

## Executive Summary

- **447 significant earthquakes a year on average** (23,232 in 52 years), from 233 in 1966 to 713 in 2011. The 2011 peak comes from one month: March 2011 has 228 earthquakes against 28 to 63 in every other month, and it is the month of the magnitude 9.1 earthquake.
- **Most are moderate.** 68.6% are between 5.5 and 5.9, 28.2% are strong (6.0 to 6.9) and only **3.2% (738) are major (7.0 or higher).** The two largest are 9.1 (26 December 2004 and 11 March 2011).
- **Every +1.0 in magnitude means about 10 times fewer earthquakes** (23,232 at 5.5 or higher, 2,297 at 6.5 or higher, 223 at 7.5 or higher).
- **79.7% are shallow** (under 70 km). Depth says very little about size: the median magnitude is 5.7 for shallow and intermediate earthquakes and 5.8 for deep ones.
- **They follow narrow belts.** The 10 busiest 10 x 10 degree squares hold 39.1% of all earthquakes, and the shape of the belts is the same in every period.
- **The yearly count rises over the decades (290 a year in the late 1960s, about 510 in the 2000s and 2010s), but major earthquakes do not** (an average of 11 to 18 a year in every period). The rise is probably better recording and not more strong earthquakes.
- **180 events are not earthquakes** (175 nuclear explosions, 4 other explosions, 1 rock burst) and are left out of the analysis.

## Terms

- **Magnitude:** the size of an earthquake. Each step of 1 is about 32 times more energy released. 5.5 to 5.9 is moderate, 6.0 to 6.9 is strong and 7.0 or higher is major.
- **Depth:** how far below the surface the earthquake starts. Shallow is under 70 km, intermediate is 70 to 300 km and deep is over 300 km.
- **Significant earthquakes:** the dataset only contains events of magnitude 5.5 or higher. It is not a list of all earthquakes.

## Questions

| Question | Short answer |
|---|---|
| How many significant earthquakes happen a year? | About 447 on average, 14 of them major (magnitude 7 or higher) |
| How are the sizes spread? | 68.6% moderate, 28.2% strong, 3.2% major; about 10 times fewer for every +1.0 in magnitude |
| How deep are they? | 79.7% shallow, 14.6% intermediate, 5.7% deep (the deepest is 700 km) |
| Where do they happen? | In narrow belts: 10 squares of 10 x 10 degrees hold 39.1% |
| Are earthquakes increasing? | The count of all significant earthquakes rises, major ones do not, so it is probably better recording |

## Dataset

- **File:** `data/significant_earthquakes_1965_2016.csv`, 23,412 events and 21 columns (date, time, latitude, longitude, type, depth, magnitude, magnitude type, error and station columns, source columns).
- **Source:** the Kaggle dataset "Significant Earthquakes, 1965-2016" (usgs/earthquake-database), with data from the USGS earthquake catalog.
- **Period:** 2 January 1965 to 30 December 2016. All events have a magnitude of 5.5 or higher.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Key Insights

### Over time

![Earthquakes per year](images/earthquakes_per_year.png)

| Period | All earthquakes per year | Major (M7+) per year |
|---|---|---|
| 1965-69 | 290 | 14.8 |
| 1970s | 387 | 13.0 |
| 1980s | 429 | 11.0 |
| 1990s | 487 | 15.4 |
| 2000s | 517 | 14.4 |
| 2010-16 | 510 | 18.0 |

### How big

![Magnitude](images/magnitude.png)

The largest were two of 9.1 (26 December 2004 at 3.3 N and 96.0 E, and 11 March 2011 at 38.3 N and 142.4 E), then 8.8 (27 February 2010) and 8.7 (4 February 1965). There are 40 earthquakes of 8.0 or higher, 6 of 8.5 and 2 of 9.0, so the ratio between sizes is not reliable at the top end.

### How deep

![Depth](images/depth.png)

| Depth | Share of all | Share of major (M7+) | Median magnitude |
|---|---|---|---|
| Shallow (under 70 km) | 79.7% | 78.0% | 5.7 |
| Intermediate (70 to 300 km) | 14.6% | 13.3% | 5.7 |
| Deep (over 300 km) | 5.7% | 8.7% | 5.8 |

### Where

![World map](images/world_map.png)

The dots draw narrow belts. Shallow earthquakes follow all of them, while intermediate and deep ones are only found along some. The earthquakes fall in 317 squares of 10 x 10 degrees, and the busiest square (latitude -20 to -10, longitude 160 to 170) alone has 1,307 earthquakes (5.6%). 78.8% happen between 40 degrees south and 40 degrees north.

![Map by period](images/map_by_period.png)

The map looks the same in every period. Only the number of dots changes.

## Data Check and Cleaning

| Step | Result |
|---|---|
| Duplicate rows | 0 |
| Columns that are mostly empty (69% to 99% missing) | 7 dropped, not filled with averages |
| Dates | 3 rows have a full timestamp instead of month/day/year, both formats are read by code. All 23,412 dates are valid |
| Events that are not earthquakes | 180 (175 nuclear explosions, 4 other explosions, 1 rock burst) excluded |
| Depth below zero | 3 rows, kept |

The 7 dropped columns are the measurement errors, the number of seismic stations, the azimuthal gap and the horizontal distance and error. The analysis does not need them.

## Limitations

- The data only has magnitude 5.5 or higher, so it says nothing about how many smaller earthquakes happen.
- The catalog mixes magnitude scales (mostly Mw, Mb and Ms), and the way magnitudes are measured has changed since 1965, so counts across decades are not fully comparable.
- Location is only coordinates, with no country or region name, so the maps are read by eye and the 10-degree squares are rough.
- Depth is an estimate.
- Aftershocks are counted as separate earthquakes, which inflates years with very large earthquakes such as 2011.

## Repository Structure

```
├── data/
│   └── significant_earthquakes_1965_2016.csv
├── notebooks/
│   └── earthquake_exploration.ipynb
├── images/
├── requirements.txt
└── README.md
```

## How to Run

1. Install the packages: `pip install -r requirements.txt`
2. Open the notebook: `jupyter notebook notebooks/earthquake_exploration.ipynb`
3. Click Kernel, then Restart & Run All. The notebook reads `../data/significant_earthquakes_1965_2016.csv` and saves the charts to `../images/`.

The outputs are already saved in the notebook, so it can be read on GitHub without running it.
