<img src="https://www.blyx-lang.space/blyx.png" width="90" alt="Blyx">

# Blyx Scoop bucket

Install the Blyx compiler and its native AI command-line tools on Windows x64. Each manifest names a release archive and pins its SHA-256 digest.

With [Scoop](https://scoop.sh/) installed, run these commands in PowerShell.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for scoop-blyx](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/scoop-blyx.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#scoop-blyx)

## Build native Windows programs with Blyx Direct

The self-hosted compiler installs as `blyxc-direct`. The package includes the `.blyx` source used to build the compiler.

```powershell
scoop bucket add blyx https://github.com/Rahulchaube1/scoop-blyx
scoop install blyx/blyx-direct
'fn main() { println!(6 * 7); }' | Set-Content -Encoding ascii answer.blyx
blyxc-direct build answer.blyx -o answer.exe
.\answer.exe
```

The program prints `42`. Use `scoop prefix blyx-direct` to locate the installed `compiler.blyx` and the runnable programs in `examples`. [Blyx Direct downloads](https://www.blyx-lang.space/download#direct)

## Install the interpreter and numerical tools

```powershell
scoop bucket add blyx https://github.com/Rahulchaube1/scoop-blyx
scoop install blyx/blyx blyx/blyxtorch blyx/linearfit blyx/residualwatch blyx/modelgate
blyxc --version
```

| Command | Input and use |
| --- | --- |
| `blyx` | Create a project with `blyx new example` and run `blyx run` inside it. |
| `blyxup` | Use `blyxup install stable` to install the hosted compiler and Nest in an independently managed directory. |
| `blyxc` | Run source with `blyxc run main.blyx` or build a Windows executable using `blyxc build --backend selfhost main.blyx -o example.exe`. The main package bundles the compiler written in Blyx. The wider hosted backend requires Rust and a host linker. |
| `blyxc-selfhost` | Invoke the native compiler bundled with Blyx 0.6.0 directly. Its Blyx source is in `share/blyx/compiler.blyx` under `scoop prefix blyx`. |
| `blyxtorch` | Train a dense binary classifier or emit a custom Blyx network. [Training tutorial](https://doc.blyx-lang.space/guide/blyxtorch) |
| `linearfit` | Fit a one-feature regression from a CSV headed `x,y`. |
| `residualwatch` | Detect sustained errors in a chronological CSV headed `actual,predicted`. |
| `modelgate` | Compare two classifiers on a paired CSV headed `label,baseline,candidate`. |

For a first prediction, use the fixture installed alongside LinearFit.

```powershell
$sample = Join-Path (scoop prefix linearfit) 'fixtures/line.csv'
linearfit $sample --predict 5
```

The JSON report should show slope 2 and prediction 11. Use `scoop update` to refresh the manifests, followed by `scoop update linearfit` to install a newer version. [Package catalog](https://www.blyx-lang.space/packages) · [Training and monitoring tutorial](https://doc.blyx-lang.space/guide/training-and-monitoring)

## Export tensor workflows with Flightdeck

After adding the Blyx bucket, install Flightdeck and export an AdamW training step at two tensor shapes. This example writes UTF-8 StableHLO in PowerShell 7.

```powershell
scoop install blyx/flightdeck
flightdeck list
flightdeck bundle adamw-step 2x3 1x4 | Set-Content -Encoding utf8NoBOM adamw.mlir
```

The module exposes `@main_2x3` and `@main_1x4`. Use `flightdeck adamw-step 2 3` for the single-shape `@main` entry point. [Flightdeck workflows and IREE execution guide](https://github.com/Rahulchaube1/blyx-flightdeck#run-a-workflow)

## Update a manifest

Use the public release URL and match its digest against the release’s SHA256SUMS. Check the executable name and archive layout. Run the Windows install workflow on a pull request and confirm the installed shim executes the supplied fixture. The compiler and tool sources are maintained in their own Blyx repositories.

## Install the framework and library sources

The collection includes 215 frameworks and 209 libraries. Each project's vendor directory contains its original Blyx source and dependencies. Each framework includes an installation check and a batch example. With the hosted Blyx CLI, Rust and a host linker installed, try Moments from PowerShell.

```powershell
scoop install blyx/blyx-packages
blyxc native-run (Join-Path (scoop prefix blyx-packages) 'share/blyx/moments/main.blyx')
```

The example prints 3, 12 and 2 on separate lines. [Individual packages in Conda](https://rahulchaube1.github.io/blyx-packages/) · [Release files and checksums](https://github.com/Rahulchaube1/blyx-packages/releases)

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).
