# 원하는 포즈로 이미지 만드는 도구

## 도구 설명

- 참조 사진 한 장에서 사람의 포즈(관절 위치)를 OpenPose로 뽑아낸 뒤, 그 포즈와 **같은 자세**를 한 다른 인물/장면 이미지를 생성해주는 Colab 튜토리얼 도구입니다.
- 원래 과제 노트는 FLUX.2-klein 4B를 기반으로 안내하지만, 이 도구는 Colab 무료 GPU(T4)에서 안정적으로 돌아가도록 **Stable Diffusion 1.5 + ControlNet(OpenPose)** 조합으로 만들었습니다.

## 사용법

1. GitHub에서 `pose_tool.ipynb`를 열고, 파일 상단의 "Open in Colab" 배지(또는 Colab에서 `파일 > GitHub에서 노트 열기`로 이 저장소 URL을 붙여넣기)로 Colab에서 엽니다. 연 뒤 `런타임 > 런타임 유형 변경`에서 GPU(T4)를 선택합니다.
2. 노트 맨 위 셀부터 순서대로 실행합니다: 라이브러리 설치 → 모델 로드 → 포즈 추출(기본 데모 사진 또는 내 사진 업로드) → 이미지 생성 → 결과 저장 → (선택) 조건을 바꿔보는 실험 1·2.
3. 생성된 이미지는 Colab 런타임의 `samples/` 폴더에 저장됩니다. Colab 세션이 끝나면 이 파일들은 사라지므로, 왼쪽 파일 탐색기에서 다운로드한 뒤 이 저장소의 `samples/` 폴더에 직접 올려야 최종 제출물에 포함됩니다.

## 테스트 결과

- 포즈 1: reference_image.png[오른 손을 들고 있는 자세] → prompt = "a photo of a firefighter standing in a bright office, high quality, detailed"
negative_prompt = "blurry, low quality, extra limbs, deformed hands" → 결과: [어긋남]
- 포즈 1: reference_image.png[오른 손을 들고 있는 자세] → prompt = "a photo of a firefighter standing in a bright office, high quality, detailed"
negative_prompt = "blurry, low quality, extra limbs, deformed hands, ***fire, flames, smoke***" → 결과: [잘 됨]

- 포즈 2:  reference_image2.png[양팔을 벌려 뛰면서 춤을 추는 자세] → a photo of a ballet dancer on a stage, spotlight, high quality → 결과: [잘 됨]

## 한계

- 손가락, 발가락 등의 디테일이 뭉개짐 (일부  negative prompt로 보정 가능)
- OpenPose로는 관절 위치만을 확인하기 때문에 디테일한 방향을 제대로 인식하지 못해 include hand, include face를 true로 적용함
- 얼굴이 이상하게 나와 include face는 적용 삭제