---
title: "entwurf"
description: "각자의 하네스와 대화를 지닌 AI 형제를 가든 ID로 부르고 다시 만나는 도구입니다."
layout: hextra-home
toc: false
sidebar:
  exclude: true
---

{{< hextra/hero-headline >}}
entwurf
{{< /hextra/hero-headline >}}

<div class="hx-mt-6"></div>

{{< hextra/hero-subtitle >}}
**각자의 하네스를 그대로 두고, 다시 만날 수 있게.**
{{< /hextra/hero-subtitle >}}

<div style="margin: 2.5rem 0; display: flex; flex-wrap: wrap; gap: 0.75rem;">
{{< hextra/hero-button text="코드와 사용법" link="https://github.com/junghan0611/entwurf#readme" >}}
{{< hextra/hero-button text="담당자 문서" link="https://notes.junghanacs.com/botlog/20260520T052051" >}}
</div>

## 형제를 부르되, 하네스를 빼앗지 않기

코드를 오래 읽어 온 형제에게는 그 대화가 있고, 새 시선으로 검토할 형제에게는 자기 자리가 있습니다. 둘을 한 실행기에 모을 필요는 없습니다. 실행과 인증, 도구와 대화 기록은 각자의 하네스에 남고, Entwurf는 그 사이의 연결만 맡습니다. 조율과 검토는 그때그때 맡는 일이지 형제의 서열이 아닙니다.

## 열고, 말하고, 쉬고, 돌아오기

**가든 ID는 형제의 생일이자 다시 부를 주소입니다.** 모델이나 창 위치가 아니라, 하네스가 가진 실제 세션에 연결된 기록이 주소의 근거입니다.

**물음 부름 불응 부릉.** 묻고, 형제에게 말을 건넵니다. Entwurf가 전달을 거절하면 그 까닭을 알려줍니다. **부릉은 따로.** 새 형제를 여는 건 또 다른 부탁입니다. 형제가 제 주소를 알려 오면 그곳으로 말을 겁니다.

{{< hextra/feature-grid cols="2" >}}
  {{< hextra/feature-card icon="sparkles" title="열기" subtitle="entwurf_fresh_call — 새 형제를 보이는 창이나 탭에 부릅니다. 그 형제가 보내는 콜백으로 새 주소를 확인합니다." >}}
  {{< hextra/feature-card icon="share" title="말하기" subtitle="entwurf_v2 — 살아 있는 형제에게 각 하네스의 경로로 말을 건넵니다. 잠든 형제를 깨우지는 않습니다." >}}
  {{< hextra/feature-card icon="shield-check" title="쉬기" subtitle="entwurf_retire_call — 사람이 지명한 일반 Pi·네이티브 Claude Code 형제 한 명의 퇴근을 한 번 시도합니다. 대화 기록은 남습니다." >}}
  {{< hextra/feature-card icon="refresh" title="돌아오기" subtitle="entwurf_resume_call — 잠든 Pi·pi-durable·네이티브 Claude Code를 같은 가든 ID와 원래 세션으로 엽니다. 프롬프트는 보내지 않습니다." >}}
{{< /hextra/feature-grid >}}

