# 🪓 ClickerGame: 나무꾼 클리커

나무를 눌러 코인을 모으고, 코인으로 업그레이드와 자동으로 코인을 모아 주는 동물을 사는 클리커 게임입니다. Unity 수업 실습으로 만들었습니다.

<p>
  <img src="Assets/Png/Woodcutter1.png" height="96" alt="나무꾼">
  <img src="Assets/Png/Tree.png" height="96" alt="나무">
  <img src="Assets/Png/Beaver.png" height="72" alt="비버">
  <img src="Assets/Png/woodpecker.png" height="72" alt="딱따구리">
  <img src="Assets/Png/Coin.png" height="40" alt="코인">
</p>

| | |
|---|---|
| **종류** | 대학 수업 실습 (Unity 2D) |
| **올린 때** | 2025.9 |
| **도구** | Unity 6 (6000.0.47f1), C#, TextMeshPro |

## 규칙

1. 시작 화면에서 시작을 누릅니다.
2. 화면(버튼이 아닌 곳)을 누르면 나무꾼이 도끼질하고 코인을 얻습니다. 누른 자리에 얻은 코인(`1G`)이 떠올랐다가 사라집니다.
3. **Gold 업그레이드**: 누를 때마다 얻는 코인이 1씩 늘어납니다. 비용은 10G에서 시작해 살 때마다 1.5배가 됩니다.
4. **비버**: Gold 업그레이드 5단계에서 열립니다. 사면 1초마다 코인을 자동으로 모아 줍니다(초당 10G부터, 단계마다 1.5배. 사는 값은 80G부터 1.3배).
5. **딱따구리**: Gold 업그레이드 15단계에서 열립니다. 1초마다 100G부터 모아 주고(단계마다 1.6배), 5단계까지 사면 GAME CLEAR 화면이 나옵니다. 여기서 다시 시작할 수 있습니다.

## 구현한 것

| 스크립트 | 하는 일 |
|---|---|
| [`CoinManager.cs`](Assets/Scripts/CoinManager.cs) | 코인을 한곳에서 관리(싱글턴). 더하기 · 쓰기 · 화면 글자 갱신 |
| [`ClickManager.cs`](Assets/Scripts/ClickManager.cs) | 버튼 위가 아닌 곳을 누르면 도끼질 애니메이션, 코인 추가, 누른 자리에 팝업 |
| [`CoinPopup.cs`](Assets/Scripts/CoinPopup.cs) | 팝업 글자가 위로 떠오르며 흐려지다 사라짐 |
| [`UpgradeCoinButton.cs`](Assets/Scripts/UpgradeCoinButton.cs) | Gold 업그레이드. 비용 = 10 × 1.5^단계 |
| [`AutoHuntUnlocker.cs`](Assets/Scripts/AutoHuntUnlocker.cs) | 업그레이드 단계를 보고 비버(5) · 딱따구리(15) 잠금을 품 |
| [`BeaberManager.cs`](Assets/Scripts/BeaberManager.cs), [`WoodpeckerManager.cs`](Assets/Scripts/WoodpeckerManager.cs) | 구매, 다음 비용 계산, 코루틴으로 1초마다 자동 수입. 딱따구리 5단계에서 클리어 화면 |
| [`GameStartManger.cs`](Assets/Scripts/GameStartManger.cs), [`GameClearManager1.cs`](Assets/Scripts/GameClearManager1.cs) | 시작 화면 닫기, 클리어 뒤 장면 다시 불러오기 |

## 실행

1. Unity Hub에서 Unity 6000.0.47f1로 이 폴더를 엽니다.
2. `Assets/save3.unity`(빌드에 들어가는 장면)를 열고 Play를 누릅니다.
