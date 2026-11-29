# Instagram Reels & Stories Resolution

## 동작 예시 / Preview

![스토리 해상도 배지 예시 / Story resolution badge demo](preview.png)

## 한국어

인스타그램 웹에서 릴스와 스토리의 해상도를 `1080 × 1920`처럼 작게 표시하는 Tampermonkey 스크립트입니다. 동영상 해상도가 바뀌거나 다음 스토리로 넘어가면 자동으로 갱신됩니다. 스토리에서는 배지가 상단 버튼 아래에 맞춰집니다.

검색·탐색에서 연 영상 게시물(`/p/`)과 동영상 팝업에서도 표시됩니다. 팝업에서는 그 안의 영상을 우선합니다.

### 설치 및 사용

1. [Tampermonkey](https://www.tampermonkey.net/)를 설치합니다.
2. 브라우저 확장 설정에서 Tampermonkey의 **사용자 스크립트 허용**을 켭니다. 항목이 없으면 [공식 안내](https://www.tampermonkey.net/faq.php#Q209)를 확인하세요.
3. [스크립트 설치](https://raw.githubusercontent.com/maniac428/instagram-reels-resolution/main/instagram-reels-resolution.user.js)를 열고 Tampermonkey의 **설치**를 누릅니다.
4. 인스타그램을 새로고침합니다.

코드만 열리면 Tampermonkey → **새 스크립트 만들기**에 전체 코드를 붙여넣고 `Ctrl+S`로 저장하세요. 업데이트할 때는 기존 스크립트의 코드를 교체합니다.

### 함께 쓰기

동영상을 고화질로 보고 싶다면 [Instagram Web Data Saver](https://github.com/zyl-fx/Instagram-web-data-saver)도 함께 사용해 보세요. Data Saver에서 **Best → Reload to apply**를 선택하면 인스타그램이 제공한 후보 중 높은 화질을 우선합니다. 이 배지로 실제 재생 해상도를 확인할 수 있습니다.

## English

A Tampermonkey script that displays the resolution of Instagram Reels and Stories on the web in a small badge such as `1080 × 1920`. It updates when the video resolution changes or you move to the next story. On Stories, the badge sits below the top controls.

Also supports video posts opened from Search or Explore (`/p/`) and video dialogs. While a dialog is open, the badge follows the video inside it.

### Installation and usage

1. Install [Tampermonkey](https://www.tampermonkey.net/).
2. Enable **Allow User Scripts** for Tampermonkey in your browser’s extension settings. If the option is missing, see the [official guide](https://www.tampermonkey.net/faq.php#Q209).
3. Open [Install script](https://raw.githubusercontent.com/maniac428/instagram-reels-resolution/main/instagram-reels-resolution.user.js) and click **Install** in Tampermonkey.
4. Refresh Instagram.

If the link only shows code, paste the full code into Tampermonkey → **Create a new script** and press `Ctrl+S`. To update, replace the code in your existing script.

### Use both scripts together

For higher-quality video, try [Instagram Web Data Saver](https://github.com/zyl-fx/Instagram-web-data-saver) alongside this script. Choose **Best → Reload to apply** in Data Saver to prefer higher-quality streams offered by Instagram. Use this badge to check the resolution that actually plays.


---

<sub>검색어 · Search keywords<br>
한국어: 인스타그램 화질 확인 · 릴스 해상도 표시 · 스토리 해상도 · 동영상 해상도 배지 · 템퍼몽키<br>
English: Instagram Reels resolution · Stories video resolution · video quality checker · resolution overlay · Tampermonkey userscript</sub>
