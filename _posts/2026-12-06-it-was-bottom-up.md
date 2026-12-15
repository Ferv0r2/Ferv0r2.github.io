---
title: "지나고 보니 상향식이었다"
description: "아틀라스는 백서에서 관계를 먼저 정의하는 하향식으로 출발했다가, 뉴스와 가격에서 먼저 찾는 상향식으로 꺾었습니다. 그때 몰랐던 이름을 알고 나서 그 과정을 다시 돌아봤습니다."
author: Ferv0r2
date: 2026-12-06 17:00:00 +0900
last_modified_at: 2026-12-06 17:00:00 +0900
categories: [ai, knowledge-graph]
tags: [knowledge-graph, ontology, rag]
render_with_liquid: false
image:
  path: /assets/img/post/20261206/cover.jpg
  alt: 위에서 늘어뜨린 파란 설계도의 선들이 바닥에 닿지 않고, 바닥의 노란 기사와 차트 조각에서 올라온 실을 한 사람이 올려다보는 모습
---

휴대폰으로 온톨로지 자료를 찾아보다가 한 대목에서 오래 멈췄다. 지식 그래프를 만드는 방향을 두 가지로 나눠 부른다는 설명이었다.

하향식은 스키마를 먼저 정한다. 개념과 관계를 먼저 설계하고 데이터를 그 틀에 채운다. 규칙에서 사실을 끌어내니 연역적 접근이라고 부른다.

상향식은 데이터를 먼저 본다. 문서나 데이터에서 개체와 관계를 뽑아 그래프를 만들고, 패턴은 나중에 정리한다. 사례에서 구조를 끌어내니 귀납적 접근이라고 부른다.

읽자마자 아틀라스가 떠올랐다. 동료와 둘이 만든 지갑 앱의 새 홈이다. 우리는 하향식으로 출발했다가 중간에 상향식으로 꺾었다.

그때는 이런 이름을 몰랐다. 이대로는 안 되겠다 싶어서 방향을 바꿨을 뿐이다.

<figure class="fig">
<svg viewBox="0 0 440 300" style="max-width:440px" role="img" aria-label="처음 하향식은 관계 종류를 먼저 정하고 백서 1, 2등급 문장으로 줄을 채웠지만 줄이 잘 생기지 않았다. 나중 상향식은 뉴스 3, 4등급과 가격에서 같이 움직인 자산과 소식을 찾아 관계를 찾아 올라갔다">
  <defs><marker id="bu-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="arrow-head"/></marker></defs>
  <text x="4" y="22" class="bold blue">처음, 하향식</text>
  <rect x="4" y="36" width="128" height="64" rx="10" class="box-blue"/>
  <text x="68" y="63" text-anchor="middle">관계 종류를</text>
  <text x="68" y="87" text-anchor="middle">먼저 정함</text>
  <path d="M134 68 L152 68" class="line" marker-end="url(#bu-a)"/>
  <rect x="156" y="36" width="128" height="64" rx="10" class="box-blue"/>
  <text x="220" y="63" text-anchor="middle">백서 문장</text>
  <text x="220" y="87" text-anchor="middle">1, 2등급</text>
  <path d="M286 68 L304 68" class="line" marker-end="url(#bu-a)"/>
  <rect x="308" y="36" width="128" height="64" rx="10" class="box-blue"/>
  <text x="372" y="63" text-anchor="middle">관계에 맞춰</text>
  <text x="372" y="87" text-anchor="middle">줄을 채움</text>
  <text x="220" y="128" text-anchor="middle" class="sm red">줄이 생각보다 잘 생기지 않았다</text>
  <line x1="4" y1="150" x2="436" y2="150" class="line dash"/>
  <text x="4" y="182" class="bold">나중, 상향식</text>
  <rect x="4" y="196" width="128" height="64" rx="10" class="box-foil"/>
  <text x="68" y="223" text-anchor="middle">뉴스 3, 4등급</text>
  <text x="68" y="247" text-anchor="middle">그리고 가격</text>
  <path d="M134 228 L152 228" class="line" marker-end="url(#bu-a)"/>
  <rect x="156" y="196" width="128" height="64" rx="10" class="box-foil"/>
  <text x="220" y="223" text-anchor="middle">같이 움직인</text>
  <text x="220" y="247" text-anchor="middle">자산과 소식</text>
  <path d="M286 228 L304 228" class="line" marker-end="url(#bu-a)"/>
  <rect x="308" y="196" width="128" height="64" rx="10" class="box-foil"/>
  <text x="372" y="223" text-anchor="middle">관계를 찾아</text>
  <text x="372" y="247" text-anchor="middle">올라감</text>
  <text x="220" y="288" text-anchor="middle" class="sm muted">쓰지 않던 자료에서 다시 출발했다</text>
