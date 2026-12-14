## Summary

<!-- What changed and why? -->

## Type of change

- [ ] Bug fix
- [ ] Feature
- [ ] Documentation
- [ ] Build / CI

## Verification

- [ ] Tested on Windows 11 x64
- [ ] `SeparateProcess=1` is set and Explorer was restarted
- [ ] Everything runs non-elevated
- [ ] `.\tests\run-mingw.ps1` passes (if `nse/` changed)
- [ ] `.\setup.ps1 -CheckOnly` passes (if `setup.ps1` changed)
- [ ] `.\tools\diagnose.ps1` output attached (for bug fixes)

## Checklist

- [ ] No generated, `build/`, `build_check/` or `dist/` files included
- [ ] No local copies of the successor mod (`everything-in-explorer.wh.cpp`) included
- [ ] No private paths, queries or credentials in examples or logs
- [ ] Documentation updated if behaviour changed
