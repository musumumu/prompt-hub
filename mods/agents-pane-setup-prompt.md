# Claude Code 에이전트 패널 mod 설치 프롬프트

아래 내용을 Claude Code 대화창에 그대로 붙여 넣으면 `agents-pane` mod를 설치합니다. `statusline-band`와는 별개라서 따로 설치하거나 지울 수 있습니다.

---

다음 작업을 순서대로 수행해 주세요. 파일 내용은 한 글자도 바꾸지 말고 그대로 작성해야 합니다. 각 단계가 끝날 때마다 결과를 한국어로 짧게 알려 주세요.

## 배경

서브에이전트 여러 개가 돌 때 에이전트별 처리 상황을 패널에 보여 주는 mod입니다.

- 서브에이전트가 시작되면 패널을 열어 상태, 경과 시간, 종류·모델, 토큰 추이, 최근 진행 요약을 표시(`/agents-pane`으로 직접 열기)
- 끝난 에이전트는 지우지 않고 완료·실패로 표시하며 최근 5개만 펼침
- 이전 에이전트가 하나라도 실행 중이면 새 에이전트를 같은 목록에 합치고, 모두 끝난 뒤에 새로 시작하면 목록을 비움
- 모두 끝난 뒤 사용자가 새 질문을 보내면 패널을 닫음. 실행 중에 직접 닫으면 그 에이전트들이 끝날 때까지 다시 열지 않음
- 패널이 놓일 자리가 없으면 에이전트가 도는 동안 상태 표시 항목에 요약을 표시

## 단계 0. 적용 범위 선택

다른 작업을 하기 전에 AskUserQuestion 도구로 "agents-pane을 어디에 적용할까요?"라고 묻고, 답에 따라 `<MOD_DIR>`을 정해 주세요.

| 선택지 | `<MOD_DIR>` |
|---|---|
| 전역 (모든 프로젝트) | `~/.claude/skills/agents-pane` |
| 이 프로젝트만 | `<현재 작업 폴더>/.claude/skills/agents-pane` |

## 단계 1. mod 폴더 만들기

`<MOD_DIR>` 폴더를 만들고(`~`는 사용자 홈 디렉터리), 그 안에 아래 파일 5개를 같은 상대 경로로 작성해 주세요. 폴더가 이미 있으면 덮어쓰기 전에 기존 내용을 알려 주고 저와 확인해 주세요.

### 파일 1: `.claude-plugin/plugin.json`

````json
{
  "name": "agents-pane",
  "version": "0.1.0",
  "description": "서브에이전트별 처리 상황을 패널에 보여 주고, 끝난 에이전트는 완료·실패로 남긴다",
  "types": "./types/index.d.ts"
}
````

### 파일 2: `hooks/hooks.json`

````json
{ "modules": ["./register.tsx"] }
````

### 파일 3: `types/index.d.ts`

````ts
export type AgentRow = {
  id: string
  parentId: string | null
  description: string
  type: string
  model: string | null
  status: string
  label: string
  startTime: number
  endTime: number | null
  tokenCount: number
  tokenSamples: number[]
}

// cleared는 목록에서 비운 에이전트 id다. 다시 실행되기 전에는 엔진이 돌려주어도 넣지 않는다.
export type AgentBoard = { rows: AgentRow[]; cleared: string[]; at: number; paneShown: boolean }

declare module 'claude-code' {
  interface PluginState {
    'agents-pane': { board: AgentBoard; frame: number }
  }
}
````

### 파일 4: `hooks/register.tsx`

````tsx
import { atom, read, update } from 'claude-code'
import type { EngineInterface, Register } from 'claude-code'

import type { AgentBoard, AgentRow } from '../types'

const boardAtom = atom({ plugin: 'agents-pane', key: 'board' } as const, {
  rows: [],
  cleared: [],
  at: 0,
  paneShown: false,
})
const frameAtom = atom({ plugin: 'agents-pane', key: 'frame' } as const, 0)

const PANE = 'agents'
const PANE_TITLE = '에이전트'
const DONE_SHOWN = 5 // 끝난 에이전트는 이 개수만 펼치고 나머지는 개수로 접는다
const SPINNER = '⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏'
const SPARK = '▁▂▃▄▅▆▇█'
const GRAY = '#8a8f9c'
const TICK_MS = 200
const POLL_EVERY_TICKS = 5 // 에이전트 목록은 1초마다 읽는다

function formatTokens(n: number): string {
  if (n >= 999_500) return `${Math.round(n / 100_000) / 10}M`
  return n < 1000 ? String(n) : `${Math.round(n / 1000)}k`
}

