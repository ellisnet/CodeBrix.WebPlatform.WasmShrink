# CodeBrix.WebPlatform.WasmShrink Blueprints

This repository has no sample application of its own: the wasm-opt it provides reaches an application through the platform's build, which shrinks the WebAssembly of every sample application of the CodeBrix.WebPlatform family.
So the blueprints for it - how-to recipes drawn from the sample applications,
each with the code and the file it came from - live in the CodeBrix.WebPlatform
repository, beside the applications that use it.

## Where the recipes are

- [BLUEPRINTS-DeploymentAndSize.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-DeploymentAndSize.md) - the release profile, when a build is and is not shrunk, the order of the build steps, the size report, download budgets and compression
- [BLUEPRINTS-CodeSplittingAndLazyLoading.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-CodeSplittingAndLazyLoading.md) - splitting an application into pieces, which are always shrunk, and measuring the result
- [BLUEPRINTS-ProjectLayoutAndBuild.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-ProjectLayoutAndBuild.md) - how wasm-opt arrives with the build program and its machine check, with nothing installed by hand

- [BLUEPRINTS-Index.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-Index.md) - the entry point to every CodeBrix.WebPlatform blueprint file, with the conventions the code blocks follow
- [BLUEPRINTS-NotYetCovered.md](https://github.com/ellisnet/CodeBrix.WebPlatform/blob/main/BLUEPRINTS-NotYetCovered.md) - the options of the WasmShrink add-in that no sample application sets, with the `AGENT-README.txt` section that documents each

The API itself - every type, option and message - is documented in this
repository's `AGENT-README.txt`, which also ships inside the package.
