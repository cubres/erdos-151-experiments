# Erdős problem 151: searching small graphs

Programs that look for a counterexample to the clique-transversal inequality `tau(G) <= n - H(n)`, counting maximal cliques with at least two vertices. These are finite searches, not a proof.

## Result

All graphs with 3 to 7 vertices were checked (4, 11, 34, 156 and 1,044 graphs): no counterexample. [Output](verification/atlas-2026-10-07.txt).

An older note claims checks up to 12 vertices. Its logs and tools were not recovered, so that claim is not verified here.

## What is here

| File | Contents |
|---|---|
| [src/p151_atlas.py](src/p151_atlas.py) | Exhaustive check on the NetworkX graph atlas |
| [src/p151_exh.py](src/p151_exh.py) | Filtered search with nauty, run from `src/` with `nauty/geng` installed there |
| [src/p151_sa.py](src/p151_sa.py), [src/p151_sa2.py](src/p151_sa2.py) | Simulated annealing, not exhaustive |
| [src/p151.py](src/p151.py) | Experiments on complements of Ramsey extremal graphs |
| [PROVENANCE.md](PROVENANCE.md) | Where the files came from |

The programs use a finite table of Ramsey numbers, so only some orders are supported.

## How to run

```sh
python3 -m pip install -r requirements.txt
python3 -B src/p151_atlas.py
```

## Credits

Problem source: [Thomas Bloom's page](https://www.erdosproblems.com/151). Other problems: [index](https://github.com/cubres/erdos-research-index).

## Licence

Our own programs are under the [MIT licence](LICENSE). Manuscripts and third-party material are not covered by it.

Working log: [docs/LOG.md](docs/LOG.md).
