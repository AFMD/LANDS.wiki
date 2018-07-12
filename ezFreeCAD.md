This project depends on [ezFreeCAD](https://github.com/AFMD/ezFreeCAD). It includes it as a git submodule. To keep ezFreeCAD up to date here, do this (from the root of the project):
```bash
git submodule update --recursive --init --remote
git add python/python2-ezFreeCAD
git commit -m "sync ezFreeCAD"
```

For reference, I added the submodule like this:
```
git submodule add https://github.com/AFMD/python2-ezFreeCAD.git python/python2-ezFreeCAD
```