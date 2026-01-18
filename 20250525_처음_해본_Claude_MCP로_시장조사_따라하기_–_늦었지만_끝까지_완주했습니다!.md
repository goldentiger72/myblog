# 처음 해본 Claude MCP로 시장조사 따라하기 – 늦었지만 끝까지 완주했습니다!

- **작성일**: 2025-05-25
- **URL**: [https://www.gpters.org/data-science/post/followed-market-research-first-mzT2tUQwX2c9AxS](https://www.gpters.org/data-science/post/followed-market-research-first-mzT2tUQwX2c9AxS)

## 요약
[
## 처음 해본 Claude MCP로 시장조사 따라하기 – 늦었지만 끝까지 완주했습니다!
](/data-science/post/followed-market-research-first-mzT2tUQwX2c9AxS)

## 소개

16기 CTO & 스타트업실험실 2주차 오프라인 모임에서

타이칸님의 실습 세션을 따라, MCP 도구들을 활용한 시장조사 미션을 수행했습니다.

처음엔 모임 장소와 시간을 착각해 한참 늦었지만 😅,

친절한 요약 자료와 주변 분들의 도움으로 무사히 따라갈 수 있었어요.

주제는
“30대 남성 기능성 화장품”
이었고, 상품 조사 → SNS 반응 확인 → 광고 전략 분석의 세 단계를 진행했습니다.

## 진행 방법

### 🛒 1단계: 상품조사 (Playwright MCP)

- 목표
: 쿠팡에서 상위 10개 제품 정보 수집

- 프롬프트
:

사본

```
Playwrite MCP를 이용해서 "30대 남성 기능성 화장품" 관련 상품을
쿠팡에서 검색해서 상위 제품 10개의 상품명과 회사, 가격, 판매량을 조사해주세요
이 내용을 구글 스프레드 시트에 정리해주세요
```

- 성과
: 상품명, 브랜드, 가격, 판매량 정보를 자동으로 스프레드 시트에 기록 완료 🎉

![한국어 텍스트가 장착 된 Google 스프레드 시트의 스크린 샷](https://tribe-s3-production.imgix.net/B411pgHksb65m9ADEVZXr?auto=compress,format)

### 📸 2단계: 인스타그램 포스트 조사 (Apify MCP)

- 목표
: 1등 상품의 인스타그램 포스트 스크랩

- 프롬프트
:

사본

```
이 스프레드 시트의 제품정보 시트에서
1등 상품을 포스팅한 인스타그램 포스트를 Apify MCP를 사용해서 스크랩해서 정리해주세요
{{구글시트 주소}}에 새로운 시트를 추가해서 정리해주세요
```

- 성과
: 관련 포스트 이미지, 텍스트, 계정 정보 등을 시트로 자동 정리 📄

![한국 텍스트가있는 Google 스프레드 시트의 스크린 샷](https://tribe-s3-production.imgix.net/UHJGF1bROxtEzvFxtrD8t?auto=compress,format)

### 📢 3단계: 광고 라이브러리 분석 (Apify MCP)

- 목표
: 해당 브랜드의 광고 전략 파악

- 프롬프트
:

사본

```
{{구글시트 주소}}의 {{시트이름}}을 확인해서
APIfy MCP로 해당 브랜드의 광고 라이브러리를 확인해서 광고전략을 분석해주세요
```

- 클로드 한계치 도달 쩝쩝! 이걸 어떻게 해결해? 일단 클로드에게 물어봤어요.

![한국 문자 메시지의 스크린 샷](https://tribe-s3-production.imgix.net/dadEBbjFDzLcR7qCDXaxT?auto=compress,format)

달리 쉬운 방법 없어보여

이전 채팅창 진행된 내용 모두 복사/붙여넣기 하였어요.

결과내용은 md파일로 저장해서 첨부하여

이전 중단된 작업을 계속 진행해달라고 요청하여 완성~~

![한국 문자 메시지의 스크린 샷](https://tribe-s3-production.imgix.net/OHpBgAhaq34bivSXT13Qk?auto=compress,format)

- 성과
: 광고 문구, 포맷, 타겟팅 방식 등 정리 완료 ✅

![한국어 웹 사이트의 스크린 샷](https://tribe-s3-production.imgix.net/Myq2flqC0u94o9BKNNC3F?auto=compress,format)

![한국어 텍스트가 장착 된 Google 스프레드 시트의 스크린 샷](https://tribe-s3-production.imgix.net/9u1nngmlGzoRoasi73buq?auto=compress,format)

### 사용한 도구들

- Claude Desktop

- Node.js + Playwright MCP + Apify MCP

- Google Sheet MCP 연동

- Git 설치 및 JSON 설정 필요

## 결과와 배운 점

- 진행 중간에 들어가서 모임에 방해가 된점 죄송합니다^^ 꾸우벅~~

(장소와 시간을 잘못 알고 옆에 건물에 있었어요ㅠㅠ)

- 🕓 늦게 도착했지만 타이칸님의 정리된 자료 덕분에 완주 성공!

- MCP 셋업이 생각보다 까다롭고, 중간 JSON 설정 오류와 Git 설치 등 진입장벽이 있었어요

- 클로드와 MCP 연동하려면 깃이 필요하다는 걸 현장에서야 깨달음 😅

- 친절하게 안내해주신 타이칸님, 댕댕이멍멍님께 너무 감사한 하루였습니다 🙏

가장 크게 느낀 점은,
자동화 툴을 잘 쓰려면 '준비된 환경 + 도움받을 커뮤니티'가 중요하다
는 것! 다음에는 늦지 않게 가서 더 집중하고 싶어요 😊

## 도움 받은 글

- 타이칸님의 실습 가이드 문서

- 댕댕이멍멍님의 실시간 질문 응답 😄

더 보기

[16기 CTO
](/search?query=16%EA%B8%B0%20CTO&type=post)
[16기 스타트업실험실
](/search?query=16%EA%B8%B0%20%EC%8A%A4%ED%83%80%ED%8A%B8%EC%97%85%EC%8B%A4%ED%97%98%EC%8B%A4&type=post)

5

[1개의 답글](/data-science/post/followed-market-research-first-mzT2tUQwX2c9AxS#replies)

---

**수집 일시**: 2026-01-18 23:16:52
