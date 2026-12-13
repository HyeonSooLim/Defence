# CAT HERO (Defence)

6각형 타일 맵 위에서 주사위를 굴려 아군을 소환하고, 동일 캐릭터를 드래그 앤 드롭으로 합성(Merge)해 몰려오는 몬스터 웨이브를 막아내는 **모바일 3D 타워 디펜스 게임**입니다.

---

## 🛠 개발 환경

- **Engine**: Unity `2022.3.62f2` (URP 3D)
- **Platform**: Android
- **Team**: 기획 1, 아트 2, 프로그래머 1 (클라이언트 개발 · 툴 개발 · 최적화 · 빌드 전담)
- **Packages & Tech**: Addressables, UniTask, MessagePack / MasterMemory, MiniExcel, Newtonsoft.Json, DOTween, Odin Inspector, AI Navigation (`NavMeshSurface`), uGUI, TextMeshPro, SpriteAtlas

---

## 🎮 핵심 게임플레이 (Core Loop)

1. **웨이브 & 경로 기반 전투**
   - 6각형 타일 맵 위에 아군 소환 구역과 적 이동 경로가 분리되어 있으며, 몬스터는 `NavMeshSurface` 위에서 지정된 `WayPoint` 경로를 따라 이동합니다.
2. **주사위 확률 소환 & 머지(Merge) 성장**
   - 몬스터 처치로 획득한 비용으로 주사위를 굴려 속성에 맞는 무작위 아군을 소환합니다.
   - 같은 종류·레벨의 캐릭터를 드래그 앤 드롭으로 합성해 상위 등급으로 성장시킵니다.
3. **육각 타일 사거리 계산 & 패배 조건**
   - 이동 중인 적의 월드 좌표를 Axial 육각 타일 좌표 `(q, r)`로 실시간 변환해 타일 단위 공격 사거리를 계산합니다.
   - 적이 소멸점에 도달할 때마다 플레이어 체력이 감소하며, 체력이 0이 되면 게임 오버됩니다.

---

## 🏗 아키텍처 & 최적화 포인트

- **데이터 주도 파이프라인**: Google Sheets / Excel 데이터를 `TableConverter`와 자동 코드 생성기(`TableImporterGeneratorEditor`)로 변환해 개발 단계에서는 **JSON**, 릴리즈 빌드에서는 **MessagePack 바이너리**로 `DataManager`에 비동기 캐싱합니다.
- **이벤트 버스 (`EventManager`)**: `GameEvent` 풀링과 델리게이트 매핑으로 모듈 간 직접 참조를 제거하고, `#if UNITY_EDITOR || DEVELOPMENT_BUILD` 분기로 개발 시 예외 추적과 릴리즈 성능을 동시에 확보했습니다.
- **협업 중심 3-씬 구조**: `MainWorkSpace`(상주) · `BattleWorkSpace`(클라이언트 동적 로드) · `Stage01`(아트 배경/라이팅 전용, Addressables)로 작업 공간을 분리해 Git 버전 충돌을 방지하고 빌드 없는 리소스 업데이트 구조를 구축했습니다.
- **Addressables 리소스 풀 (`ResourcePool`)**: 참조 카운트 기반으로 에셋을 로드·캐싱하며 씬 전환 시 일괄 해제합니다.
- **렌더링 · UI 정량 최적화**:
  - **메쉬 병합 (`MeshCombiner`)**: 스테이지 6각 타일 및 배경 아틀라스 공유 오브젝트를 머티리얼별로 병합 → **`Batches 743 → 125`**, **`SetPass calls 185 → 96`**, **`Shadow casters 198 → 7`**
  - **UI 드로우 최적화**: Frame Debugger 분석으로 불필요한 `Mask` 제거 및 `TextMeshPro` 하단 루트 재배치 → **UI Draw `46 → 11`**, **`Batches 125 → 90`**, **`SetPass calls 96 → 61`**
  - **URP 픽셀 셰이더 3종**: `PixelatePost`(전체 후처리), `PixelatePostMask`(레이어 마스크 후처리), `ObjectPixelate_Toon`(SRP Batcher 호환 · `ddx`/`ddy` UV·노멀 픽셀화) 구현 및 성능 비교
  - **모바일 노치 대응**: `SafeAreaController`로 디바이스 해상도·회전 변화 시 상단 UI 앵커 자동 보정

