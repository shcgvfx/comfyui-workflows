# ComfyUI 3D Workflows

이미지로 3D 메시를 만들고 텍스처를 입히거나 캐릭터를 리깅하는 ComfyUI 워크플로 모음입니다.

## Direct3D-V3 + UltraTex MultiView

[워크플로 JSON 열기](3d/mesh/FaceCropped_Direct3D_with_Ultratex_MultiView.json)

이 워크플로는 [PixelArtistry](https://github.com/pixelartistry)의 [PixelArtistry-Direct3D-V3](https://github.com/pixelartistry/PixelArtistry-Direct3D-V3)를 참고해 구성했습니다. Direct3D-V3와 UltraTex 설치 방법 및 예제는 해당 프로젝트의 README에서 확인할 수 있습니다.

### 입력 이미지

ComfyUI에서 JSON을 열고 번호가 표시된 네 개의 이미지 로더에 같은 캐릭터의 이미지를 넣습니다.

| 번호 | 입력 | 용도 |
| --- | --- | --- |
| 1 | 고해상도 정면 컬러 이미지 | 얼굴 검출과 텍스처 기준 |
| 2 | 흰 배경의 정면 클레이 이미지 | 3D 형태 생성과 전경 마스크 추출 |
| 3 | 오른쪽 측면 컬러 이미지 | 측면 텍스처 참조 |
| 4 | 후면 컬러 이미지 | 후면 텍스처 참조 |

클레이 이미지에서 추출한 마스크를 컬러 이미지 크기에 맞춰 사용하므로 정면 두 장의 구도와 캐릭터 위치를 맞춰 주세요.

### 실행 및 결과 확인

1. 누락된 커스텀 노드를 설치하고 각 모델 로더에서 로컬 모델 파일을 선택합니다.
2. 실행 후 얼굴 비교 미리보기에서 컬러 이미지와 클레이 이미지의 얼굴이 같은 범위로 잘렸는지 확인합니다.
3. Direct3D-V3와 VecShape로 생성·정제한 메시를 확인합니다. UltraTex 단계에서는 UV를 펼치고 여러 시점의 텍스처를 생성해 메시에 베이킹합니다.
4. 텍스처 미리보기와 최종 3D 모델을 확인합니다. 텍스처가 적용된 GLB의 저장 경로와 파일명은 **Save textured model** 노드에서 확인할 수 있습니다.

## 다른 워크플로

| 작업 | JSON |
| --- | --- |
| 메시 생성 및 구멍 메우기 | [Pixal3D Body & Face](3d/mesh/Pixal3D_body_face_fast_fill_holes.json) |
| 기존 스키닝을 유지하는 GLB 리깅 | [UniRig Preserve Skin Rigging](3d/rigging/UniRig_GLB_preserve_skin_rigging.json) |
| 스켈레톤만 생성 | [UniRig Skeleton Only](3d/rigging/UniRig_skeleton_only_preview.json) |
