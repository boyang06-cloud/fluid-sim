# Fluid Simulation System：Windows + VS Code 使用指南

本指南适用于使用 **Windows、VS Code 和 MSYS2 UCRT64 MinGW + Ninja + GDB**（不依赖 Visual Studio IDE）编译、调试和入门本流体仿真仓库；同时保留了 MSVC / Visual Studio 2022 的兼容配置。

## 1. 仓库简介与入门导览

这是一个基于 OpenGL + ImGui 的教学用流体仿真框架，包含**二维/三维** × **拉格朗日（粒子法）/ 欧拉（网格法）**四种模拟模式。框架已经实现 UI、渲染器、粒子系统与 MAC 交错网格，你需要完成的核心工作是实现对应的 `Solver::solve()`。

```text
fluid-sim-comment/
├─ code/                         CMake 项目根目录（不是仓库根目录）
│  ├─ code.cpp / code.h          程序入口，创建 UI 并启动主循环
│  ├─ common/                    公共模块（Configure、Camera、Shader、GridData2d/3d、Container、Logger）
│  ├─ fluid2d/
│  │  ├─ Lagrangian/             2D 粒子法（SPH 等）
│  │  └─ Eulerian/               2D 网格法（MAC Grid 烟雾）
│  ├─ fluid3d/
│  │  ├─ Lagrangian/             3D 粒子法
│  │  └─ Eulerian/               3D 网格法
│  ├─ ui/                        ImGui 界面（UI、Manager、SceneView、InspectorView、ProjectView）
│  ├─ resources/                 GLSL 着色器（shaders/）与纹理（pictures/）
│  └─ third_party/               自带依赖（boost_1_84_0、glad、glfw、glm、imgui、stb）
├─ exe/                          官方示例可执行文件 FluidSimulationSystem.exe
├─ result/                       加速后的模拟效果参考视频
├─ doc/                          原有补充文档（intro.md）和截图
└─ README.md                     原始说明（Visual Studio 流程）
```

### 每种模拟方法的 4 类架构

`fluid2d/` 和 `fluid3d/` 下的 4 个子模块结构一致，每帧渲染循环会调用 `Solver::solve()` 推进一个时间步：

1. **数据结构**：`ParticleSystem2d` / `ParticleSystem3d`（含空间 Block 加速邻域搜索）或 `MACGrid2d` / `MACGrid3d`（速度在面中心、密度与温度在单元中心）。
2. **Renderer**：根据粒子或网格数据完成 OpenGL 渲染。
3. **Solver**：**你的主要编码位置**，计算 `dt` 时间后的流体状态。
4. **Component**：把流体数据、Renderer、Solver 串起来注册给 UI。

### 建议先看的文件

- 4 个求解器骨架（当前均为 TODO 占位，**刚编译出来的程序点击 Continue 后流体不会动，属于正常现象**）：
  - `code/fluid2d/Lagrangian/src/Solver.cpp`
  - `code/fluid2d/Eulerian/src/Solver.cpp`
  - `code/fluid3d/Lagrangian/src/Solver.cpp`
  - `code/fluid3d/Eulerian/src/Solver.cpp`
- 全部物理/网格/渲染默认参数：`code/common/src/Configure.cpp`
- 效果对照：先双击运行 `./exe/FluidSimulationSystem.exe` 或查看 `./result/` 中的视频，再对照 [doc/intro.md](./doc/intro.md) 理解参数和数据结构。

## 2. 环境与前置检查

1. **VS Code 扩展**：安装 Microsoft 的 **C/C++** 扩展（代码补全与 GDB 调试），可选安装 **CMake Tools** 扩展。
2. **编译器与构建工具**（本机已就绪）：
   - MSYS2 UCRT64：`C:\msys64\ucrt64\bin` 下的 `g++.exe`、`gcc.exe`、`gdb.exe`，以及 MSYS2 的 `glfw3` 开发包。
   - `cmake` 与 `ninja`（已加入 `PATH`）。
3. **显卡驱动**：`code/ui/src/UI.cpp` 请求的是 **OpenGL 3.3 Core Profile**，确保显卡驱动支持即可。

在 VS Code 中打开**仓库根目录**（包含 `README.md`、`code/` 的目录），在 PowerShell 终端中快速检查工具链：

```powershell
g++ --version
gdb --version
cmake --version
ninja --version
```

## 3. VS Code 图形界面快速操作

仓库已预配置好 `.vscode/settings.json`、`.vscode/tasks.json` 和 `.vscode/launch.json`：

- **编译**：按 **`Ctrl+Shift+B`** 运行默认构建任务 `CMake: Build (MinGW Debug)`（如果还没有 `build/mingw-debug/build.ninja`，会自动先配置再编译）。
- **调试/运行**：打开 **运行和调试**，选择：
  - `FluidSimulationSystem (MinGW Debug)`：带调试符号，适合断点调试 `Solver::solve()`。
  - `FluidSimulationSystem (MinGW Release)`：开启优化，**跑 3D 或网格法求解器时帧率明显更流畅**。
  
  按 **`F5`** 会自动触发对应的 `preLaunchTask` 增量编译并启动 GDB 调试。
