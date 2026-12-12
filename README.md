# pickle-meta-temp

Meta(Threads · Instagram) 공식 API에 넘길 이미지를 잠시 올려 두는 **임시 공개 이미지 호스팅** 저장소입니다.

- 이 저장소는 공개입니다. Meta가 `image_url`을 로그인 없이 직접 내려받기 때문에 공개 저장소 + GitHub Pages를 씁니다.
- 올리는 경로: `img/YYYY-MM-DD/파일명.jpg`
- 공개 URL 예: `https://hyungwook3.github.io/pickle-meta-temp/img/2026-12-12/a.jpg`
- **발행이 성공하면 그 파일은 바로 삭제 커밋**합니다(공개 노출 시간 최소화). GitHub Pages CDN 캐시에 잠시 남을 수 있습니다.
- **가족 사진, 얼굴, 주소, 차량번호 등 개인정보가 담긴 이미지는 올리지 않습니다.**
- Instagram은 JPEG만 허용합니다(PNG 실패). 4:5 세로 1080×1350, 8MB 이하, 가로 1440px 이하를 권장합니다.
- 파일명은 ASCII로, 공백 없이 씁니다. 한글 파일명과 `?query`는 피합니다.

관련 문서: `projects/unified-automation/2-meta-api/setup-guide.md` 5번 섹션
