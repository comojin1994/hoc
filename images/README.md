# 필요한 이미지 목록

발표자료(`index.html`)에서 사용할 이미지 파일을 이 디렉토리에 배치하세요.

---

## 필수 이미지

| 파일명 | 슬라이드 | 설명 | 권장 크기 |
|--------|---------|------|----------|
| _(없음)_ | — | 필수 이미지 없음 | — |

---

## 선택 이미지 (품질 향상용)

| 파일명 | 슬라이드 | 설명 | 권장 크기 |
|--------|---------|------|----------|
| `profile.jpg` | Slide 1 (타이틀) | 발표자 프로필 사진 | 112×112px 이상, 정방형 |
| `hoc-diagram.png` | Slide 2 (HOC란?) | HOC 개념 다이어그램 — "컴포넌트 IN → HOC 함수 → 강화된 컴포넌트 OUT" 흐름을 나타내는 도식 | 600×400px 이상 |
| `withauth-demo.gif` | Slide 4 (구현 예시) | withAuth HOC 동작 화면 — 미인증 시 로그인 페이지 리다이렉트, 인증 시 원본 페이지 렌더링 | 800×500px 이상 |

---

## 이미지 교체 방법

`index.html` 내 `<div class="img-placeholder">` 블록을 찾아
해당 위치에 `<img>` 태그로 교체하세요.

```html
<!-- 변경 전 -->
<div class="img-placeholder">
  <span class="icon">🖼️</span>
  <span class="label">개념 다이어그램</span>
  <span class="desc">...</span>
</div>

<!-- 변경 후 -->
<img src="images/hoc-diagram.png" alt="HOC 개념 다이어그램"
     style="width:100%; height:100%; object-fit:contain; border-radius:12px;" />
```
