# tela-director-windows

基于 [sfumato-ai/tela](https://github.com/sfumato-ai/tela) `v0.6.3` + TimelineDirector handoff patch 自动编译的 Windows `tela.dll`。

## 一键发布流程

### 1. 建仓推送

```bash
git init tela-director-windows && cd tela-director-windows
# 把 .github/workflows/build-tela.yml 和 tela-v063-director.patch 放进去
git add -A
git commit -m "init: tela v0.6.3 director handoff build"
git remote add origin https://github.com/<你的用户名>/tela-director-windows.git
git push -u origin main
```

### 2. 触发编译 + 发布 Release

**方式 A — 打 tag 自动发布：**
```bash
git tag v0.6.3-director.1
git push origin v0.6.3-director.1
```
Actions 自动跑完 → Release 页面出现 `tela-director-windows-x86_64-cu134.zip`。

**方式 B — 手动触发（不发布 Release，只出 artifact）：**
GitHub 仓库页 → Actions → Build tela.dll → Run workflow → 选 CUDA 变体和架构。

### 3. 部署到 ComfyUI

下载 Release zip，解压到：
```
ComfyUI/custom_nodes/ComfyUI-MiniMaxH3-TimelineDirector/tela_runtime/director/
```
确保 `tela.dll` 在该目录下，重启 ComfyUI。

## Patch 说明

`tela-v063-director.patch` 把 TimelineDirector 的 `tela_handoff.patch`（原针对 v0.5.26）移植到 v0.6.3：

| 改动 | 文件 | 内容 |
|------|------|------|
| handoff C API | `engine.h` + `c_api.cpp` | 新增 `tela_director_get_handoff` 导出 |
| RenderResult 字段 | `pipeline_types.h` | 加 `latent_audio`, `boundary_state`, `boundary_x0` |
| 动态 prefix mask | `dit.cpp` + `dit.h` | `assign_modulation` 加 step 参数 + `director_mask()` |
| 采样循环边界捕获 | `dit_sampler.cpp` | `capture_boundary` lambda + director mask 上传 |
| 请求解析 | `request.cpp` | 解析 `director_prefix` / `director_weights` |
| 管线搬运 | `pipeline.cpp` | boundary 字段从 Result 搬到 RenderResult |
| 调用点补参 | `dit_spectral.cpp` + `dit_windowed.cpp` | `assign_modulation` 调用传 step |

## CUDA 变体选择

| 变体 | 驱动要求 | 适用显卡 |
|------|---------|---------|
| cu134 | R580+ (CUDA 13.0+) | RTX 20/30/40/50 全系 |
| cu128 | R570+ (CUDA 12.8+) | 同上，驱动较旧时用 |

RTX 5070 Ti = `sm_120`，架构列表填 `120` 即可（编译最快）。要兼容多卡用 `"86;89;120"`。