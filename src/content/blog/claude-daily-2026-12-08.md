---
title: "클로드 일일기록 2026.12.08: 채용공고 모음 사이트 jobkok을 폰에서 열리게 만들기"
description: "채용공고를 모아 보는 jobkok 사이트의 모바일 화면을 만들고 Cloudflare Pages로 배포했다."
pubDate: 2026-12-08T23:30:00+09:00
category: "클로드 일일기록"
tags: ["jobkok"]
draft: false
---

채용공고를 한곳에 모아 폰으로 보려고 jobkok을 만들고, 마지막에는 Cloudflare Pages 주소로 배포했다.

## 오늘 한 일

### jobkok
- 모바일 설계 문서와 구현 계획을 먼저 정리했다.
- 노트20에서 돌리는 모바일용 서버를 만들고, 수집이 끝나면 `jobs.json`을 만들어 노트20으로 보내게 했다.
- 상공인 사이트 스타일의 모바일 화면을 만들었다. 필터, 점수, 가까운 순 정렬은 브라우저 쪽에서 처리한다.
- tmux 세션에 환경변수가 안 넘어가던 `start.sh` 문제를 고쳤다.
- 처음엔 Tailscale로 폰에서 보려 했지만 앱을 깔기 싫어서 Cloudflare로 바꿨다. Access는 빼고 `.pages.dev` 주소의 Pages만 쓰기로 했다.
- 수집 후 모바일 화면을 Cloudflare Pages에 자동 배포하도록 붙였다.

## 막혔던 것 / 배운 것
- 폰에서 "안 열려요"가 나왔다. Tailscale은 폰에도 앱 설치가 필요해서, 설치 없이 열리는 Pages 방식으로 바꿨다.
