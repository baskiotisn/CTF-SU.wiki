# Reverse Engineering

## Description

Il s'agit la plupart du temps d'analyser un binaire pour comprendre son fonctionnement. L'analyse peut être (non exclusivement) : 
* statique : par désassemblage du binaire, désobfucation du code, ...
* dynamique par débugging, analyse du stack, etc
* comportementale par analyse des traces par exemple.

## Outils

### Désassembleur
* [Ghidra](https://ghidra-sre.org/) by NSA
* [radare2](https://github.com/radareorg/radare2), son fork [rizin](https://github.com/rizinorg/rizin) et son GUI [cutter](https://cutter.re/)
* [IDA](https://www.hex-rays.com/products/ida/support/download_freeware/) (version gratuite avec features limitées)
* [Binary Ninja](https://binary.ninja/) (version gratuite avec features limitées)

### Débuggeur
* [x64Dbg](https://x64dbg.com/#start)
* [WinDbg](https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/windbg-install-preview) by Microsoft
* [OllyDbg](http://www.ollydbg.de/) (dernière version de 2014...)
* gdb, ddd, valgrind


### Décompileur
* [Snowman](https://derevenets.com/)
* [Retargetable Decompiler](https://retdec.com/)
* [FernFlower](https://github.com/fesh0r/fernflower) (pour java)
* [ILSpy](https://github.com/icsharpcode/ILSpy) (pour .NET)
* [uncompyle](https://pypi.org/project/uncompyle6/) (pour python bytecode)
 
### Editeur Hexa (il y en a plein)
* [wxHexEditor]() sous linux
* [HxD](https://mh-nexus.de/en/hxd/) windows
* [Hexinator](https://hexinator.com/) windows

### Misc
* [PE Detective](https://ntcore.com/?page_id=367) analyse packers/compilers
* [PEiD](https://www.aldeid.com/wiki/PEiD) analyse packers/compilers
*