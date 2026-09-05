# Project Open Skeleton documentation

Project Open Skeleton is a Windows Unreal Engine 5.8 application for interactive rigid skeletal structures, adult human yoga/gait previews, portable libraries, and synchronized multi-instance animation.

| Guide | Contents |
| --- | --- |
| [Project overview](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Project-Overview) | Requirements, build/run commands, controls and measured limits |
| [Setup](https://github.com/bobbyjayblack/project-open-skeleton/wiki/SETUP) | Windows tools, packaged prerequisites, build and OpenXR setup |
| [Library](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY) | Supplied 0.98 MB snapshot, exact identities, importing and backups |
| [Programming](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PROGRAMMING) | UI, structured jobs and scripted sequences |
| [Portable format](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_FORMAT) | Native containers, UUIDs, Python codec and validation |
| [GLB exchange](https://github.com/bobbyjayblack/project-open-skeleton/wiki/GLB_EXCHANGE) | Rigid import/export, interpolation and limitations |
| [Motion cache](https://github.com/bobbyjayblack/project-open-skeleton/wiki/MOTION_CACHE) | Baking, budgets, regeneration and procedural fallbacks |
| [Anatomy](https://github.com/bobbyjayblack/project-open-skeleton/wiki/ANATOMY) | Original assets, dimensions and anatomical limitations |
| [Motion](https://github.com/bobbyjayblack/project-open-skeleton/wiki/MOTION) | Human routes, support assumptions and gait behavior |
| [Yoga references](https://github.com/bobbyjayblack/project-open-skeleton/wiki/YOGA_REFERENCE) | Scope and source-specific demonstration evidence |
| [Portable validation](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_VALIDATION) | Tests, packaged controls and measured 64-model performance |
| [Earlier validation](https://github.com/bobbyjayblack/project-open-skeleton/wiki/VALIDATION) | Historical anatomy and yoga checks |
| [Contributor guidance](https://github.com/bobbyjayblack/project-open-skeleton/wiki/AGENTS) | Project requirements and working rules |
| [License](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LICENSE) | Non-profit/noncommercial permissions and third-party exclusions |

## GitHub wiki

The [GitHub wiki](https://github.com/bobbyjayblack/project-open-skeleton/wiki) mirrors these documents. The repository Markdown is authoritative. Generate updated wiki pages using Unreal's bundled Python:

```powershell
. .\Scripts\UnrealEnvironment.ps1
$skeletonPython = Join-Path (Get-UnrealRoot) 'Engine/Binaries/ThirdParty/Python3/Win64/python.exe'
& $skeletonPython .\Scripts\build_wiki.py .\Saved\WikiPages
```

The generator creates Home, project overview, contributor guidance, license and all guide pages with wiki navigation and repository-hosted images. Generated pages remain outside Git in this repository; publish them through the separate `project-open-skeleton.wiki.git` repository. GitHub requires a first wiki page to initialize that repository. See [GitHub's wiki editing instructions](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).


---
Source: [Docs/README.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/README.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
