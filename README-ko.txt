STAY & SEOUL v0.6 — 모바일 호환 버전

1. ZIP을 풀고 index.html, sta.html, gda.html, images 폴더를 함께 GitHub Pages에 업로드합니다.
2. STA QR: https://<계정>.github.io/<저장소>/sta.html
   GDA QR: https://<계정>.github.io/<저장소>/gda.html
   기존 index.html?stay=sta 또는 ?stay=gda도 일반 브라우저에서 지원합니다.
3. 숙소 선택은 HTML radio, 사진과 음식 목록은 HTML details로 구현했습니다. 핵심 기능은 JavaScript 없이 동작합니다.
4. 모바일 미리보기 앱에서 HTML 자체를 비활성화할 수 있으므로 실제 Safari/Chrome 브라우저에서 배포 주소를 열어주세요.
5. 숙소 사진 65장은 로컬 파일입니다. 음식/관광지는 이전 버전의 외부 공개 이미지 URL과 출처를 유지했습니다. 인터넷 연결 및 외부 호스트 허용이 필요합니다.
6. index.html, sta.html, gda.html은 같은 내용이며 기본 선택만 다릅니다. 내용을 수정할 때 세 파일을 함께 수정하세요. guide-content.json은 이전 버전에서 추출한 참고용 데이터입니다.


[v0.7 STA 사진 업데이트]
STA 음식 8종 및 주변 명소 6곳의 업로드 사진을 images/sta/guide/에 원본 그대로 저장하고 HTML에 연결했습니다. GDA 영역은 기존 그대로입니다. 국밥 및 서울 주요 명소의 외부 이미지 링크는 유지했습니다. 새 사진은 사용자 제공 자료이며, 원저작자 및 공개/상업 이용 권한이 확인되지 않았으므로 공개 배포 전 확인 바랍니다. 기존 사진출처.tsv는 v0.6 출처 이력입니다. 신규 사진은 STA_신규사진.tsv 참고.