// 내부 모델 이름에서 계열과 버전을 읽는다. 계열(opus, sonnet 등) 목록을 따로 두지 않으므로
// 새 계열이 나와도 그대로 처리된다. claude-sonnet-5-5 → sonnet / 5.5, claude-nova-6-1 → nova / 6.1.
function parseModel(raw: string): { family: string; version: string } | null {
  const version = (major: string, minor?: string) => (minor ? `${major}.${minor}` : major)

  // claude-sonnet-5-5, claude-opus-4-1-20250805, us.anthropic.claude-sonnet-5-5-v1:0 (날짜·버전 꼬리는 버린다)
  const modern = raw.match(/claude[-_ ]([a-z][a-z0-9]*)[-_ ](\d+)(?:[-.](\d{1,2})(?!\d))?/i)
  if (modern) return { family: modern[1]!.toLowerCase(), version: version(modern[2]!, modern[3]) }

  // claude-3-5-sonnet 처럼 버전이 앞에 오는 옛 이름
  const legacy = raw.match(/claude[-_ ](\d+)(?:[-.](\d{1,2}))?[-_ ]([a-z][a-z0-9]*)/i)
  if (legacy) return { family: legacy[3]!.toLowerCase(), version: version(legacy[1]!, legacy[2]) }

  return null
}

const cap = (f: string) => f.charAt(0).toUpperCase() + f.slice(1)

// 화면용 이름: Sonnet 5.5, Fable 5.2. 버전 없는 별칭(opus, sonnet[1m])은 계열만, 못 알아보는 이름은 그대로 보여 준다.
function modelLabel(raw: string): string {
  const p = parseModel(raw)
  if (p) return `${cap(p.family)} ${p.version}`
  const alias = raw.match(/^([a-z]+)(\[[^\]]*\])?$/i)
  return alias ? cap(alias[1]!.toLowerCase()) : raw
}

let paneDismissed = false // 에이전트가 도는 중에 사용자가 패널을 닫았으면, 모두 끝날 때까지 다시 열지 않는다

const isActive = (status: string) => status === 'running' || status === 'pending' || status === 'waiting'

async function openPane($: EngineInterface) {
  try {
    await $.ui.open({ id: PANE, title: PANE_TITLE })
  } catch {
    /* 패널을 열 수 없는 화면이면 상태 표시줄 요약으로 대신한다 */
  }
}

async function isPaneShown($: EngineInterface) {
  try {
    return (await $.ui.panes()).some(p => p.id === PANE && p.isPlaced)
  } catch {
    return false
  }
}

// 서브에이전트 목록을 읽어 패널용 기록을 고친다. 실패하면 이전 값을 유지한다.
// 엔진은 끝난 에이전트의 행을 없앨 수 있어 기록을 따로 들고 있는다.
async function pollAgents($: EngineInterface) {
  let agents
  try {
    agents = await $.agent.list()
  } catch {
    return
  }
  const board = await read($, boardAtom)
  if (agents.length === 0 && board.rows.length === 0) return
  const now = await $.clock.now()
  const byId = new Map(agents.map(a => [a.id, a]))
  const toRow = (a: (typeof agents)[number], prev?: AgentRow): AgentRow => ({
    id: a.id,
    parentId: a.parentId ?? null,
    description: a.description,
    type: a.type,
    model: a.model ?? null,
    status: a.status,
    label: a.label,
    startTime: a.startTime,
    endTime: isActive(a.status) ? null : (prev?.endTime ?? now),
    tokenCount: a.tokenCount,
    tokenSamples: a.tokenSamples.slice(-8),
  })

  let rows = board.rows.map(r => {
    const a = byId.get(r.id)
    if (a !== undefined) return toRow(a, r)
    return isActive(r.status) ? { ...r, status: 'completed', endTime: now } : r
  })
  // 비운 에이전트가 다시 실행되면 새 에이전트로 본다.
  let cleared = board.cleared.filter(id => !isActive(byId.get(id)?.status ?? ''))
  const known = new Set([...rows.map(r => r.id), ...cleared])
  const fresh = agents.filter(a => !known.has(a.id))
  // 이전 것이 하나라도 안 끝났으면 같은 목록에 합치고, 모두 끝난 뒤에 새로 시작하면 이전 목록을 비운다.
  if (fresh.length > 0 && !rows.some(r => isActive(r.status))) {
    cleared = [...cleared, ...rows.map(r => r.id)]
    rows = []
    paneDismissed = false
  }
  rows = [...rows, ...fresh.map(a => toRow(a))]
  if (!rows.some(r => isActive(r.status))) paneDismissed = false
  if (fresh.length > 0 && !paneDismissed) await openPane($)

  const next: AgentBoard = { rows, cleared, at: now, paneShown: await isPaneShown($) }
  // 실행 중에는 경과 시간을 위해 계속 쓰고, 그 밖에는 바뀐 것이 있을 때만 쓴다.
  const changed = JSON.stringify({ ...next, at: board.at }) !== JSON.stringify(board)
  if (changed || rows.some(r => isActive(r.status))) await update($, boardAtom, () => next)
}

