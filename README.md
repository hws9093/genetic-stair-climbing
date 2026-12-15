# 유전 알고리즘으로 계단 오르기

Unity · C# · 물리 시뮬레이션

처음부터 계단을 오르게 하는 대신 평지에서 전진을 학습한 뒤 계단에 적응시키는 3D 시뮬레이션입니다.

![Unity에서 관절을 가진 보행 개체를 실행하고 세대 지표를 확인하는 모습](media/simulation.jpg)

## 구현에서 고민한 점

관절에 적용하는 동작을 유전체로 표현하고, 개체를 여러 번 실행해 결과를 비교합니다. 학습 관리, 유전체, 관절 제어를 분리해서 어떤 결과로 다음 세대를 선택하고 어떤 값이 실제 관절에 적용되는지 나눠 볼 수 있습니다.

## 코드 읽는 순서

[GAManager.cs](Assets/Scripts/GAManager.cs) → [Genome.cs](Assets/Scripts/Genome.cs) → [RagdollAgent.cs](Assets/Scripts/RagdollAgent.cs).

## 구현 흐름

유전체가 관절 동작을 표현하고 Agent가 물리 시뮬레이션에서 적용합니다. Manager는 개체의 점수를 계산하고 학습 결과를 비교합니다. 최고·평균 점수와 계단 높이를 기록해서, 점수 변화가 난이도 변화와 함께 발생했는지 볼 수 있습니다.

## 실행·공개 범위

[ProjectVersion.txt](ProjectSettings/ProjectVersion.txt)에 적힌 Unity 버전과 Assets/Scenes를 참고하세요. 실제 로봇에서 검증한 결과는 아닙니다.

## 검증과 한계

스크린샷은 시뮬레이션 장면을 보여줍니다. 실제 로봇 성능이나 다양한 초기 조건에서의 성능은 확인하지 않았습니다.

## 포트폴리오

[전체 프로젝트 목록](https://github.com/hws9093/project-portfolio)