- **使用 CMake Tools（可选）**：状态栏选择 Kit 为 `GCC 13.2.0 x86_64-w64-mingw32 (ucrt64)`、Variant 选 `Debug` 或 `Release`，即可直接 Configure / Build。

> 注意：不要和命令行混用不同生成器/架构的同一个构建目录。

## 4. 命令行配置与编译

在仓库根目录的 PowerShell 中执行：

```powershell
# Debug（调试用）
cmake -S code -B build/mingw-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build/mingw-debug

# Release（性能更好，适合观察流体运动）
cmake -S code -B build/mingw-release -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build/mingw-release
```

输出产物：

- `build/mingw-debug/FluidSimulationSystem.exe`
- `build/mingw-release/FluidSimulationSystem.exe`

### 如果以后切回 MSVC / Visual Studio 2022

CMake 配置已保留 MSVC 分支，在装有 VS 2022 的 Windows 环境下执行：

```powershell
cmake -S code -B build/msvc-x64 -G "Visual Studio 17 2022" -A x64
cmake --build build/msvc-x64 --config Release
```

## 5. 运行与 UI 使用

可以直接在 PowerShell 启动：

```powershell
Push-Location .\build\mingw-release
try {
    .\FluidSimulationSystem.exe
} finally {
    Pop-Location
}
```

首次运行后，窗口采用 ImGui Docking 布局，拖动各面板（`Scene`、`Inspector`、`Project`）到合适位置停靠即可；布局会自动保存在当前工作目录的 `imgui.ini` 中。更多界面参数说明见 [README.md](./README.md) 与 [doc/intro.md](./doc/intro.md)。

- 修改 `fluidBlocks`、`scale`、网格维度 `theDim2d/theDim3d` 等初始化参数后，需在 UI 里点击 **Rerun** 才会生效。
- 物理参数（如刚度、粘度、浮力系数等）通常可以实时调节。

## 6. 已为你预配置的兼容修复说明

原仓库只面向 Visual Studio 2022 / MSVC，直接在 VS Code + MinGW + CMake 4+ 下会遇到编码、链接和运行时问题。本次已完成以下最小必要修复（未改动任何 `Solver::solve()` 待实现逻辑）：

1. **统一源码编码为 UTF-8（无 BOM）**：原 `code/` 下混杂 GBK 和 `code/fluid3d/Eulerian/src/MACGrid3d.cpp`（UTF-16 LE），并新增 `.editorconfig` 固定 UTF-8。
2. **CMake 4+ 与双工具链兼容**：在 `code/CMakeLists.txt` 中设置 `CMAKE_POLICY_VERSION_MINIMUM 3.5`（兼容自带旧版 `glm`）、统一 C++17、`NOMINMAX` 和 UTF-8 输入字符集；MinGW 分支自动 `find_package(glfw3 CONFIG REQUIRED)` 并链接 `glfw opengl32 gdi32`，MSVC 分支仍使用仓库自带 `glfw3.lib`；调整 `common` 与 `imgui` 的链接依赖以适配 GNU `ld` 静态库顺序。
3. **动态解析资源路径**：`code/common/src/Configure.cpp` 原先写死 `../../../../code/resources/...`（仅适用于 VS 多层输出目录），现改为自动探测 `./resources`、`../../code/resources` 及构建期宏 `FLUID_SIM_RESOURCE_DIR`。
4. **修复跨编译器源码问题**：
   - 移除 `code/common/include/Configure.h` 中的 `min`/`max` 宏，改用 `<algorithm>` 的 `std::min`/`std::max`；
   - 补齐 `Camera.cpp`（`<cmath>`、`std::fmod`）与 `ParticleSystem2d.cpp`（`<algorithm>`）缺失头文件；
   - 移除 `code/fluid2d/Lagrangian/src/Renderer.cpp` 和 `code/fluid2d/Eulerian/src/Renderer.cpp` 成员函数内重复且触发命名空间作用域错误的 `extern std::string shaderPath;`。
5. **修复 Debug 断言闪退**：`code/ui/src/Manager.cpp` 的 `Manager::displayViews()` 原先 `PushStyleColor` 5 次却未弹出，已补齐 `ImGui::PopStyleColor(5);`。

## 7. 常见问题排查

- **启动报缺少 `glfw3.dll` / `libstdc++-6.dll`**：确认 `C:\msys64\ucrt64\bin` 在系统 `PATH` 中；若从外部双击启动找不到 DLL，重启终端或在 PowerShell 中临时 `$env:PATH = "C:\msys64\ucrt64\bin;$env:PATH"`。
- **提示 `shader file open failed` 或 `Failed to load texture`**：确认 `code/resources/shaders` 和 `code/resources/pictures` 未被移动；如改过构建目录，可重新执行一次 `cmake -S code -B ...` 刷新 `FLUID_SIM_RESOURCE_DIR`。
- **重新编译提示无法覆盖 `FluidSimulationSystem.exe`**：先关闭正在运行的窗口或结束调试会话再编译。
- **Debug 模式运行很卡 / 帧率低**：流体仿真计算密集，开发调试用 Debug，对比效果与跑 3D 时请切换到 `MinGW Release`。
- **窗口创建失败 / OpenGL 初始化失败**：检查显卡驱动是否支持 OpenGL 3.3 Core Profile；远程桌面或虚拟环境可能不支持所需版本。
