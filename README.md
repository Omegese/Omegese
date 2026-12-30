![Omegese banner](omegese-x-banner.png)

# Omegese

Omegese is an AI-writer program language. See the [language specification](docs/one_layer/OMEGESE.md).

This repository contains the pure seeded OM-2 implementation, its test suite, and fixtures. The source was extracted from [omega-mv](https://github.com/drakestapleton/omega-mv) at commit `25b30c6828664c4946c5669e1214eb735ce11996`. The original MIT license and copyright notice are preserved in [LICENSE](LICENSE).

The upstream `mk/omegese.mk` is retained for reference; it depends on the omega-mv build.

## Build and test on Linux ARM64

These commands require an omega-mv checkout at the commit above, with its seeded compiler at `seed/out/omc`. See the upstream README for compiler verification and bootstrapping. Run from this repository:

```sh
export OMEGA_ROOT=/path/to/omega-mv
mkdir -p build
make -C "$OMEGA_ROOT" OUT_DIR="$PWD/build/deps" omega-emit checker2
"$OMEGA_ROOT/seed/out/omc" < tools/omegese/omegese.om > build/omegese
chmod +x build/omegese
bash tools/omegese/test_omegese.sh "$PWD/build/omegese" "$PWD/build/deps/omega_emit/omega_emit" "$PWD/build/deps/checker2/checker2"
```


The optional tokenizer gate is skipped unless OMEGESE_TOKCOUNT and OMEGESE_TOKENIZER are set.