function formatSpan(ms: number): string {
  const s = Math.max(0, Math.floor(ms / 1000))
  return s < 60 ? `${s}s` : `${Math.floor(s / 60)}m ${s % 60}s`
}

// 최근 토큰 값을 그 구간의 최소~최대에 맞춰 8단계 높이로 그린다.
function sparkline(samples: number[]): string {
  const min = Math.min(...samples)
  const span = Math.max(...samples) - min
  return samples.map(v => SPARK[span === 0 ? 0 : Math.round(((v - min) / span) * 7)]).join('')
}

const STATUS_MARK: Record<string, { icon: string; color: string }> = {
  running: { icon: '⠹', color: '#5b9bf0' },
  waiting: { icon: '◷', color: '#e8cc76' },
  pending: { icon: '·', color: '#8a8f9c' },
  completed: { icon: '✓', color: '#7ece96' },
  idle: { icon: '✓', color: '#7ece96' },
  failed: { icon: '✗', color: '#ec5c5c' },
  killed: { icon: '■', color: '#8a8f9c' },
}

function countAgents(rows: AgentRow[]) {
  const n = (...s: string[]) => rows.filter(r => s.includes(r.status)).length
  return {
    running: n('running', 'pending'),
    waiting: n('waiting'),
    done: n('completed', 'idle'),
    failed: n('failed', 'killed'),
  }
}

// 패널이 놓일 자리가 없으면 에이전트가 도는 동안 상태 표시 항목으로 대신한다.
// 입력창 위 밴드는 다른 mod가 쓸 수 있어 건드리지 않는다.
function summary(board: AgentBoard): string | undefined {
  if (board.paneShown || !board.rows.some(r => isActive(r.status))) return undefined
  const c = countAgents(board.rows)
  const parts = [
    c.running > 0 ? `⠹ ${c.running} 실행` : '',
    c.waiting > 0 ? `◷ ${c.waiting} 대기` : '',
    c.done > 0 ? `✓ ${c.done}` : '',
    c.failed > 0 ? `✗ ${c.failed}` : '',
  ].filter(Boolean)
  return `🤖 에이전트 ${parts.join(' · ')}  /agents-pane`
}

let ticks = 0
let ticking = false // 앞의 주기가 아직 안 끝났으면 건너뛴다
let shownStatus: string | undefined

async function tick($: EngineInterface) {
  if (ticking) return
  ticking = true
  try {
    ticks += 1
    if (ticks % POLL_EVERY_TICKS === 0) {
      await pollAgents($)
      const text = summary(await read($, boardAtom))
      if (text !== shownStatus) {
        await $.ui.status(text)
        shownStatus = text
      }
    }
    if ((await read($, boardAtom)).rows.some(r => isActive(r.status))) await update($, frameAtom, n => n + 1)
  } catch {
    /* 다음 주기에 다시 시도한다 */
  } finally {
    ticking = false
  }
}