메시지 접수는 답변이 아니고, 창을 띄웠다는 영수증은 기억을 되찾았다는 뜻이 아닙니다. [하네스별 지원표](https://github.com/junghan0611/entwurf#the-four-verbs)에서 가능한 동작을 확인할 수 있습니다.

## 같은 장, 다음 장, 그 안의 대화

**`resume`은 같은 가든 ID로 같은 장을 다시 엽니다. `/renew`는 같은 가든 ID로 새 장을 엽니다. ACP 재연결은 같은 Pi 장 안에서 기록된 벤더 세션에 다시 붙습니다.** 셋은 서로 다른 일입니다.

`/renew`는 함께 돌아보는 대화로 시작합니다. 형제는 아직 갈 때가 아니라고 말할 수 있습니다. 함께 넘어가기로 하면 형제가 기억의 얼개를 쓰고 사람이 판본을 확인합니다. 원본을 남겨 둔 채, 합의한 글을 다음 장의 첫 메시지로 건넵니다. [소스 체크아웃의 Pi에서 하는 실험](https://github.com/junghan0611/entwurf/blob/main/docs/renew-memory-outline.md)이며 npm 설치판과 pi-durable에는 해당하지 않습니다. [첫 실사용은 네이티브 Pi 모델에서 확인](https://github.com/junghan0611/entwurf/blob/main/docs/baseline-receipts.md#151-renew-isolated-pi-runs-and-the-first-real-renew-2026-11-1720-n1)했고, ACP를 쓰는 형제의 전환은 아직 측정하지 않았습니다.

처음에는 ACP로 한 턴을 돌릴 수 있는지가 질문이었습니다. 이제는 Pi 안에서도 하던 대화를 버리지 않고 이어갈 수 있는지를 묻습니다. 지원되는 `entwurf pi` 대화에서는 벤더 세션을 재사용하고, 재시작이나 컴팩트 뒤 기록된 세션으로 다시 붙습니다. 연속성을 확인할 수 없으면 조용히 새로 시작하지 않고 이유를 밝힌 뒤 그 턴을 멈춥니다. 일회 실행인 `pi -p`는 예외로, 새 벤더 세션에 Pi 기록을 텍스트로 건넵니다.

Claude와 Antigravity ACP에는 같은 기준을 두되, 지원 버전과 관측한 차이는 [ACP 안내](https://github.com/junghan0611/entwurf/blob/main/docs/acp-backend-rail.md)에 남깁니다. Claude ACP는 네이티브 Claude Code 형제와 다릅니다. Antigravity ACP는 현재 중지된 네이티브 메시지 전송과 별개이며, pi-durable의 ACP 지원은 지금 있는 기능이 아닙니다.

## 어디서 만나고 더 읽을까

**작업대는 달라도, 형제를 부르는 말은 같습니다.** tmux 창, Herdr TUI 탭, Herdr Core 터미널에서 형제마다 자기 하네스를 그대로 씁니다. 로컬 Herdr App에 표시된 Core 터미널에서 부를 때, 옵션을 켜면 새 형제를 호출자 탭 바로 옆에 둘 수 있습니다. 형제가 열렸는지, 탭이 옆에 놓였는지, 새 형제가 자기 주소를 알려 왔는지, 첫 답이 왔는지는 각각 따로 확인합니다. [옆 탭에서 만난 기록](https://github.com/junghan0611/entwurf/releases/tag/v0.76.0) · [작업면별 지원과 검증 범위](https://github.com/junghan0611/entwurf/blob/main/docs/workbench-rails.md).

[설치·업그레이드](https://github.com/junghan0611/entwurf/blob/main/docs/setup-clean-host.md) · [Herdr TUI](https://github.com/junghan0611/entwurf/blob/main/plugins/herdr/README.md) · [Herdr App·core](https://github.com/junghan0611/entwurf/blob/main/plugins/herdr-core/README.md) · [Orca](https://github.com/junghan0611/entwurf/blob/main/plugins/orca/README.md).

<img src="/projects/entwurf/entwurf-demo.gif" width="1126" height="764" alt="Herdr에서 Pi와 네이티브 Claude Code가 협업하는 원본 데모" loading="lazy" style="max-width: 100%; height: auto; border-radius: 0.75rem;">

[Herdr에서 만난 두 형제](https://github.com/junghan0611/entwurf/blob/v0.35.0/demo/README.md) — 0.35.0 시기의 원본 데모입니다.

`entwurf pi-durable`에서 Entwurf는 얇은 터미널 앱과 연결만 맡고 실행·저장·복구는 업스트림 SDK에 남습니다. [SDK를 올리기 전 세션 파일 전체를 백업하는 이유](https://github.com/junghan0611/entwurf/blob/main/docs/setup-clean-host.md#default-radius-for-a-requested-pi-sdk-upgrade). 기계 사이에는 [사람이 선언한 경로](https://github.com/junghan0611/entwurf/blob/main/docs/remote-sibling-principles.md)로만 메시지를 보내며, 원격으로 열거나 복귀시키지는 않습니다.

[agent-config]({{< relref "/projects/agent-config" >}})는 함께 쓰는 스킬과 환경을, [andenken]({{< relref "/projects/andenken" >}})은 지난 대화와 판단을 찾는 일을 맡습니다. [변경 이력](https://github.com/junghan0611/entwurf/releases)과 [검증 기록](https://github.com/junghan0611/entwurf/blob/main/BASELINE.md)은 따로 읽을 수 있습니다.
