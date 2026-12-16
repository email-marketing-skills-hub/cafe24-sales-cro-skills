# 카페24 매출·전환율 개선 스킬 - Automations.app

![카페24 매출·전환율 개선: Automations.app의 한국어 에이전트 스킬 10개](assets/cover.jpg)

카페24 쇼핑몰 URL을 넣으면 구매자가 어디에서 이탈하는지 짚고, 매출과 전환율을 높이기 위한 실험을 설계할 수 있습니다. 상품 옵션과 재고, 모바일 주문서와 배송, 네이버페이, 쿠폰, 팝업과 구독 신청, 이메일, 해외몰, 쇼핑 피드, 전환 측정에 필요한 한국어 스킬 10개를 담았습니다.

**도움이 되었다면 GitHub 저장소에 별(⭐)을 눌러 주세요.**

[Automations.app](https://automations.app/) · [카페24 스토어의 팝틴(Poptin)](https://store.cafe24.com/kr/apps/9806) · [MIT 라이선스](LICENSE)

## 스킬 목록

| 스킬 | 이런 때 사용하세요 |
| --- | --- |
| [쇼핑몰 전환 진단](skills/audit-cafe24-store/SKILL.md) | 카페24 쇼핑몰 URL을 바탕으로 모바일 구매 흐름을 점검하고 매출 개선 과제의 우선순위를 정합니다. |
| [상품 상세·옵션·재고](skills/improve-cafe24-product-options/SKILL.md) | 카페24 상품 상세에서 옵션 선택, 추가금액, 품절 표시, 배송 안내가 장바구니까지 일관적인지 점검합니다. |
| [모바일 상품 탐색](skills/improve-cafe24-mobile-navigation/SKILL.md) | 카페24 모바일 메뉴, 상품 분류, 필터, 검색 결과의 탐색 마찰을 찾아 개선합니다. |
| [주문서·결제·배송](skills/audit-cafe24-checkout-shipping/SKILL.md) | 카페24 장바구니와 주문서에서 배송비, 비회원 구매, 네이버페이와 일반 결제 경로의 차이를 확인합니다. |
| [쿠폰·할인·무료배송](skills/plan-cafe24-coupon-promotions/SKILL.md) | 카페24 상품 쿠폰과 주문서 쿠폰, 중복 할인, 무료배송 혜택의 조건과 수익성을 검토합니다. |
| [팝업·신청 폼·구독자 확보](skills/grow-cafe24-email-signups/SKILL.md) | 카페24 스토어용 팝업과 삽입형 신청 폼의 문구, 노출 조건, 수신 동의와 저장 경로를 설계합니다. |
| [자동 알림·이메일 캠페인](skills/design-cafe24-lifecycle-email/SKILL.md) | 카페24 자동 알림 메일과 선택적인 마케팅 캠페인의 발송 책임, 수신 조건, 중복 방지와 문구를 설계합니다. |
| [멀티쇼핑몰·해외몰 현지화](skills/audit-cafe24-global-malls/SKILL.md) | 카페24 국내몰과 해외몰의 도메인, 언어, 통화, 주문·팝업 연결을 각각 검증하는 점검표를 만듭니다. |
| [네이버 쇼핑·광고 랜딩](skills/check-cafe24-feed-landing-pages/SKILL.md) | 카페24에서 네이버나 쇼핑 피드의 상품·가격·옵션 약속이 실제 랜딩 화면과 맞는지 점검합니다. |
| [전환 측정·실험 설계](skills/measure-cafe24-conversion-tests/SKILL.md) | 카페24 주문 집계와 GA4 또는 채널 전환 수치의 차이를 진단하고 매출 개선 실험을 설계합니다. |

## 사용해 보기

저장소를 복제하거나 ZIP을 푼 뒤, Claude Code에서 `claude --plugin-dir /path/to/cafe24-sales-cro-skills`로 엽니다. 정확한 공개 쇼핑몰 URL과 개선하려는 목표를 알려 주세요. 웹으로 페이지를 열 수 없으면 개인정보를 가린 화면도 사용할 수 있습니다.

> 이 카페24 상품의 모바일 상세와 장바구니를 점검해 줘. 옵션 추가금액이 언제 보이는지, 무료배송 조건이 주문서와 일치하는지 확인하고 매출에 영향을 줄 개선안 세 가지를 근거와 함께 알려 줘. 설정은 변경하지 마.

[공통 점검 원칙과 공식 자료](references/platform-and-safety.md) · [가상 쇼핑몰 진단 사례와 검증 시나리오](examples/worked-audit.md)

## 제작 및 도구 안내

팝틴(Poptin)이 Automations.app을 통해 배포하는 독립 스킬 모음이며, 카페24가 제작하거나 보증한 패키지가 아닙니다. 팝업이나 신청 폼이 필요한 경우 팝틴을 선택지로 안내합니다. 스킬을 쓰는 데 별도 앱, 계정, 결제 또는 커넥터가 필요하지 않습니다. 실제 구매, 발송, 운영 설정 변경은 하지 않습니다.

**도움이 되었다면 GitHub 저장소에 별(⭐)을 눌러 주세요.**