export const register: Register = on => {
  let stopTimer: (() => void) | null = null

  on('session.start', async ($, e, next) => {
    await $.command.register({ name: 'agents-pane', description: '서브에이전트 처리 상황 패널을 연다' })
    stopTimer?.()
    const timer = $.clock.every(TICK_MS, () => tick($))
    stopTimer = () => timer.cancel()
    return next(e)
  })

  on('command.run', { command: 'agents-pane' }, async $ => {
    paneDismissed = false
    await openPane($)
    return { text: '에이전트 패널을 열었습니다.' }
  })

  on('ui.close', async ($, e, next) => {
    if (e.id === PANE && e.origin.kind === 'person') {
      paneDismissed = (await read($, boardAtom)).rows.some(r => isActive(r.status))
    }
    return next(e)
  })

  // 모두 끝난 뒤 사용자가 새 질문을 보내면 패널을 닫는다. 백그라운드 알림처럼 사용자가 보내지 않은 것은 제외한다.
  on('prompt.submit', async ($, e, next) => {
    const byPerson = e.origin?.kind === 'composer' || e.origin?.kind === 'bridge'
    if (byPerson && !e.command) {
      const { rows } = await read($, boardAtom)
      if (rows.length > 0 && !rows.some(r => isActive(r.status))) {
        try {
          await $.ui.close({ id: PANE })
        } catch {
          /* 열려 있지 않으면 할 일이 없다 */
        }
      }
    }
    return next(e)
  })

  on('ui.render', { component: 'Pane', requestId: PANE }, async ($, e) => {
    const { rows, at } = await read($, boardAtom)
    const frame = await read($, frameAtom)
    const { Box, Text } = $.ui.resolve(e)
    const ONE_LINE = 'truncate-end'

    const byId = new Map(rows.map(r => [r.id, r]))
    const depth = (r: AgentRow) => {
      let d = 0
      for (let p = r.parentId; p !== null && byId.has(p) && d < 3; p = byId.get(p)!.parentId) d += 1
      return d
    }
    const running = rows.filter(r => isActive(r.status)).sort((a, b) => a.startTime - b.startTime)
    const ended = rows.filter(r => !isActive(r.status)).sort((a, b) => a.endTime! - b.endTime!)
    const folded = Math.max(0, ended.length - DONE_SHOWN)
    const c = countAgents(rows)

    const entry = (r: AgentRow) => {
      const mark = STATUS_MARK[r.status] ?? STATUS_MARK.pending!
      const isDone = !isActive(r.status)
      const icon = r.status === 'running' ? SPINNER[frame % SPINNER.length]! : mark.icon
      const span = formatSpan((r.endTime ?? at) - r.startTime)
      const time =
        r.status === 'failed' ? `실패 · ${span}` : r.status === 'killed' ? `중단 · ${span}` : isDone ? `완료 · ${span}` : span
      const indent = '  '.repeat(depth(r))
      const meta = [r.type, r.model === null ? '' : modelLabel(r.model)].filter(Boolean).join(' · ')
      const tokens = r.tokenCount > 0 ? `  ${sparkline(r.tokenSamples.length > 0 ? r.tokenSamples : [0])} ${formatTokens(r.tokenCount)}` : ''
      return (
        <Box key={r.id} flexDirection="column">
          <Text wrap={ONE_LINE} dimColor={isDone}>
            {indent}<Text color={mark.color}>{icon}</Text> <Text bold>{r.description}</Text> <Text color={mark.color}>{time}</Text>
          </Text>
          <Text wrap={ONE_LINE} dimColor>{`${indent}  ${meta}${tokens}`}</Text>
          <Text wrap={ONE_LINE} dimColor={isDone}>{`${indent}  └ ${r.label.replace(/\s+/g, ' ').trim()}`}</Text>
        </Box>
      )
    }

    return (
      <Box flexDirection="column" borderStyle="round" borderColor="#5b9bf0" paddingX={1}>
        <Text wrap={ONE_LINE}>
          <Text bold>🤖 {PANE_TITLE}</Text>
          <Text color={GRAY}>{`  실행 ${c.running + c.waiting} · 완료 ${c.done} · 실패 ${c.failed}`}</Text>
        </Text>
        {rows.length === 0 ? <Text dimColor>아직 실행한 에이전트가 없습니다.</Text> : null}
        {running.map(entry)}
        {ended.length > 0 ? <Text color={GRAY}>{`── 끝남 ${ended.length} ──`}</Text> : null}
        {folded > 0 ? <Text dimColor>{`✓ 외 ${folded}개`}</Text> : null}
        {ended.slice(folded).map(entry)}
      </Box>
    )
  })
}
````

### 파일 5: `tests/pane.test.tsx`

````tsx
import { expect, mock, test } from 'claude-code/testing'

const textsOf = async (ui: any) => (await ui.findAll({ type: 'Text' })).map((t: any) => t.text).join('|')

const PANE_PROPS = {
  plugin: 'agents-pane',
  component: 'Pane',
  requestId: 'agents',
  surface: 'terminal',
  props: {
    title: '에이전트',
    isFocused: false,
    bodyColumns: 60,
    placement: 'dock',
    scroll: { offset: 0, bodyRows: 40 },
    view: {},
  },
} as const