</svg>
<figcaption>아틀라스는 관계를 먼저 정하는 쪽에서, 뉴스와 가격을 먼저 보는 쪽으로 출발점을 옮겼다.</figcaption>
</figure>

## 백서에서 출발했다

처음에는 백서를 읽었다. 암호화폐마다 백서 내용을 쭉 뽑아서 믿을 만한 정도에 따라 1등급과 2등급 자료로 나눴다. 뉴스 기사는 그보다 낮은 3등급과 4등급으로 분류해 두고 쓰지 않았다. 가격은 아예 저장하지 않았다.

백서 문장에서 찾으려던 건 술어였다. 이 코인과 저 코인이 어떤 관계로 엮이는지를 문장마다 찾으려 했다. 그러려면 관계부터 정의해야 했다. 관계의 종류를 먼저 정해 두고, 코인게코 차트 상위 200개 코인의 정보를 모아 그 관계에 맞춰 줄을 만들었다.

틀을 먼저 세우고 자료를 그 틀에 채웠으니, 지금 보면 전형적인 하향식이었다.

## 관계가 생각만큼 생기지 않았다

그런데 관계가 생각보다 잘 만들어지지 않았다. 이유는 두 가지였다.

하나는 제품을 보는 눈과 시장을 보는 눈이 달랐다는 점이다. 백서는 제품이 자기를 설명하는 글이다. 사용자는 시장에서 그 자산을 본다. 백서가 보여 주는 관계와 시장에서 자산들이 함께 움직이는 관계는 같지 않았다.

다른 하나는 백서만으로 알 수 있는 정보가 생각보다 좁았다는 점이다. 백서에는 이 암호화폐가 어떻게 구성되는지, 어떤 증명 방식을 쓰는지가 나온다. 그 코인을 이해하는 데 필요한 정보다. 두 코인이 어떻게 다른지 구분하는 것도 당연히 해야 하는 일이다.

문제는 그다음이었다. 그래서 이게 사용자가 원하는 정보일까. 우리가 최종적으로 원하는 건 무엇이었을까.

확인해 보려고 역량 질문에 답하는 작은 데모를 만들었다. 역량 질문은 온톨로지가 답할 수 있어야 하는 질문을 미리 적어 두고, 실제로 답하는지로 설계를 확인하는 방법이다. 온톨로지 공부 글 [정답지에 없는 답은 틀린 답일까?](/posts/not-in-the-answer-key/)에서도 다뤘다.

데모는 답을 했다. 답을 읽으면 아 그러네 싶었다. 그런데 곧이어 이런 생각이 들었다.

> 이게 정말 궁금한 정보일까?

질문에는 답했지만, 그 질문을 고른 건 우리였다. 지갑을 연 사람이 같은 질문을 할지는 아무도 확인하지 않았다.

<figure class="fig">
<svg viewBox="0 0 440 232" style="max-width:440px" role="img" aria-label="백서가 답하는 것은 어떻게 구성됐나, 어떤 증명 방식인가, 무엇이 다른가. 사용자가 묻는 것은 오늘 왜 움직였나, 같이 움직인 자산은, 그때 무슨 소식이. 데모는 왼쪽 질문에 답했다">
  <rect x="4" y="4" width="210" height="182" rx="12" class="box-blue"/>
  <text x="109" y="38" text-anchor="middle" class="bold blue">백서가 답하는 것</text>
  <line x1="18" y1="56" x2="200" y2="56" class="line dash"/>
  <text x="109" y="90" text-anchor="middle">어떻게 구성됐나</text>
  <text x="109" y="124" text-anchor="middle">어떤 증명 방식인가</text>
  <text x="109" y="158" text-anchor="middle">무엇이 다른가</text>
  <rect x="226" y="4" width="210" height="182" rx="12" class="box-foil"/>
  <text x="331" y="38" text-anchor="middle" class="bold">사용자가 묻는 것</text>
  <line x1="240" y1="56" x2="422" y2="56" class="line dash"/>
  <text x="331" y="90" text-anchor="middle">오늘 왜 움직였나</text>
  <text x="331" y="124" text-anchor="middle">같이 움직인 자산은</text>
  <text x="331" y="158" text-anchor="middle">그때 무슨 소식이</text>
  <text x="109" y="218" text-anchor="middle" class="sm muted">데모가 답한 질문</text>
  <text x="331" y="218" text-anchor="middle" class="sm muted">데모가 답하지 못한 질문</text>
</svg>
<figcaption>역량 질문 데모는 왼쪽 질문에 잘 답했다. 지갑을 연 사람이 궁금한 건 오른쪽이었다.</figcaption>
</figure>

## 데이터에서 다시 출발했다

