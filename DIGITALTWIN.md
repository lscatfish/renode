# DigitalTwin 的 Renode 分支

这是基于官方 1.17.1（`e91f8232`）的下游版本，不是官方发布。`dt/1.17.1` 是开发线，`v1.17.1-dt.1` 是这条线的第一版。固定版本看标签及其两级 gitlink，不看分支最新值。便携包沿用上游程序版本，识别版本还需核对发布标签和构建提交。

## 为什么分叉

原版 STM32F407 固件在密集计时器和短循环下，宿主大量时间花在授时和进入翻译块。目标是少做宿主管理工作，同时保留客体指令和事件顺序。本仓负责组装和发布，不内置电机、霍尔或工况。

- [Infrastructure](https://github.com/lscatfish/renode-infrastructure/blob/dt/1.17.1/DIGITALTWIN.md) 管理授时、计时器和托管接口。
- [Tlib](https://github.com/lscatfish/tlib/blob/dt/1.17.1/DIGITALTWIN.md) 生成宿主机器码，管理指令登记、退出和重试。
- [整机实验](https://github.com/lscatfish/DigitalTwin/blob/f5434905063b5472f4c50c981ccb0324d8770e7a/docs/research/2027-01-02-整机超实时实验台账.md)保留基线和撤销理由。官方、仅时钟（`66ed2723`）、加入 Tlib（`74b8d0f9`）、单接收方（`875f34bd`）、按需结算（`ea8e2210`）可用来分段对照；不把整机总收益当作单次改动的收益。

## Windows x64 新机恢复

准备 Git Bash、uv、.NET 10 SDK、CMake、MinGW-w64 GCC 和 mingw32-make、Node.js、npm、pnpm、Inno Setup（iscc）。在无空格的开发目录执行，首次需联网。GitHub 自动源码包不包含子模块。

```bash
set -euo pipefail
git clone -c core.autocrlf=false -c core.symlinks=false -c core.longpaths=true -b dt/1.17.1 https://github.com/lscatfish/renode.git renode
cd renode
git switch --detach v1.17.1-dt.1
git -c core.autocrlf=false -c core.symlinks=false -c core.longpaths=true submodule update --init --recursive
git clone -c core.autocrlf=false --no-checkout https://github.com/renode/renode-resources.git lib/resources
git -C lib/resources checkout --detach 9d7824771f3db67663950cae06f5bb7f89fbf33b
git submodule status --recursive
export OMP_THREAD_LIMIT=${OMP_THREAD_LIMIT:-5}
unset PLATFORM MSYS_NO_PATHCONV
npm_config_script_shell=$(cygpath -am /bin/bash.exe)
export npm_config_script_shell
py() { uv run --no-project python "$@"; }
export -f py
bash build.sh -t --skip-fetch --ui --shared

mkdir output/portable
/c/Windows/SysWOW64/tar.exe -xf output/packages/renode-*.windows-portable.zip -C output/portable --strip-components 1
./output/portable/renode.exe --version
```

子仓状态以空格开头才与父仓一致；出现减号或加号先排查。不要在已有开发树盲目更新子模块。要开发时先确认三层干净，从外到内切换各自的 `dt/1.17.1` 分支；远端只有跟踪分支时用 `git switch --track origin/dt/1.17.1`。源码包不含 Git 元数据，追踪历史用上述检出。

## 维护、发布和回退

1. 上游分别为 renode/renode、renode/renode-infrastructure、antmicro/tlib。新上游版本另开分支；先检查上游已吸收哪些改动，再逐项移植。核实 `.gitmodules` 仍指向本组织的两个 fork，保留其他依赖及许可证。
2. 先测并推 Tlib，再提交 Infrastructure 的 `src/Emulator/Cores/tlib`，最后提交本仓 `src/Infrastructure`。在新目录按父仓引用重建，逐层确认可从远端检出。
3. 用解压后的便携包跑双路脉冲、带载 A/B 和原始轨迹对照。保持 ELF、100 MIPS、100 µs CPU 分段和 1 ms 交接不变。有首差异先停发，不用更高倍率抵消差异。
4. 只在本仓发布新标签，附便携包、含子模块的对应源码、许可与复测条件。Tlib 按 LGPL 2.1 等适用条款分发，保留替换原生库的能力。不要覆盖旧包。项目应同步固定版本；回退选择上一套已验收组合，首版之前可用官方版对照。