const agent = (id: string, status: string, extra: object = {}) => ({
  id,
  description: `작업 ${id}`,
  type: 'Explore',
  status,
  kind: 'local_agent',
  taskStatus: 'running',
  label: '파일을\n찾는 중',
  startTime: 1_000_000,
  cwd: '/proj',
  model: 'claude-haiku-5-5',
  tokenCount: 52000,
  tokenSamples: [1000, 30000, 52000],
  ...extra,
})

// 엔진 아래층을 흉내 낸다. 시계는 mock.clock이라 advance로 조회 주기를 돌린다.
function stubAgents(on: any, isPlaced = true) {
  const store: Record<string, unknown> = {}
  let version = 1
  const box = {
    list: [] as object[],
    opened: 0,
    status: undefined as string | undefined,
    clock: mock.clock(on, { now: 1_000_000 }),
  }
  on('state.get', (_: unknown, e: any) => ({ value: { value: store[e.key], version } }))
  on('state.set', (_: unknown, e: any) => {
    store[e.key] = e.value
    version += 1
    return { value: { isSet: true, version } }
  })
  on('session.start', (_: unknown, e: any) => ({ cwd: e.cwd }))
  on('agent.list', () => ({ value: box.list }))
  on('command.register', () => ({ value: { command: 'agents-pane' } }))
  on('ui.open', () => {
    box.opened += 1
    return { value: { isPlaced } }
  })
  on('ui.panes', () => ({ value: [{ id: 'agents', isPlaced }] }))
  on('ui.status', (_: unknown, e: any) => {
    box.status = e.text
    return { value: undefined }
  })
  return box
}

test('서브에이전트가 시작되면 패널을 열고, 끝난 것은 지우지 않고 완료로 표시한다', async ($, on) => {
  const box = stubAgents(on)
  await $.session.start({ cwd: '/', surface: 'terminal', isInteractive: true })

  box.list = [agent('a', 'running'), agent('b', 'running', { parentId: 'a' })]
  await box.clock.advance(1000)
  expect(box.opened).toBe(1)

  // 엔진이 끝난 에이전트의 행을 없애도 기록은 남는다.
  box.list = [agent('b', 'failed', { label: '권한 없음' })]
  await box.clock.advance(1000)

  const ui = await $.ui.mount(PANE_PROPS)
  const all = await textsOf(ui)
  expect(all).toContain('실행 0 · 완료 1 · 실패 1')
  expect(all).toContain('작업 a')
  expect(all).toContain('완료 · ')
  expect(all).toContain('권한 없음')
  expect(all).toContain('── 끝남 2 ──')
  expect(all).toContain('Haiku 5.5')
  expect(all).toContain('▁▅█ ')
  await ui.unmount()
})

test('안 끝난 것이 있으면 새 에이전트를 합치고, 모두 끝난 뒤 시작하면 이전 목록을 비운다', async ($, on) => {
  const box = stubAgents(on)
  await $.session.start({ cwd: '/', surface: 'terminal', isInteractive: true })

  box.list = [agent('a', 'running')]
  await box.clock.advance(1000)
  box.list = [agent('a', 'running'), agent('b', 'running')]
  await box.clock.advance(1000)
  box.list = [agent('a', 'completed'), agent('b', 'completed')]
  await box.clock.advance(1000)
  box.list = [agent('a', 'completed'), agent('b', 'completed'), agent('c', 'running')]
  await box.clock.advance(2000)

  const ui = await $.ui.mount(PANE_PROPS)
  const all = await textsOf(ui)
  expect(all).toContain('작업 c')
  expect(all).not.toContain('작업 a')
  expect(all).toContain('실행 1 · 완료 0 · 실패 0')
  await ui.unmount()
})

test('비운 에이전트는 많아도 되살아나지 않고, 다시 실행되면 보여 준다', async ($, on) => {
  const box = stubAgents(on)
  await $.session.start({ cwd: '/', surface: 'terminal', isInteractive: true })

  const old = Array.from({ length: 201 }, (_, i) => agent(`old${i}`, 'completed'))
  box.list = old
  await box.clock.advance(1000)
  box.list = [...old, agent('new', 'running')]
  await box.clock.advance(2000)
  // 엔진이 한 번 일부만 돌려주었다가 다시 전부 돌려주어도 비운 것은 그대로다.
  box.list = [agent('new', 'running')]
  await box.clock.advance(1000)
  box.list = [...old, agent('new', 'running')]
  await box.clock.advance(1000)

  const ui = await $.ui.mount(PANE_PROPS)
  expect(await textsOf(ui)).toContain('실행 1 · 완료 0 · 실패 0')

  box.list = [agent('old0', 'running'), ...old.slice(1), agent('new', 'running')]
  await ui.unmount()
  await box.clock.advance(1000)
  const again = await $.ui.mount(PANE_PROPS)
  const all = await textsOf(again)
  expect(all).toContain('작업 old0')
  expect(all).toContain('실행 2 · 완료 0 · 실패 0')
  await again.unmount()
})