그래서 반대로 출발했다.

지갑을 연 사람이 궁금한 건 이 코인이 어떤 증명 방식을 쓰는지보다, 오늘 왜 움직였는지에 가까웠다. 그 답은 백서에 없었다. 3등급과 4등급으로 밀어 둔 뉴스 기사, 그리고 저장하지 않았던 가격에 있었다.

이번에는 백서에서 관계를 끌어내지 않았다. 기사와 가격을 먼저 모으고, 같은 시기에 같이 움직인 자산과 그 무렵의 소식에서 관계를 찾아 올라갔다. 데이터가 먼저고 구조는 나중이었다.

방향을 바꾸자 해야 할 일도 바뀌었다.

먼저 코인마다 그 코인이 무엇을 뜻하는지 찾아 분류를 선언했다. 그런데 분류 이름부터 제각각이었다. 같은 분류가 한글과 영어로 섞여 있었고, `l2`와 `layer_2`처럼 같은 말을 다르게 줄인 이름도 많았다. 이름이 다르면 같은 분류의 코인들이 다른 무리로 갈라졌다. 그래서 이름을 하나로 맞추는 정규화를 거쳤다.

<figure class="fig">
<svg viewBox="0 0 440 236" style="max-width:440px" role="img" aria-label="l2, layer_2, Layer 2, 레이어2처럼 다르게 적힌 분류 이름을 레이어 2 하나로 맞춘다">
  <defs><marker id="bu-c" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="arrow-head"/></marker></defs>
  <rect x="4" y="6" width="150" height="42" rx="8" class="box"/>
  <text x="79" y="33" text-anchor="middle" class="mono">l2</text>
  <rect x="4" y="64" width="150" height="42" rx="8" class="box"/>
  <text x="79" y="91" text-anchor="middle" class="mono">layer_2</text>
  <rect x="4" y="122" width="150" height="42" rx="8" class="box"/>
  <text x="79" y="149" text-anchor="middle" class="mono">Layer 2</text>
  <rect x="4" y="180" width="150" height="42" rx="8" class="box"/>
  <text x="79" y="207" text-anchor="middle">레이어2</text>
  <path d="M156 27 C210 27, 220 100, 264 110" class="line" marker-end="url(#bu-c)"/>
  <path d="M156 85 C200 85, 230 108, 264 113" class="line" marker-end="url(#bu-c)"/>
  <path d="M156 143 C200 143, 230 120, 264 117" class="line" marker-end="url(#bu-c)"/>
  <path d="M156 201 C210 201, 220 128, 264 120" class="line" marker-end="url(#bu-c)"/>
  <rect x="270" y="78" width="166" height="78" rx="12" class="box-foil"/>
  <text x="353" y="114" text-anchor="middle" class="lg">레이어 2</text>
  <text x="353" y="140" text-anchor="middle" class="sm muted">하나로 맞춘 분류</text>
</svg>
<figcaption>같은 분류를 가리키는 이름들을 하나로 모은다. 이름은 예시다.</figcaption>
</figure>

그다음은 뉴스가 언급한 게 정말 그 코인이 맞는지 가리는 일이었다. 이름이 같다고 같은 대상이 아니었다.

예를 들면 이런 식이다. NEAR라는 코인이 있다. 그런데 영어 기사에서 near는 대부분 '가까운'이라는 뜻의 평범한 낱말이다. 기사에 near가 나왔다고 그 코인의 차트에 점을 찍으면, 코인과 아무 상관 없는 기사가 화면에 오른다. 그래서 기사 속 이름 하나가 우리 장부의 어느 코인을 가리키는지, 아니면 아무것도 가리키지 않는지 여러 단계의 검토를 거쳐 판별했다. 끝까지 남은 기사만 가격 차트 위에 그 시각의 점으로 올렸다.

