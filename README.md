# Simulation of the CDL → CXF → CDL round trip

Do control sequences still compute the same after they are exported from CDL
to CXF and translated back? This repository answers it by simulation, for the
sequences of ASHRAE Guideline 36 in the
[Modelica Buildings Library](https://github.com/lbl-srg/modelica-buildings),
with the export and the translator of
[modelica-json](https://github.com/lbl-srg/modelica-json).

modelica-json itself checks that the round trip of formatted CDL gives the
same files, byte for byte. The simulation adds an independent check: a
Modelica compiler accepts the translated sequences, and they compute the same
as the original library.

The CXF has no copy of the CDL source. It does have the `LBL:` properties that
modelica-json adds to the ASHRAE 231 data, and the translator uses them. So
this doesn't test the CXF of another tool, which has no such properties.

## Setup

- Node 24 and Docker.
- A checkout of modelica-json that has the translator from CXF to CDL
  (`lib/cxfToModelica.js`), with `npm install` run in it, in
  `../modelica-json` or in the directory of `MODELICA_JSON`. The translator is
  in [lbl-srg/modelica-json#356](https://github.com/lbl-srg/modelica-json/pull/356):

```bash
git clone --branch cxf2cdl_roundtrip https://github.com/lazlop/modelica-json ../modelica-json
(cd ../modelica-json && npm install)
```

- The Buildings Library v12.1.0 and the Modelica Standard Library v4.0.0 on
  `MODELICAPATH`:

```bash
git clone --depth=1 --branch v12.1.0 https://github.com/lbl-srg/modelica-buildings
git clone --depth=1 --branch v4.0.0 https://github.com/modelica/ModelicaStandardLibrary
export MODELICAPATH="$PWD/modelica-buildings:$PWD/ModelicaStandardLibrary"
```

## What it does

`simulate.js` checks that the round-tripped sequences of a package (by
default `Buildings.Controls.OBC.ASHRAE.G36`) still compute the same. It

1. exports each class of the package to CXF with `app.js`, one file at a
   time, and translates the CXF back with `lib/cxfToModelica.js`. It passes
   `CXF-Core.jsonld` and the CXF of the other sequences as the `library`, from
   which the translator takes the types of parameters that a sequence sets in
   its components;
2. writes the translated blocks into a package `RoundTrip` that mirrors the
   library, so `Buildings.Controls.OBC.ASHRAE.G36.X` becomes
   `RoundTrip.Controls.OBC.ASHRAE.G36.X`. Relative class names, which CXF
   keeps as written (`@type ex:CDL.Reals.Add`), are made fully qualified
   first, since they only resolve where the original class is;
3. copies each validation model of the package (each model in a
   `Validation` package that has an `experiment` annotation) into `RoundTrip`,
   with the sequences that it instantiates replaced by their round trips. The
   parameters and input signals are the ones the library authors chose;
4. simulates the original and the copy with OpenModelica, and compares every
   variable of the two results, protected ones included (`-emit_protected`).

Without `--deep`, a round-tripped sequence still instantiates the original
sub-sequences, so a difference points at the sequence of the validation
model. With `--deep`, every sequence is round-tripped, as a whole library
translated from CXF would be.

## Running

See "Setup" first. Run it with access to Docker:

```bash
node simulate.js                 # all of G36, about 20 minutes with --jobs 4
node simulate.js --deep
node simulate.js --filter 'SetPoints.Validation.CoolingCoil$'
```

| Option | Default | Meaning |
|---|---|---|
| `--package` | `Buildings.Controls.OBC.ASHRAE.G36` | The package whose sequences and validation models are used |
| `--filter` | | A regular expression on the names of the validation models |
| `--deep` | off | Round-trip the sub-sequences too |
| `--jobs` | 3 | Simulations at a time |
| `--tol` | `1e-6` | The largest difference of a variable, relative to its largest magnitude in the original |
| `--work` | `$TMPDIR/cdl-roundtrip-simulation` | The working directory: CXF, `RoundTrip`, results and `report.json` |
| `--image` | `openmodelica/openmodelica:v1.27.1-minimal` | The Docker image |
| `--force` | off | Simulate the original models again, instead of using the results of an earlier run |
| `--dry` | off | Write `RoundTrip`, and stop |

The environment variable `MODELICA_JSON` is the checkout of modelica-json,
`DOCKER` replaces the `docker` command, and
`CXF_TRANSLATOR` replaces the translator, for example with a copy that has a
planted bug.

The libraries of `MODELICAPATH` are mounted read-only into the container,
each as `<name> <version>`. omc loads a library by version only under that
name, and a clone of the Modelica Standard Library is named `Modelica`.

Each validation model gets one of these results:

- `same`: every variable is within the tolerance.
- `differs`: a variable differs, or exists in only one of the results.
- `roundtrip-fails`: a sequence can't be exported or translated, or the round
  trip does not parse, build or simulate. A
  sequence that omc can't parse is found before simulating, since one such
  file would keep omc from loading all of `RoundTrip`.
- `original-fails`: the original does not simulate, so nothing is compared.

The exit code is 1 if a model has the result `differs` or `roundtrip-fails`.

The comparison skips variables whose name starts with `$`, such as
`$whenCondition12`. OpenModelica makes them, and numbers them in the order
of the equations, which the round trip changes. It also skips the points of
an event, where a variable has two values at the same time.

## Recorded results

G36 of Buildings 12.1.0, OpenModelica 1.27.1:

| Date | Run | Result |
|---|---|---|
| 2026-11-23 | default | 119 of 119 models the same, 45,621 variables: 113 models identical, the other 6 within 6e-11 (the solver) |
| 2026-11-23 | `--deep` | 119 of 119 models the same, 45,621 variables: 115 models identical, the other 4 within 6e-11 |
| 2026-11-23 | planted bug: every non-integer value 1% off | found in 80 of 119 models. The other 39 override or don't use the values |
| 2026-12-14 | default | 115 of 119 models the same. The other 4 were not simulated: the export now rejects 3 sequences of `AHUs.SingleZone.VAV` that connect input connectors together (CDL 7.10), fixed in lbl-srg/modelica-buildings#4947 |
| 2026-12-23 | default, modelica-json `bb648e22` | 115 of 119 models the same, 42,129 variables, all identical. The same 4 models were not simulated |
| 2026-12-23 | `--deep`, modelica-json `bb648e22` | As the default run |

The runs until 2026-12-14 used earlier versions of the export and the translator.

## License

The modified 3-clause BSD license of modelica-json, see [LICENSE.md](LICENSE.md).
