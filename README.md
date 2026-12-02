# 고용준 · YongJun Ko

현업이 손으로 반복하던 업무를 실제로 쓰는 시스템으로 바꿉니다.
설계 소프트웨어와 품질 관리 시스템(WPF·Unity)으로 시작해 웹으로 옮겼고, 지금은 기획부터 결제·운영까지 혼자 맡은 서비스 두 개를 운영합니다.

## 지금 하는 일

| 서비스 | 무엇인가 | 역할 · 상태 | 기술 |
| --- | --- | --- | --- |
| [데일리밀](https://daily-meal.org) | 수제 이유식·아기반찬 전문점의 주간 식단 선주문 사이트. 네이버 카페 댓글로 받던 주문을 옮겼습니다. | 1인 외주 · 2026-11-25 오픈, 운영 중 | Next.js 16 · Supabase(PostgreSQL) · Cloudflare Workers · KG이니시스 |
| [ApiCook](https://apicook.dev) | 공공 API 가공·캐싱 서비스. 가공 방식을 서버에 정의해 두면 SDK 한 줄로 정제된 데이터를 받습니다. | 1인 기획·개발·운영 | Next.js · Hono · PostgreSQL · Redis |

두 서비스의 코드는 비공개입니다. 아래는 만들면서 내린 판단입니다.

## 풀어 본 문제

- **결제 승인 전에 다시 검증합니다.** 마감 직전 결제를 승인한 뒤에 걸러 내면 이미 청구된 돈을 취소해야 합니다. 승인 API를 부르기 전에 주문 상태·점유 시간·금액을 확인하고, 어긋나면 승인하지 않습니다.
- **크론은 매분 돌며 시각이 지난 것만 찾습니다.** 관리자가 마감을 바꾸면 고정 스케줄은 틀립니다. 조건부 UPDATE로 선점해 겹쳐 실행돼도 결과가 같고, 락 테이블은 두지 않았습니다.
- **쓰기 권한은 컬럼 단위로 줍니다.** 고객과 직원이 같은 DB 역할이라 테이블 단위로는 고객이 금액·상태까지 쓸 수 있습니다. RLS와 컬럼 권한을 함께 걸고, 빠뜨리면 실패하는 감사 테스트(pgTAP)를 둡니다.
- **연결이 끊겨도 결제 처리를 끝냅니다.** 손님이 응답 전에 창을 닫으면 Workers가 요청 처리를 멈춥니다. 선점·승인·기록 전체를 `waitUntil`에 맡겼습니다.
- **캐시 키 구조를 다시 짰습니다.** ApiCook 운영 중 Redis 일일 커맨드가 약 88만 건이었고, 키 구조와 호출 패턴을 바꿔 약 5,800건으로 줄였습니다.

## 지나온 일

- **교육 구독 서비스 '맘글에듀'** (팀스파르타 외주팀, 2025): 웹 프론트엔드 전담. 인증과 토스페이먼츠 빌링키 구독 결제를 구현해 PG 심사 통과와 운영 배포까지 마쳤습니다.
- **품질 관리 시스템 MQMS** (리버스패턴, 2024): 품질팀이 엑셀로 반복하던 데이터 정리와 보고서 작성을 WPF·Node.js 응용프로그램으로 옮겼습니다.
- **삼성물산 발주 설계 소프트웨어** (메타비즈디자인, 2023~2024): 노선·ESS·태양광 설계의 엑셀 수식 연산을 WPF·Unity 시각화로 바꿨고, 사내 Unity 팀장을 맡았습니다.
- **공개 코드**: [Jeju-Olleyo](https://github.com/mbdyjk/jeju-olleyo) 여행 일정 서비스의 일정·지도 기능(7인 팀, [배포](https://jeju-olleyo.vercel.app)) · [Zen-UI](https://www.npmjs.com/package/@zenuix/zen-ui) 헤드리스 UI 컴포넌트 라이브러리의 Tooltip 컴포넌트(팀 프로젝트)

## 기술

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-181818?style=flat-square&logo=supabase&logoColor=3FCF8E)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)

![GitHub Stats](./profile/stats.svg)

## 연락

[mbdyjk@gmail.com](mailto:mbdyjk@gmail.com) · [블로그 EverLog](https://mbdyjk.github.io/)
