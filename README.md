# LampSeeker

**AI Agent / Knowledge Graphs · CAD & 3D Tooling · SLAM, Guidance & Embedded Prototyping.**  
모델·온톨로지·임베디드 코드를 한 파이프라인으로 묶어 시뮬레이션과 하드웨어 경계에서 실제로 검증합니다.

| Swarm Launch (UE 5.8 · Seoul) | HMARL Tactical Policy & Intercept |
| :---: | :---: |
| <a href="https://lampseeker.github.io/"><img src="assets/takeoff.webp" alt="Arsenal Bird launching 24 drones over Seoul with clean HMARL policy HUD" width="100%"></a> | <a href="https://lampseeker.github.io/"><img src="assets/intercept.webp" alt="Live missile approach and HMARL multi-agent drone interception over the Han River" width="100%"></a> |

*Click either clip to watch HD video and try the live Three.js + `core.wasm` 3D interception sandbox at [lampseeker.github.io](https://lampseeker.github.io/).*

---

## At a Glance

- **Active systems (4):** `cad-assembly-explorer` · `TEST_Guidance` · `WorldGraph` · `ReconDrone`
- **Embedded & Flight:** `C++20` 정적 메모리 코어 (`OCSORTCore` 46.2 KB, 힙 할당 0), `921600 bps` UART1 (`CRC16-CCITT`), ESP-IDF v5.5.7 QEMU 검증 완료 (`Bench` / `Sim` — 실물 보드 주기·비행 시험 예정)
- **SLAM & Recon:** Unreal Engine 5.8 + RTAB-Map keyframe SLAM + Protobuf/TCP 브리지 (`Sim` — M1~M5 단계 검증 기록)
- **CAD & Knowledge:** SPEAR 조립체 69개 부품 / 62개 고유 메시, RDF TTL 온톨로지 + `sqlite-vec` 35차원 형상 검색 + NASA `fmdtools` 고장 전파 (`Bench` — 로컬 프로토타입 검증)

---

## Pipeline

```text
CAD / Sensor Data  →  Index, Ontology & SLAM  →  Simulation / Web Viewer / MCU
  (FreeCAD · RGB-D     (TTL · sqlite-vec ·        (Three.js · core.wasm · UE 5.8 ·
   · OV5647 · RSS)      RTAB-Map · InEKF)          XIAO ESP32-S3 · Grove AI V2)
```

---

## Featured Projects

| Repository | Summary | Core Stack | Status / Evidence |
| :--- | :--- | :--- | :--- |
| [cad-assembly-explorer](https://github.com/LampSeeker/cad-assembly-explorer) | FreeCAD 조립체를 TTL 온톨로지·형상 인덱스·FCL 간섭 검사·고장 전파 시뮬레이션으로 탐색하는 3D 웹 뷰어 | Python, `ontology.ttl` / `faults.ttl`, `shape_index.py` (`sqlite-vec`), `fault_simulation.py` (`fmdtools`), Three.js (`web/*`) | **Bench** · [`docs/fault-playback.png`](https://github.com/LampSeeker/cad-assembly-explorer/blob/main/docs/fault-playback.png) · SPEAR 69 parts / 62 meshes, XIAO +1 mm 간섭 계산 (`2.409 → 1.424 mm`) |
| [TEST_Guidance](https://github.com/LampSeeker/TEST_Guidance) | 온보드 비전(OV5647 160° + Grove AI V2) → XIAO ESP32-S3 정적 C++20 코어(OC-SORT · InEKF · 3D PNG/APN) 자율 요격 및 멀티 에이전트 비행 실험실 | C++20 (`-fno-exceptions`), Eigen3, ESP-IDF v5.5.7, UART1 `921600 bps`, Three.js + `core.wasm`, UE 5.8 SkyCarrier | **Sim / Bench** · QEMU `3,223 µs` / 스택 여유 `5,340 B` / 힙 `0 B`, `float` vs `double` 오차 `2e-6 m/s²`, UE 편대 재합류 `1,024 / 1,024` (`TODO: public 전환 및 기본 브랜치 머지 확인`) |
| [WorldGraph](https://github.com/LampSeeker/WorldGraph) | 출처·시간·판본을 보존하는 세계 지식 분석 작업실. 문서 분할 추출·원문 검증 격리·조건부 자동 채택 파이프라인 | Python 3.12 (`uv`), PostgreSQL + PostGIS + 1024-dim DiskANN, FastAPI, Docker Compose | **Sim / Local** · `extract-v3.1` 파이프라인 및 로컬 DB/API 검증 (`TODO: public 전환 및 데모 캡처 링크`) |
| [ReconDrone](https://github.com/LampSeeker/ReconDrone) | UE 5.8 기반 하이브리드 정찰·SLAM 모노레포. 온보드 YOLO 분할·추적·키프레임 업링크 → 지상 PC RTAB-Map SLAM → AR 점군 표시 | Unreal Engine 5.8, Python, YOLO, RTAB-Map (Docker / TCP `46830`), Protobuf | **Sim / Verified (M1–M5)** · 자율비행 1단계 및 수동/자동 모드 검증 기록 (`TODO: public 전환 및 대표 캡처 링크`) |

> **상태 표기 기준:** `Sim` = 시뮬레이션/QEMU/로컬 테스트 검증 · `Bench` = 프로토타입 앱/데이터셋 실행 검증 · `Verified` = 단계별 회귀/문서화 완료. 실물 비행 시험이나 외부 운영 승인 단계가 아닌 항목은 그렇게 표시합니다.

---

## Start Here

| Explore Viewer | Graph & CAD | Embedded / Drone | Notes & Blog |
| :--- | :--- | :--- | :--- |
| [lampseeker.github.io](https://lampseeker.github.io) | [cad-assembly-explorer](https://github.com/LampSeeker/cad-assembly-explorer) | [TEST_Guidance](https://github.com/LampSeeker/TEST_Guidance) | [Daily Lab Notes](https://lampseeker.github.io) |
| [3D 유도 샌드박스](https://lampseeker.github.io/demos/guidance/) (Three.js + `core.wasm`) | 온톨로지·형상 검색·결함 전파 3D 탐색기 | XIAO ESP32-S3 · Grove AI V2 · UE 5.8 SkyCarrier · [ReconDrone](https://github.com/LampSeeker/ReconDrone) | 작업 기록 및 설계 메모 |
