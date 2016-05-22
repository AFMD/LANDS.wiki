This project depends on [ezFreeCAD](https://github.com/AFMD/ezFreeCAD). It includes it as a git submodule. To keep ezFreeCAD up to date here, do this (from the root of the project):
```bash
git submodule update --recursive --init --remote
git add python/ezFreeCAD
git commit -m "sync ezFreeCAD"
```