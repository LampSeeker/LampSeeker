<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
    <img alt="LampSeeker — Autonomous Systems · GNC · MARL" src="assets/header-light.svg" width="100%" />
  </picture>
</div>

<p align="center">
  물리 기반 3D 시뮬레이션과 비전·제어 알고리즘 위에 MARL과 온톨로지 기반 상황 인지를 결합합니다.<br/>
  <sub><a href="https://lampseeker.github.io/">Blog</a> · <a href="https://lampseeker-github-io.pages.dev/demos/guidance/">3D Sandbox (WASM)</a> · <a href="https://github.com/LampSeeker?tab=repositories">Repositories</a></sub>
</p>

<table width="100%">
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/LampSeeker/SkyCarrier"><img src="assets/takeoff.webp" alt="SkyCarrier swarm launch over Seoul" width="100%" /></a><br/>
      <sub><b>SkyCarrier</b> · Swarm Launch (UE 5.8)</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/LampSeeker/SkyCarrier"><img src="assets/intercept.webp" alt="SkyCarrier HMARL intercept over Han River" width="100%" /></a><br/>
      <sub><b>SkyCarrier</b> · HMARL Intercept</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://lampseeker-github-io.pages.dev/demos/guidance/"><img src="assets/nanointercept.webp" alt="NanoIntercept 3D WebAssembly sandbox" width="100%" /></a><br/>
      <sub><b>NanoIntercept</b> · Live 3D Sandbox</sub>
    </td>
  </tr>
</table>

```yaml
focus:
  sim:      UE 5.8, Three.js / core.wasm, 6-DOF closed-loop dynamics
  vision:   OC-SORT, SE2(3) Right-InEKF, RTAB-Map SLAM, OV5647 (160° / 33 ms)
  decision: PNG / TPNG / APN, HMARL, RDF/TTL ontology & fault propagation
  runtime:  Zero-Heap C++20 (0 B), ESP32-S3, Python, PostgreSQL + PostGIS
```

## Active Systems

| Repository | What it does | Evidence |
| :--- | :--- | :--- |
| [**SkyCarrier**](https://github.com/LampSeeker/SkyCarrier) | UE 5.8 서울 상공 모함·군집 HMARL, 통신 단절·재합류 및 1:1 항모전 | `Sim / Verified` · 재합류 `1,024/1,024` · 승률 `81%` |
| [**NanoIntercept**](https://github.com/LampSeeker/NanoIntercept) | 비전(`OV5647` + Grove AI V2) → `XIAO ESP32-S3` Zero-Heap C++20 자율 요격 · `AeroKit` SDK | `Sim / QEMU` · 힙 `0 B` · `8.61×` vs Python · `3,082 µs` |
| [**ReconDrone**](https://github.com/LampSeeker/ReconDrone) | UE 5.8 정찰·SLAM 모노레포 (YOLO 분할 → `RTAB-Map` → AR 점군) | `Sim / Verified` · `M1–M5` 자율비행 1단계 검증 |
| [**cad-assembly-explorer**](https://github.com/LampSeeker/cad-assembly-explorer) | FreeCAD 조립체 → `RDF/TTL` 온톨로지 · 형상 검색 · FCL 간섭 · 고장 전파 뷰어 | `Bench` · SPEAR 69 parts / 62 meshes |
| [**WorldGraph**](https://github.com/LampSeeker/WorldGraph) | 출처·시간·판본을 보존하는 세계 지식 그래프 분석 작업실 | `Sim / Local` · `extract-v3.1` 파이프라인 |

<p align="right">
  <sub><code>Sim</code> 시뮬레이션/QEMU/로컬 · <code>Bench</code> 프로토타입 실측 · <code>Verified</code> 단계별 회귀 완료</sub>
</p>