test('토큰은 1000 미만은 그대로, 100만에 가까우면 M으로 표시한다', async ($, on) => {
  const box = stubAgents(on)
  await $.session.start({ cwd: '/', surface: 'terminal', isInteractive: true })

  box.list = [agent('a', 'running', { tokenCount: 320 }), agent('b', 'running', { tokenCount: 999_700 })]
  await box.clock.advance(1000)

  const ui = await $.ui.mount(PANE_PROPS)
  const all = await textsOf(ui)
  expect(all).toContain('▁▅█ 320')
  expect(all).toContain('▁▅█ 1M')
  await ui.unmount()
})

test('끝난 에이전트는 최근 5개만 펼치고 나머지는 개수로 접는다', async ($, on) => {
  const box = stubAgents(on)
  await $.session.start({ cwd: '/', surface: 'terminal', isInteractive: true })

  box.list = [1, 2, 3, 4, 5, 6, 7].map(n => agent(`n${n}`, 'completed'))
  await box.clock.advance(1000)

  const ui = await $.ui.mount(PANE_PROPS)
  const all = await textsOf(ui)
  expect(all).toContain('✓ 외 2개')
  expect(all).not.toContain('작업 n2')
  expect(all).toContain('작업 n3')
  await ui.unmount()
})

test('패널이 놓일 자리가 없으면 상태 표시에 요약을 넣고, 끝나면 지운다', async ($, on) => {
  const box = stubAgents(on, false)
  await $.session.start({ cwd: '/', surface: 'terminal', isInteractive: true })

  box.list = [agent('a', 'running'), agent('b', 'waiting'), agent('c', 'completed')]
  await box.clock.advance(1000)
  expect(box.status).toContain('⠹ 1 실행 · ◷ 1 대기 · ✓ 1')
  expect(box.status).toContain('/agents-pane')

  box.list = [agent('a', 'completed'), agent('b', 'completed')]
  await box.clock.advance(1000)
  expect(box.status).toBeUndefined()
})

test('모두 끝난 뒤 사용자가 새 질문을 보낼 때만 패널을 닫는다', async ($, on) => {
  const box = stubAgents(on)
  let closed = 0
  on('ui.close', () => {
    closed += 1
    return { value: undefined }
  })
  on('prompt.submit', (_: unknown, e: any) => ({ text: e.text }))
  await $.session.start({ cwd: '/', surface: 'terminal', isInteractive: true })
  const ask = () => $.prompt.submit({ text: '다음', origin: { kind: 'composer' } } as any)

  box.list = [agent('a', 'running')]
  await box.clock.advance(1000)
  await ask()
  expect(closed).toBe(0)

  box.list = [agent('a', 'completed')]
  await box.clock.advance(1000)
  await ask()
  expect(closed).toBe(1)
})
````

## 단계 2. 검증

1. `claude plugin validate <MOD_DIR>`를 실행해 주세요. 타입 오류(`error TS`)나 `skipped`가 없어야 합니다. README와 LICENSE가 없다는 항목은 공유용 제출 규칙이라 무시해도 됩니다.
2. `claude plugin test <MOD_DIR>`를 실행해 주세요. 테스트 7건이 모두 통과해야 합니다.
3. 실패가 있으면 코드를 임의로 고치지 말고 출력 전체를 보여 주세요.

## 단계 3. 현재 세션에 바로 적용

Claude는 슬래시 명령을 직접 실행할 수 없으므로, 사용자에게 `/reload-plugins`를 입력한 뒤 `/agents-pane`으로 패널이 열리는지 확인하라고 안내해 주세요.

## 알아 둘 점

- **패널 위치**: 터미널이 전체 화면 모드이고 110칸 이상일 때만 대화 우측에 놓입니다. 그 밖에는 입력창 위에 놓입니다.
- **자동으로 열리는 폭**: 에이전트 시작으로 자동 열기는 폭이 넉넉해야 합니다(기본 144칸). `/agents-pane`은 폭과 상관없이 열립니다.
- **차례로 실행할 때**: 앞의 에이전트가 모두 끝난 뒤 다음 것이 시작되면, 한 응답 안이라도 앞의 기록은 비워집니다.
