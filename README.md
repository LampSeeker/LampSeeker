# LampSeeker

**물리 기반 3D 시뮬레이션과 비전·제어 알고리즘을 설계하고, 그 위에 MARL과 온톨로지 기반 상황 인지를 결합하는 자율 시스템 개발자입니다.**  
*Developing Autonomous Systems through 3D Physics Simulation, Vision-based GNC, and Ontology-augmented MARL.*

| Swarm Launch (UE 5.8 · Seoul) | HMARL Tactical Policy & Intercept |
| :---: | :---: |
| ![Arsenal Bird launching 24 drones over Seoul with clean HMARL policy HUD](assets/takeoff.webp) | ![Live missile approach and HMARL multi-agent drone interception over the Han River](assets/intercept.webp) |

*클릭하면 원본 크기로 확대됩니다 · 실시간 영상 & Three.js + `core.wasm` 샌드박스: [lampseeker-github-io.pages.dev/demos/guidance/](https://lampseeker-github-io.pages.dev/demos/guidance/)*

---

## Focus

- **3D Simulation & GNC** — 유도·제어(Vector PNG / TPNG / APN), 6-DOF 동역학, 센서 지연·노이즈·차폐를 반영한 폐루프 시뮬레이터(UE 5.8, Three.js/`core.wasm`)와 임베디드 C++20 정적 메모리 코어를 설계·검증합니다.
- **Vision & State Estimation** — 광각 카메라(OV5647 `160°` / `33 ms`) 기반 탐지·추적(`OC-SORT`), `SE₂(3)` InEKF 상태 추정, 키프레임 `RTAB-Map` SLAM 파이프라인을 구축합니다.
- **MARL & Ontology-Driven Decision** — 다중 에이전트 강화학습(`HMARL`)과 RDF/TTL 지식 그래프·시맨틱 모델링을 결합해, 상태 추상화·역할 할당·고장/안전 규칙 검증이 가능한 의사결정 구조를 연구합니다.

---

## At a Glance

- **Active systems (5):** `SkyCarrier` · `TEST_Guidance` · `ReconDrone` · `cad-assembly-explorer` · `WorldGraph`
- **Multi-Agent & GNC (`SkyCarrier`):** UE 5.8 서울 상공 모함·군집 HMARL, 통신 단절·재합류 `1,024 / 1,024` (평균 `2.71 s`, 최소 여유 `17.62 m`), 항모 1:1 승률 `81%` (`Sim` / `Verified`)
- **Embedded Interceptor (`TEST_Guidance`):** C++20 정적 코어(`OCSORTCore` 46.2 KB, 힙 `0 B`), `921600 bps` UART1 (`CRC16-CCITT`), ESP-IDF v5.5.7 QEMU `3,082 µs` / 스택 여유 `5,340 B`, `float` vs `double` 오차 `2e-6 m/s²` (`Sim` / `Bench`)
- **SLAM & Semantic Graphs:** UE 5.8 + `RTAB-Map` SLAM(`M1–M5` 검증), SPEAR 69부품 RDF/TTL 온톨로지 + `sqlite-vec` 35차원 형상 검색 + NASA `fmdtools` 고장 전파 (`Bench`)

---

## Pipeline

```text
3D Sim & Sensor Data  →  Vision, SLAM & Ontology  →  GNC & MARL Decision  →  Viewer / MCU
 (UE 5.8 · OV5647 ·       (OC-SORT · InEKF ·          (PNG/APN · HMARL ·     (XIAO ESP32-S3 ·
  FreeCAD · RSS)           RTAB-Map · TTL / Graph)     Safety Guardrails)     Three.js · AR)
```

---

## Featured Projects

| Repository | Summary | Core Stack | Status / Evidence |
| :--- | :--- | :--- | :--- |
| [SkyCarrier](https://github.com/LampSeeker/SkyCarrier) | UE 5.8 서울 상공 아스널 버드·군집 HMARL, 편대 통신 단절·재합류 및 1:1 항모전 시뮬레이터 | Unreal Engine 5.8, C++20, Cesium, HMARL, `F6` 드론 추격 캠 | **Sim / Verified** · 편대 재합류 `1,024/1,024`, 항모전 승률 `81%` |
| [TEST_Guidance](https://github.com/LampSeeker/TEST_Guidance) | 온보드 비전(OV5647 `160°` + Grove AI V2) → XIAO ESP32-S3 정적 C++20 코어 자율 요격 파이프라인 | C++20 (`-fno-exceptions`), Eigen3, ESP-IDF v5.5.7, UART1 `921600 bps`, Three.js + `core.wasm` | **Sim / Bench** · QEMU `3,082 µs`, 스택 여유 `5,340 B`, 힙 `0 B`, `float`/`double` 오차 `2e-6` |
| [ReconDrone](https://github.com/LampSeeker/ReconDrone) | UE 5.8 기반 하이브리드 정찰·SLAM 모노레포. 온보드 YOLO 분할·키프레임 업링크 → 지상 PC RTAB-Map SLAM → AR 점군 | Unreal Engine 5.8, Python, YOLO, RTAB-Map (TCP `46830`), Protobuf | **Sim / Verified (M1–M5)** · 자율비행 1단계 및 수동/자동 모드 검증 |
| [cad-assembly-explorer](https://github.com/LampSeeker/cad-assembly-explorer) | FreeCAD 조립체를 RDF/TTL 온톨로지·형상 인덱스·FCL 간섭 검사·고장 전파로 탐색하는 3D 웹 뷰어 | Python, `ontology.ttl` / `faults.ttl`, `sqlite-vec`, `fmdtools`, Three.js | **Bench** · [`fault-playback.png`](https://github.com/LampSeeker/cad-assembly-explorer/blob/main/docs/fault-playback.png) · SPEAR 69 parts / 62 meshes |
| [WorldGraph](https://github.com/LampSeeker/WorldGraph) | 출처·시간·판본을 보존하는 세계 지식 그래프 분석 작업실 (분할 추출·검증 격리·조건부 채택) | Python 3.12 (`uv`), PostgreSQL + PostGIS + DiskANN, FastAPI, Docker | **Sim / Local** · `extract-v3.1` 파이프라인 검증 |

> **상태 기준:** `Sim` = 시뮬레이션/QEMU/로컬 테스트 · `Bench` = 프로토타입 실행 측정 · `Verified` = 단계별 회귀/문서화 완료.

---

## Start Here

| Live Sandbox | GNC & MARL | SLAM & Vision | Ontology & Notes |
| :--- | :--- | :--- | :--- |
| [lampseeker.github.io](https://lampseeker.github.io/) | [SkyCarrier](https://github.com/LampSeeker/SkyCarrier) · [TEST_Guidance](https://github.com/LampSeeker/TEST_Guidance) | [ReconDrone](https://github.com/LampSeeker/ReconDrone) | [cad-assembly-explorer](https://github.com/LampSeeker/cad-assembly-explorer) · [WorldGraph](https://github.com/LampSeeker/WorldGraph) |
| Three.js + `core.wasm` 요격 샌드박스 & 영상 | UE 5.8 군집 HMARL · XIAO ESP32-S3 유도 코어 | UE 5.8 + RTAB-Map SLAM · AR 점군 | RDF/TTL 온톨로지 · 지식 그래프 · 작업 기록 |
