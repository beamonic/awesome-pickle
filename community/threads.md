# Threads에서 피클에 맡겨 본 일

구청 대형폐기물 신청을 맡겼을 때 피클이 어디까지 갔을까요? 공개 후기에는 **결제창을 준비한 단계**까지 남아 있습니다. 아래에서는 환불, 정산, 체험단처럼 결과를 서로 다르게 셀 수 있는 작업도 함께 살펴봅니다.

[커뮤니티 활용 사례](README.md) · [GitHub 자료 색인](catalog.md) · [내 경험 제보하기](https://github.com/beamonic/awesome-pickle/issues/new?template=recipe-idea.yml)

## 후기에서 확인할 수 있는 단계

| 맡긴 일 | 인용 자료에 남은 결과 | 이어서 확인할 것 |
|---|---|---|
| **구청 대형폐기물 배출 신청** | 신청 절차를 진행해 결제창을 준비했다는 후기입니다. [인용 기록](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1459) | 결제확인서나 접수번호가 발급됐는지, 실제 수거됐는지 |
| **넷플릭스 구독 해지·환불** | 한 이용자가 해지와 7,000원 환불을 보고했습니다. 같은 글에서 찾았다는 지원금 34건은 신청 후보입니다. [환불 후기](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L910) · [지원금 탐색](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L919) | 환불 승인과 카드 취소 내역, 지원금 신청과 실제 지급 |
| **스마트스토어 정산 보류** | 한 판매자는 송장번호 한 자리가 빠진 주문을 찾아 수정했다고 썼습니다. 공개된 근거에는 입금액이 없습니다. [판매자 후기 출처](https://github.com/fivetaku/oheasy/blob/8d48e677546001f1fc93ae3c368d45d216855b1e/skills/oheasy/references/evidence.md#L112) | 보류 상태가 풀린 날짜와 실제 입금 |
| **체험단 신청** | 한 이용자는 결과가 나온 86건에서 당첨 0건을 기록했습니다. 다른 이용자는 약 20건 당첨을 보고했지만 전체 신청 수는 제시하지 않았습니다. [종료 86건 사례](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1162) · [당첨 제보 출처](https://github.com/fivetaku/oheasy/blob/8d48e677546001f1fc93ae3c368d45d216855b1e/skills/oheasy/references/evidence.md#L11) | 신청, 발표 대기, 당첨, 실수령을 각각 기록 |
| **계약서 접수 확인 전화** | 담당자가 부재중이라 다시 연락할 시간만 확인한 사례도 있습니다. [통화 후기](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L964) | 담당자가 계약서를 받았다고 확인했는지 |

### 내 구청에서 써 볼 요청

후기를 바탕으로 새로 작성한 예문입니다. 주소나 결제 정보를 넘기기 전에 관할 구청과 품목부터 확인할 수 있습니다.

```text
[시·군·구]에서 [품목과 크기]를 버리려고 해. 구청 공식 안내에서 해당 품목의 수수료, 배출 방법, 신청 링크를 찾아줘. 품목 후보가 여럿이면 내가 고르게 보여 줘. 접수나 결제를 하기 전에 멈추고, 지금 확인한 내용과 내가 직접 해야 할 단계를 알려줘.
```

## 어떤 일이 자주 나왔나

쏭리즈 후기집의 **게시물 49개**에 기록된 작업 106개를 원 자료의 주제로 묶었습니다. 한 글에 장보기와 카드 할인 등 여러 주제가 함께 등장하면 양쪽에서 한 번씩 셌습니다. 이 표는 후기집에 실린 글의 분포입니다. [분류에 사용한 데이터](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js)

| 주제 | 언급 게시물 | 작업 항목 | 실패·혼합·미확인으로 표시된 항목 |
|---|---:|---:|---:|
| 이벤트·체험단·포인트 | 17 | 22 | 3 |
| 콘텐츠·업무 | 14 | 21 | 0 |
| 전화 대행 | 12 | 15 | 4 |
| 메일·일정·브리핑 | 7 | 7 | 0 |
| 서류·행정 | 6 | 10 | 0 |
| 구독·요금·환불 | 6 | 9 | 0 |
| 예약·여행 | 6 | 7 | 0 |
| 장보기·가격 비교 | 5 | 6 | 0 |
| 가족·약속 | 4 | 9 | 0 |

해시스크래퍼가 별도로 모은 Threads 글 200건에는 초대 링크와 짧은 사용기도 들어 있습니다. 그 표본의 AI 감성 분류는 긍정 56%, 부정 13%였습니다. 개별 게시물의 중복 여부를 알 수 없어 위 표와 따로 인용합니다. [채널별 조사 결과](https://blog.hashscraper.com/posts/pickle-ai-agent-review-analysis-1-547-app-reviews-and-1-411-social-posts-five-stars-for-convenience-and-remaining-challenges)

## 게시물별 출처와 확인 범위

2026년 12월 5일 공개 자료가 인용한 Threads 주소를 게시물 ID 기준으로 정리했습니다. 쏭리즈 후기집 49개, 오이지의 추가 출처 4개, 아이디어 모음의 공통 출처 1개입니다. 기존 GitHub 색인에 실린 자료를 이번에는 **게시물 단위**로 묶었습니다. 한 아이디어 표의 100개 예문이 같은 글을 출처로 표시하는 경우도 있습니다.

대표 원글 3개는 비로그인 열람이 제한되어, 아래 표에는 누구나 확인할 수 있는 인용 문서도 연결했습니다. 공개 후기의 결과는 작성자 제보이며 같은 조건에서 재실행하거나 환불·입금을 확인하지 않았습니다.

<details>
<summary>게시물별 작업과 출처 펼치기</summary>

| 번호 | 한 게시물에서 소개한 일 | 후기집의 작업 항목 수 | 출처 |
|---|---|---:|---|
| 1 | 9명 단체 식당 예약 · 백숙 3마리 사전 주문 · 식당 좌석 배정 및 주차 확인 | 3 | [Threads](https://www.threads.com/@lily.allthings/post/De9I8ZLku3l) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L604) |
| 2 | 브랜드 협찬 메일 발굴과 역제안 발송 · 쿠팡 로그인 인증 메일 확인 · 웹 화면 캡처와 음성 합성으로 쇼츠 제작 | 3 | [Threads](https://www.threads.com/@goverse82/post/DfGzWOoEtR5/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L631) |
| 3 | 체육센터 정기 휴무일 전화 확인 · 여행지 주차장 차박 가능 여부 전화 확인 | 2 | [Threads](https://www.threads.com/@dut135/post/De5dJulDwgQ/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L658) |
| 4 | 리뷰 113건 작성 · KT 재약정과 부가서비스 해지 · 세무 시트 정리 · 회의 브리핑 | 4 | [Threads](https://www.threads.com/@designermyo/post/Dfw09K2k2oC/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L676) |
| 5 | 카카오톡 대화 내용 확인 · 단체 대화 요약 · 대화방 파일 검색 · 승인형 답장 | 4 | [Threads](https://www.threads.com/@yangyang123001/post/Dflpn8yEkfL/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L712) |
| 6 | 공모전 서류 작성 · 신청 서류에 서명 삽입 · 공모전 제출과 접수 회신 확인 | 3 | [Threads](https://www.threads.com/@agentic_ai_choi/post/DfWgCMCiX0m/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L748) |
| 7 | 블로그 이슈 브리핑 · 블로그 초안과 이미지 세팅 | 2 | [Threads](https://www.threads.com/@ghil_book_pic/post/Dff-1ljE8O5/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L775) |
| 8 | 토스페이먼츠 고객센터 통화와 절차 확인 | 1 | [Threads](https://www.threads.com/@thedalgun/post/DfEAqCMIEC1/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L793) |
| 9 | 세금계산서 발행 · 개인 세무처리 · 서류 제출 | 3 | [Threads](https://www.threads.com/@moonson_da/post/De0OaWwk-ze/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L802) |
| 10 | 블로그 스킨 변경 · 블로그 카테고리 변경 | 2 | [Threads](https://www.threads.com/@spring_rhea/post/DffVX-lnyl4/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L829) |
| 11 | 구독 해지 · 스토어 상품 1,000건 정리 · 광고 설정 · 서류 발급 · 수리점 연락 | 5 | [Threads](https://www.threads.com/@the_richest____/post/DftOPmxHYXO/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L847) |
| 12 | 경품 이벤트 탐색과 응모 · 이벤트 결과 매일 보고 | 2 | [Threads](https://www.threads.com/@youngjun_ai/post/Dfg3XlYDypb/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L892) |
| 13 | 넷플릭스 해지와 7천원 환불 · 지원금 34건 탐색 · 포인트 적립 | 3 | [Threads](https://www.threads.com/@huistyle_xo/post/DfoCsBCk3DR/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L910) |
| 14 | 선착순 쿠폰 확보 · 장보기 옵션과 쿠폰 결합 가격 비교 · 리뷰 작성 | 3 | [Threads](https://www.threads.com/@love_202506/post/DfoT08jE-Ld/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L937) |
| 15 | 담당자에게 계약서 접수 여부 전화 확인 | 1 | [Threads](https://www.threads.com/@hayan_sool/post/Dfim51Hkyx_/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L964) |
| 16 | 레고코리아에 무상교체 문의·접수 · 리뷰 작성 · 체험단 신청 · 부동산 자료 조사 · 블로그 초안 작성 | 5 | [Threads](https://www.threads.com/@jjing.life/post/DfjBZqDAQ2o/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L973) |
| 17 | 쿠팡 후기 작성 등 반복 작업 | 1 | [Threads](https://www.threads.com/@nyangrulog/post/DfVum2PD44h/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1018) |
| 18 | 실손보험 관련 업무 · 환급금 처리 · 현금영수증 처리 · 서류 발급 · 가족 드라이브에 사진 업로드 | 5 | [Threads](https://www.threads.com/@dr.glow_u/post/DfoiJDMk69O/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1027) |
| 19 | 기한 지난 모바일 상품권 환불 문의 예약 | 1 | [Threads](https://www.threads.com/@minimalist_eunice/post/DfpCcqdkvmD/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1072) |
| 20 | 네이버 쇼핑 밀린 리뷰 21건 등록 · 쿠팡 리뷰 48건 등록 · 사진이 포함된 네이버 쇼핑 리뷰 등록 · 네이버 쇼핑 장바구니 구매와 잘못 주문한 상품 취소 | 4 | [Threads](https://www.threads.com/@sweetp_nut/post/Dfrq44XncpB) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1081) |
| 21 | 네이버 주문 상품 배송 상태 확인 · 쇼핑몰 리뷰 작성 | 2 | [Threads](https://www.threads.com/@well_done_all/post/De_FuiCk20E) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1117) |
| 22 | 차량 정기점검 전화 예약과 가능한 날짜 조율 | 1 | [Threads](https://www.threads.com/@insightlog_/post/DetboI3Eq1r) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1135) |
| 23 | 웨딩홀 프로모션 전화 문의 | 1 | [Threads](https://www.threads.com/@mysnivy/post/Dfl0ZOlmDcv) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1144) |
| 24 | 카카오톡과 무신사 체험단 신청 | 1 | [Threads](https://www.threads.com/@upgle.me/post/DfZC-ObmKO0/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1153) |
| 25 | 무신사와 카카오 체험단 신청 | 1 | [Threads](https://www.threads.com/@gguwha_/post/Dfmga20k2CW) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1162) |
| 26 | 육아 알림장에서 준비물·서류 추출해 아침 브리핑 · 카드 실적 우선순위 관리와 결제 카드 안내 · 교통·전기차 충전·맛집을 반영한 외출 동선 · 부부 장보기·육아 준비물 시트 공유 · 가족 여행 항공 마일리지와 현금 결제 조합 비교 · 청첩장 URL에서 일정과 출발 타임라인 생성 · 통신 요금제와 선택약정 할인 확인 · 당근 매물의 사진·위치·가격 비교 · 쿠팡 포토리뷰 작성 · 로또·연금복권 발권과 당첨번호 대조 · 광고·뉴스레터 수신거부와 메일 정리 | 11 | [Threads](https://www.threads.com/@foliorbit_studio/post/Dfds7y2IL8r) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1171) |
| 27 | 네이버 리뷰 작성과 적립금 수령 | 1 | [Threads](https://www.threads.com/@goodtogo_3/post/DfdaRnWkyhl) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1270) |
| 28 | 쿠팡 미작성 리뷰 자동 등록 | 1 | [Threads](https://www.threads.com/@toscakarajan/post/DfXIYWHkzLn) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1279) |
| 29 | 네이버 리뷰 포인트 적립 | 1 | [Threads](https://www.threads.com/@myblingboss/post/DfoU1GRoFxB) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1288) |
| 30 | 무신사 체험단 신청 및 당첨 | 1 | [Threads](https://www.threads.com/@stockvest_02/post/DfBCPYiEpxb) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1297) |
| 31 | 블로그 글 오탈자 수정 | 1 | [Threads](https://www.threads.com/@daily__sedek/post/DfjVGwcE2fK) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1306) |
| 32 | 구글시트 아이디어의 장단점과 보완점 정리 | 1 | [Threads](https://www.threads.com/@_walkingfox_/post/DfdXLGADzbF) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1315) |
| 33 | 시장조사와 자료 정리 · 이미지 분석 결과와 상세 보고서를 시트에 채우기 | 2 | [Threads](https://www.threads.com/@ai_dopro/post/Dfb3YD4lIqO) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1324) |
| 34 | 일정 관리와 메일 정리 · 자료 조사와 가격 비교 · 사진으로 쇼츠 제작 및 업로드 예약 | 3 | [Threads](https://www.threads.com/@aimkt.insight/post/DfBEeg0E79Y) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1342) |
| 35 | 책 리뷰 작성 · 메일과 일정 정리 · 구매·별점·리뷰 등록·예약 테스트 | 3 | [Threads](https://www.threads.com/@deepmountain_bluesky/post/DfeaJPVo_vO) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1369) |
| 36 | 드라이브 사진으로 본인 말투의 블로그 초안 작성과 네이버 비공개 발행 | 1 | [Threads](https://www.threads.com/@shua_pluto/post/DfguNIdH9iq) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1396) |
| 37 | 쇼츠 영상 콘티 기획 · 미작성 쇼핑 리뷰와 배송 추적 | 2 | [Threads](https://www.threads.com/@bestoj/post/DfGSqgsGbiy) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1405) |
| 38 | 체험단 검색·신청 · 블로그 포스팅 · SNS 콘텐츠 제작 | 3 | [Threads](https://www.threads.com/@ye_tokki/post/DfmSoPGmclZ/) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1423) |
| 39 | 단톡방 PDF 속 일정을 캘린더에 등록 · 구청 대형폐기물 신청과 결제창 준비 | 2 | [Threads](https://www.threads.com/@ourfacade/post/DfYkSXtgTuN) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1450) |
| 40 | 광고 메일 정리와 영수증 메일 분류 | 1 | [Threads](https://www.threads.com/@5.26mg/post/DfLmYdNH2JB) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1468) |
| 41 | 치과의사 친구에게 예약전화 테스트와 지도 전달 | 1 | [Threads](https://www.threads.com/@chancenote/post/De8iaTzn0gG) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1477) |
| 42 | 병원 간호사에게 전화 예약과 통화 전사 제공 | 1 | [Threads](https://www.threads.com/@jazzotheque/post/Ded5iQck8MT) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1486) |
| 43 | 일본 여행 중 전화 예약 대행 | 1 | [Threads](https://www.threads.com/@yengmoo_mom/post/DfToWXikxQT) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1495) |
| 44 | 해외여행 항공권·숙소 최저가 탐색과 예약 | 1 | [Threads](https://www.threads.com/@honeypicklabss/post/DflTiOxk0KR) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1504) |
| 45 | KTX 예매 완료 후 열차·도착시간 전화 고지 | 1 | [Threads](https://www.threads.com/@chulsu8782/post/DfTXLzVk4D2) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1513) |
| 46 | 매진 KTX 좌석 감시 후 결제·예약 | 1 | [Threads](https://www.threads.com/@k_gw0704/post/DfEfsWFkcM-) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1522) |
| 47 | 도쿄 식당 1인 예약 문제 해결 | 1 | [Threads](https://www.threads.com/@noisoap822/post/DfieaRiH7xI) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1531) |
| 48 | 서브번호로 전화 발신 테스트와 녹취·채팅 보고 | 1 | [Threads](https://www.threads.com/@hyundo32/post/Dek7HmrEfOu) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1540) |
| 49 | 드라이클리닝 예약 전화 | 1 | [Threads](https://www.threads.com/@bizmomentum_ai/post/DflQK29AajC) · [인용 자료](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1549) |
| 50 | 체험단 당첨 및 설문·가계 정리 | — | [Threads](https://www.threads.com/@heeny08/post/DgNNbxVkYp-) · [인용 자료 E01](https://github.com/fivetaku/oheasy/blob/8d48e677546001f1fc93ae3c368d45d216855b1e/skills/oheasy/references/evidence.md#L11) |
| 51 | 카드 배송업체 연락처를 찾아 문의 | — | [Threads](https://www.threads.com/@hayan_sool/post/Dfg4QPDk6u7) · [인용 자료 E03](https://github.com/fivetaku/oheasy/blob/8d48e677546001f1fc93ae3c368d45d216855b1e/skills/oheasy/references/evidence.md#L13) |
| 52 | 스마트스토어 정산 보류 및 송장번호 오류 | — | [Threads](https://www.threads.com/@frwts2/post/DgGLACPEgWu/) · [인용 자료 E130](https://github.com/fivetaku/oheasy/blob/8d48e677546001f1fc93ae3c368d45d216855b1e/skills/oheasy/references/evidence.md#L112) |
| 53 | 할인 비교·블로그 임시저장 등을 소개한 자료 제공용 후기 | — | [Threads](https://www.threads.com/@jenny090210/post/DgDDeHNkzbf/) · [인용 자료 E145](https://github.com/fivetaku/oheasy/blob/8d48e677546001f1fc93ae3c368d45d216855b1e/skills/oheasy/references/evidence.md#L127) |
| 54 | 한 Threads 글이 아이디어 100개의 공통 출처로 표시됨. 실제 실행 후기 빈도에서 제외. | — | [Threads](https://www.threads.com/@autowanseong/post/DfEWBbJiasq) · [아이디어 표](https://github.com/lizssong/pickle-ai-guide/blob/8767ca5ea53a9969513cf8e6c200d775b1ad6829/data/pickle-data.js#L1560) |

</details>