<figure class="fig">
<svg viewBox="0 0 440 350" style="max-width:440px" role="img" aria-label="기사 문장 속 near를 보고 이름이 같은 코인 후보를 찾고, 문맥으로 여러 번 검토한다. 평범한 낱말이면 버리고, 코인 NEAR가 맞으면 가격 차트 위에 점으로 올린다">
  <defs><marker id="bu-d" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="arrow-head"/></marker></defs>
  <rect x="4" y="4" width="432" height="62" rx="10" class="box"/>
  <text x="220" y="28" text-anchor="middle" class="sm muted">기사 문장</text>
  <text x="220" y="52" text-anchor="middle" class="mono">… trading <tspan class="bold">near</tspan> record highs …</text>
  <path d="M220 68 L220 86" class="line" marker-end="url(#bu-d)"/>
  <rect x="4" y="90" width="432" height="48" rx="10" class="box-blue"/>
  <text x="220" y="120" text-anchor="middle">이름이 같은 코인 후보를 찾음</text>
  <path d="M220 140 L220 158" class="line" marker-end="url(#bu-d)"/>
  <rect x="4" y="162" width="432" height="48" rx="10" class="box-blue"/>
  <text x="220" y="192" text-anchor="middle">문맥으로 여러 단계 검토</text>
  <path d="M150 212 L112 238" class="line" marker-end="url(#bu-d)"/>
  <path d="M290 212 L328 238" class="line" marker-end="url(#bu-d)"/>
  <rect x="4" y="242" width="210" height="64" rx="10" class="box-red"/>
  <text x="109" y="269" text-anchor="middle">평범한 낱말 near</text>
  <text x="109" y="293" text-anchor="middle" class="sm muted">'가까운'이라는 뜻</text>
  <rect x="226" y="242" width="210" height="64" rx="10" class="box-foil"/>
  <text x="331" y="269" text-anchor="middle">코인 NEAR가 맞음</text>
  <text x="331" y="293" text-anchor="middle" class="sm muted">그 시각을 확인</text>
  <text x="109" y="334" text-anchor="middle" class="bold red">버림</text>
  <text x="331" y="334" text-anchor="middle" class="bold blue">가격 차트 위의 점</text>
</svg>
<figcaption>기사 속 near가 정말 코인을 가리킬 때만 차트에 점으로 올린다.</figcaption>
</figure>

검토 단계가 늘어나자 유지보수가 걱정됐다. 어느 단계에서 무엇이 잘못됐는지 나중에 찾을 수 있어야 했다. 그래서 모니터링을 넓혔다. 백오피스에서 구간마다 어떤 모델이 언제 동작했고 비용이 얼마나 들었는지를 날마다 확인할 수 있게 했다. 수집도 둘로 나눴다. 한 시간마다 긁어 오는 일과 하루에 한 번 긁어 오는 일을 따로 돌렸다.

## 이름을 알고 나서 보이는 것

이름을 알고 다시 보니 몇 가지가 선명해졌다.

하향식으로 출발한 게 틀린 선택은 아니었다. 관계를 먼저 정의해 본 덕분에 무엇을 관계로 부를지, 어떤 자료를 얼마나 믿을지를 일찍 정할 수 있었다. 자료를 등급으로 나눈 것도 그때였다.

다만 출발점을 잘못 잡았다. 우리는 백서가 말해 주는 것에서 출발했다. 사용자의 질문은 시장에서 생기는데, 우리는 제품이 자기를 설명하는 글에서 답을 찾고 있었다. 역량 질문 데모가 그걸 알려 줬다. 답은 나왔지만 아무도 그 질문을 하지 않았다.

그리고 상향식으로 꺾은 뒤에도 틀이 완전히 사라지지는 않았다. 분류는 여전히 먼저 선언했고, 이름은 하나로 맞춰야 했다. 데이터를 보며 키우더라도 같은 것을 같은 이름으로 부르자는 약속만큼은 먼저 정해야 했다.

**순수한 하향식도, 순수한 상향식도 아니었다. 실제로 일이 굴러간 건 그 사이 어딘가였다.**

그때는 이 모든 걸 그냥 시행착오라고 불렀다. 지나고 나서야 이름이 붙는다. 계속 배우게 된다.

## 요즘 재밌는 것

아틀라스에서 붙들고 있던 일을 하나씩 적어 보면 재밌는 점이 보인다. 자료를 믿을 만한 정도로 나눴다. 같은 것을 가리키는 다른 이름을 하나로 모았다. 기사 속 이름이 어느 대상을 가리키는지 판별했다. 모델이 언제 돌고 얼마가 드는지 지켜봤다. 사용자가 실제로 궁금해하는 질문에 답하는지 따져 봤다.

RAG는 질문에 맞는 자료를 찾아 언어 모델에 함께 넘겨서 답하게 하는 방식이다. RAG를 만드는 사람들이 매일 붙드는 문제도 이와 닮았다. 무엇을 찾아서 넘길지, 찾은 게 맞는 대상인지, 그 답이 정말 쓸모 있는지.

그때는 눈앞의 문제를 하나씩 풀었을 뿐인데, 다른 곳에서 오래 다뤄 온 문제와 이렇게 겹친다는 게 흥미롭다. 요즘은 그 문제들을 따로 찾아 읽는 재미가 있다.

다음에 무언가를 만든다면 처음부터 이렇게 묻고 싶다.

그래서 사용자는 무엇이 궁금할까.

## 이어지는 글들

- [그래서 온톨로지가 뭘까?](/posts/so-what-is-ontology/)
- [정답지에 없는 답은 틀린 답일까?](/posts/not-in-the-answer-key/)