---

## 🔧 에디터 자동화 툴

- **어드레서블 자동화 (`AddressableAutomation`)**: 지정 폴더 경로 기준으로 그룹·스키마·라벨을 자동 등록하고, 실제 경로와 주소 불일치 에셋을 검출합니다.
- **시트 → 텍스트 에셋 변환 툴 (`IntegratedToolWindow`)**: `MemoryTable` 속성 클래스를 리플렉션 스캔해 Importer 코드를 자동 생성하고 JSON/MessagePack 에셋을 일괄 출력합니다.
- **애니메이션 이벤트 에디터 (`AnimEventEditor`)**: 씬 뷰에서 캐릭터 애니메이션을 프리뷰하며 `SpawnEffect` / `SendDamage` 타이밍과 Addressables 키를 즉시 등록·저장합니다.
- **메쉬 병합 툴 (`MeshCombiner`)**: 자식 `MeshFilter`를 머티리얼 단위로 병합하고 `.asset` 파일로 저장합니다.

---

## 📁 주요 폴더 구조

```text
Defence/
├── Excel/                                  # 기획 데이터 시트 (로컬 변환용)
└── HD-ProjectNonLibrary/
    └── Assets/
        ├── AddressableAssetsData/          # Addressables 그룹·스키마·빌드 설정
        ├── GameResources/                  # Addressables 관리 리소스
        │   ├── Audio/                      # BGM / SFX
        │   ├── Effect/                     # 이펙트 프리팹
        │   ├── Font/                       # TMP 폰트 에셋
        │   ├── MessagePackBinary/          # 릴리즈용 MessagePack 바이너리 데이터
        │   ├── MessagePackJson/            # 개발용 JSON 데이터
        │   ├── Prefabs/                    # World, Battle, UI 프리팹
        │   ├── Scenes/                     # Stage01 배경 씬 (아트 작업 공간)
        │   └── SpriteAtlas/                # UI 스프라이트 아틀라스
        ├── GameScenes/WorkSpace/           # Main, Title, Lobby, Loading, Battle WorkSpace 씬
        ├── GameSource/                     # 모델, 애니메이션, 병합 메쉬, 커스텀 URP 셰이더
        └── Scripts/ProjectHD/
            ├── Battle/                     # BattleManager, 스테이지·웨이브·전투/합성 컨트롤러
            ├── Camera/                     # 카메라 제어
            ├── Data/                       # BasicData record 테이블 정의
            ├── Editor/                     # AddressableAutomation, AnimEventEditor, ToolWindow, Builder
            ├── Event/                      # EventManager, GameEvent 정의
            ├── GameData/                   # DataManager 및 테이블 캐싱
            ├── Main/                       # MainManager, SceneLoadManager
            ├── Rendering/                  # URP ScriptableRendererFeature / VolumeComponent
            ├── UI/                         # SafeAreaController, Panel, Slot, TableView
            └── Utilities/                  # ResourcePool, StaticObjectPool, DeviceRepository, HexMath
```

---

## 🚀 실행 방법 & 관련 링크

1. 저장소 클론 또는 ZIP 다운로드 후 압축 해제
2. **Unity Hub** → `Add` → `Add project from disk` → `HD-ProjectNonLibrary` 폴더 선택 (`Unity 2022.3.62f2`)
3. 상단 툴바의 **`시작`** 버튼으로 `MainWorkSpace` 기준 런타임 플레이

- **노션 포트폴리오**: [CAT HERO 포트폴리오](https://concrete-magazine-9c6.notion.site/CAT-HERO-320a1bedb02380018f89f523984843a5)
- **플레이 영상**: [YouTube Shorts](https://youtube.com/shorts/evjhZIcDveM)
- **Android APK 다운로드**: [Naver MYBOX](https://naver.me/5SKUgViP)
- **공용 아키텍처 UPM 발전**: 본 프로젝트의 데이터·어드레서블·이벤트·에디터 툴 인프라를 추출해 [GameArchDev](https://github.com/HyeonSooLim/GameArchDev) UPM 패키지로 모듈화·고도화했습니다.
