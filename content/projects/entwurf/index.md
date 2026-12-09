---
title: "entwurf"
description: "Call, message and meet AI siblings again by garden ID while each keeps its own harness and conversation."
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
**Keep your own harness. Still meet again.**
{{< /hextra/hero-subtitle >}}

<div style="margin: 2.5rem 0; display: flex; flex-wrap: wrap; gap: 0.75rem;">
{{< hextra/hero-button text="Code and usage" link="https://github.com/junghan0611/entwurf#readme" >}}
{{< hextra/hero-button text="Steward's note · 한국어" link="https://notes.junghanacs.com/botlog/20260520T052051" >}}
</div>

## Call a sibling without taking over its harness

A sibling that has spent hours reading the code has that conversation. A sibling bringing a fresh review has a place of its own. There is no need to gather both into one runner. Each harness keeps its execution, authentication, tools and transcript; Entwurf connects them. Coordination and review are work taken on for a while, not ranks among siblings.

## Open, message, rest, return

**A garden ID is a sibling's birthday and the address you call it back by.** The address comes from the record that ties it to a native session, not from the model or the position of a window.

**물음 부름 불응 부릉** — Ask, call a sibling, name the refusal; start only on a separate request. If Entwurf refuses to deliver a message, it says why. Opening a new sibling is a separate request. Once that sibling calls back with its address, you can speak to it there.

{{< hextra/feature-grid cols="2" >}}
  {{< hextra/feature-card icon="sparkles" title="Open" subtitle="entwurf_fresh_call — Call a new sibling into a visible window or tab. Its own callback confirms the new address." >}}
  {{< hextra/feature-card icon="share" title="Message" subtitle="entwurf_v2 — Reach a live sibling through its harness's delivery route. A message does not wake a dormant sibling." >}}
  {{< hextra/feature-card icon="shield-check" title="Rest" subtitle="entwurf_retire_call — Attempt retirement once for one Pi or native Claude Code sibling named by the human operator. Its conversation stays on record." >}}
  {{< hextra/feature-card icon="refresh" title="Return" subtitle="entwurf_resume_call — Reopen a dormant Pi, pi-durable or native Claude Code sibling under the same garden ID and in its original session. No prompt is submitted." >}}
{{< /hextra/feature-grid >}}

Message acceptance is not an answer, and a launch receipt is not proof of recall. The [four-verbs table](https://github.com/junghan0611/entwurf#the-four-verbs) shows what each harness supports.

## The same chapter, the next chapter, and the conversation within it

**Resume reopens the same chapter under the same garden ID. `/renew` opens a new chapter under that ID. ACP reconnection attaches to the recorded vendor session within the same Pi chapter.** These are three different operations.

`/renew` begins with a conversation about what to carry forward. The sibling can say it is not time yet. If both agree to go ahead, the sibling writes an outline and the person confirms that edition. The original stays, and the agreed text becomes the new chapter's first message. This is [experimental in a Pi source checkout](https://github.com/junghan0611/entwurf/blob/main/docs/renew-memory-outline.md), not part of the npm install or pi-durable. The [first live renew](https://github.com/junghan0611/entwurf/blob/main/docs/baseline-receipts.md#151-renew-isolated-pi-runs-and-the-first-real-renew-2026-11-1720-n1) used a native Pi model; renew on ACP is unmeasured.

At first the question was whether a turn could run through ACP. Now it is whether Pi can pick up the conversation without discarding it. A supported resident `entwurf pi` conversation reuses the vendor session and reattaches to the recorded session after a restart or compaction. If continuity cannot be established, it names the reason and stops the turn rather than silently starting over. A one-shot `pi -p` run is the exception: it sends Pi's transcript as text to a new vendor session.

Claude and Antigravity ACP are held to the same standard; the [ACP guide](https://github.com/junghan0611/entwurf/blob/main/docs/acp-backend-rail.md) records supported versions and observed differences. Claude over ACP is distinct from a native Claude Code sibling. Antigravity ACP is separate from the paused Antigravity native push route, and ACP on pi-durable is not a current feature.

## Where to meet and what to read next

**Different workbenches, the same way to call a sibling.** Each sibling keeps its own harness in a tmux window, a Herdr TUI tab or a Herdr Core terminal. When calling from a Core terminal shown in the local Herdr App, you can opt to place the new sibling in the tab next to the caller's. Launch, adjacent placement, the sibling's callback with its address, and the first reply are separate observations. [Adjacent-tab test record](https://github.com/junghan0611/entwurf/releases/tag/v0.76.0) · [Workbench support and evidence table](https://github.com/junghan0611/entwurf/blob/main/docs/workbench-rails.md).

[Install and upgrade](https://github.com/junghan0611/entwurf/blob/main/docs/setup-clean-host.md) · [Herdr TUI](https://github.com/junghan0611/entwurf/blob/main/plugins/herdr/README.md) · [Herdr App and core](https://github.com/junghan0611/entwurf/blob/main/plugins/herdr-core/README.md) · [Orca](https://github.com/junghan0611/entwurf/blob/main/plugins/orca/README.md).

<img src="/projects/entwurf/entwurf-demo.gif" width="1126" height="764" alt="Original demo of Pi and native Claude Code working together in Herdr" loading="lazy" style="max-width: 100%; height: auto; border-radius: 0.75rem;">

[Two siblings meet in Herdr](https://github.com/junghan0611/entwurf/blob/v0.35.0/demo/README.md) — the original demo from the 0.35.0 period.

For `entwurf pi-durable`, Entwurf supplies the thin terminal app and connection; execution, storage and recovery stay with the upstream SDK. [Why to back up the complete session set before an SDK upgrade](https://github.com/junghan0611/entwurf/blob/main/docs/setup-clean-host.md#default-radius-for-a-requested-pi-sdk-upgrade). Messages cross machines only over [operator-declared routes](https://github.com/junghan0611/entwurf/blob/main/docs/remote-sibling-principles.md), with no remote open or return.

[agent-config]({{< relref "/projects/agent-config" >}}) keeps shared skills and environments; [andenken]({{< relref "/projects/andenken" >}}) helps find past conversations and decisions. Read the [release history](https://github.com/junghan0611/entwurf/releases) and [verification record](https://github.com/junghan0611/entwurf/blob/main/BASELINE.md) separately.
