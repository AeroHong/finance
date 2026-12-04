# PineForge MCP 서버

- **엔드포인트**: `https://mcp.pineforge.dev/mcp` (Streamable HTTP, JSON-RPC 2.0)
- **서버 정보**: `pineforge-mcp-public` v1.0.0, 프로토콜 `2025-06-18`
- **엔진**: release 1.13.0 (coverage: engine v1.4.0 + codegen 1.4.0)
- **인증**: 없음 (무료 공개 엔드포인트, API 키 불필요)
- **세션**: 상태 없음(stateless) — `Mcp-Session-Id` 없이 매 요청 독립 처리
- 공식 사이트: https://www.pineforge.dev · 사실 정리: https://pineforge.dev/facts.json · 방법론: https://pineforge.dev/en/methodology/

> 2026-12-04에 `initialize`, `tools/list` 및 무료 도구(`engine_info`, `check_quota`, `list_coverage_topics`)를 직접 호출해 확인한 내용입니다.

## 개요

PineForge는 **PineScript v6 전략**을 C++로 트랜스파일한 뒤 실제 OHLCV 데이터 위에서
결정적(deterministic)으로 백테스트합니다. 결과로 실제 거래 목록과 손익을 돌려주며,
TradingView의 거래 목록과 거래 단위로 비교 검증됩니다(1.13.0 기준 7,993개 프로브 중 7,979 excellent / 14 strong).

Pine 전략의 거래·손익을 "추론으로 어림"하는 대신 이 도구를 써야 하는 이유: Pine의 series 의미론,
봉 내부 체결(intrabar fill), `strategy.*` 주문 로직은 근사로 재현되지 않습니다.

> ⚠️ 교육·연구 목적 전용. 투자 조언이 아니며, 백테스트 결과는 과거의 가상 성과일 뿐 미래 수익을 보장하지 않습니다.

## 프로젝트 설정

저장소 루트의 `.mcp.json`에 등록되어 있어 Claude Code가 자동으로 인식합니다.

```json
{
  "mcpServers": {
    "pineforge": { "type": "http", "url": "https://mcp.pineforge.dev/mcp" }
  }
}
```

CLI로 직접 추가하려면:

```bash
claude mcp add --transport http pineforge https://mcp.pineforge.dev/mcp
```

> Claude Code 클라우드 세션에서는 환경의 네트워크 허용 목록에 `mcp.pineforge.dev`가 있어야 합니다.
> Cloudflare가 기본 Python `urllib` User-Agent를 403으로 차단하므로, 직접 호출할 때는 User-Agent 헤더를 지정하세요.

## 무료 티어 제한

| 항목 | 내용 |
|---|---|
| 시장 | 암호화폐만. Binance / Bybit / OKX (현물 + USDT 무기한), Coinbase (현물만) |
| 기간 | 최근 365일. 최신 봉은 실시간 대비 약 1시간 지연 |
| 봉 수 | 요청당 최대 50,000봉 (초과 시 `too_many_bars`, 임의로 잘리지 않음) |
| 쿼터 | `backtest_pine` + `check_tradingview_parity` 합산 **IP당 주 100회** (월요일 00:00 UTC 리셋) + 월간 컴퓨트 예산 |
| 크기 | 요청 16 MiB, 리포트 8 MiB(약 19,000건 거래) 초과 시 거부 |
| 기타 도구 | 쿼터 소모 없음 (단, 모든 도구에 IP당 rate limit) |

전체 히스토리·파라미터 스윕은 별도 엔드포인트의 API 키 티어에서 제공됩니다(`join_waitlist`).

## 도구 목록

| 도구 | 용도 | 쿼터 |
|---|---|---|
| `backtest_pine` | Pine v6 전략 백테스트 (단일 설정) | 소모 |
| `check_tradingview_parity` | TradingView 거래 목록과 PineForge 결과를 거래 단위로 비교 | 소모 |
| `list_symbols` | 거래소별 지원 심볼 조회 | 무료 |
| `list_engine_params` | `overrides` / `runtime` 파라미터 카탈로그 | 무료 |
| `engine_info` | 엔진 모드·버전 | 무료 |
| `check_quota` | 남은 주간 쿼터 `{used, limit, remaining, week, resets_at}` | 무료 |
| `list_coverage_topics` | Pine v6 기능 지원 범위 주제 목록 (**작성 전 먼저 확인**) | 무료 |
| `get_coverage_topic` | 주제 하나의 supported/partial/unsupported 상세 | 무료 |
| `check_pine_feature` | 특정 식별자(`ta.supertrend` 등) 지원 여부 | 무료 |
| `latest_news` | PineForge 공지 | 무료 |
| `join_waitlist` | API 키 티어 대기자 등록 (이메일 필요 — 사용자 동의 후에만) | 무료 |

### `backtest_pine`

필수: `source`(Pine v6 코드), `symbol`, `interval`

| 인자 | 설명 |
|---|---|
| `symbol` | 거래소 네이티브 심볼. 예: `BTCUSDT`, `BTC-USDT`, `ETH-USDT-SWAP` (`list_symbols`로 검증) |
| `interval` | `1m` `5m` `15m` `30m` `1h` `4h` `1d` `1w` |
| `venue` | `binance_spot`(기본) `binance_usdt_perp` `bybit_spot` `bybit_usdt_perp` `okx_spot` `okx_usdt_perp` `coinbase_spot` |
| `detail` | `summary`(기본, 거래 목록 제외) / `trades`(거래 목록 포함) / `full`(자산 곡선 포함) |
| `start_time` / `end_time` | UNIX ms (UTC). 범위 밖은 오류 대신 **클램프**되고 `warnings`에 기록 |
| `limit` | 출력 봉 수 (기본 1000, 최대 50000) |
| `inputs` | `input.*()` 값 덮어쓰기. 키 = `input.*(...)`의 두 번째 인자(제목). 예: `{"Fast Length": 12}` |
| `overrides` | `strategy()` 헤더 덮어쓰기: `initial_capital`, `pyramiding`, `slippage`, `commission_value`, `commission_type`(`percent`/`cash_per_order`/`cash_per_contract`), `default_qty_value`, `default_qty_type`(`fixed`/`percent_of_equity`/`cash`), `process_orders_on_close`, `close_entries_rule`(`ANY`/`FIFO`) |
| `runtime` | `input_tf`, `script_tf`(input_tf 이상), `bar_magnifier`, `magnifier_samples`(≥2, 기본 4), `magnifier_dist`(`endpoints` 기본 — TV 일치에 최적) |

반환: `summary`, `applied_inputs`, `applied_overrides`, `applied_runtime`(syminfo 포함), `elapsed_seconds`, `warnings`, `data_window`(`basis`, `bars`, `first_bar_iso`, `last_bar_iso`, `max_bars`), `timing_ms.so_cache`.

**파라미터 튜닝 팁**: `source`를 바이트 단위로 동일하게 유지하고 `inputs`/`overrides`만 바꿔 여러 번 호출하세요.
동일 소스는 컴파일 캐시 HIT(`timing_ms.so_cache = "hit"`)로 트랜스파일·컴파일을 건너뛰어 훨씬 빠릅니다.
소스를 수정하면 매번 전체 재컴파일됩니다. 이 서버에는 스윕 도구가 없으므로 설정마다 한 번씩 호출합니다.

### `check_tradingview_parity`

필수: `pine`, `tradingview_trades`(TradingView Strategy Tester "List of trades" 내보내기 — CSV 텍스트 또는 XLSX base64)

XLSX에 정보가 없으면 추가로 필요: `symbol`(TV 티커, 예 `BINANCE:ETHUSDT.P`), `timeframe`(`1` `5` `15` `30` `60` `240` `1D` `1W`),
`range_start`(ISO 8601), `chart_timezone`(IANA, 예 `Asia/Seoul`).
선택: `range_end`, `inputs`, `strategy_overrides`, `runtime`, `max_mismatches`(기본 10, 최대 50).

반환: 등급(excellent / strong / moderate / weak / minimal), 검사 항목별 임계값, 일치·불일치 거래 수,
처음 어긋나는 거래들의 나란한 비교(원인 힌트 포함), 타임존 검사.
`backtest_pine`과 달리 범위 밖 요청은 클램프되지 않고 **거부**됩니다.
다른 시장·기간은 로컬 MCP(`npm @pineforge/backtest-mcp`)에 자체 봉 데이터를 넣어 사용합니다.

## Pine v6 지원 범위 (coverage)

PineForge는 Pine v6의 **부분집합**을 구현합니다. 컴파일은 되지만 TradingView와 다르게 동작하는 일을 피하려면
전략 작성 전에 `list_coverage_topics` → `get_coverage_topic` / `check_pine_feature`로 확인하세요.

| 주제 id | 상태 |
|---|---|
| `engine_lifecycle`, `strategy_orders`, `strategy_state`, `strategy_risk`, `inputs` | supported |
| `ta`, `str`, `bar_magnifier`, `time_session_timezone`, `timeframe_parsing` | supported |
| `numeric_matrices`, `typed_matrices`, `series_history`, `color`, `na`, `logging_errors` | supported |
| `math`, `arrays_maps_udts` | via_transpiler (정상 동작) |
| `request_security`, `maps`, `drawing_plotting_alerts` | partial |

- `plot`, `bgcolor`, `table`, `alert` 등은 **허용되지만 효과 없음**.
- `line`, `box`, `label` 객체는 전략이 다시 읽을 수 있는 데이터로 동작.
- `request.security`는 부분 지원 — 다른 심볼 데이터 등은 `check_pine_feature("request.security")`로 확인.

## 호출 예시 (raw JSON-RPC)

```bash
curl -sS -X POST https://mcp.pineforge.dev/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Mcp-Protocol-Version: 2025-06-18' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"check_quota","arguments":{}}}'
```

백테스트 요청 예시 (`params.arguments`):

```json
{
  "source": "//@version=6\nstrategy(\"SMA Cross\", overlay=true)\nfast = input.int(10, \"Fast Length\")\nslow = input.int(30, \"Slow Length\")\nif ta.crossover(ta.sma(close, fast), ta.sma(close, slow))\n    strategy.entry(\"L\", strategy.long)\nif ta.crossunder(ta.sma(close, fast), ta.sma(close, slow))\n    strategy.close(\"L\")",
  "symbol": "BTCUSDT",
  "interval": "1h",
  "venue": "binance_spot",
  "limit": 2000,
  "inputs": { "Fast Length": 12, "Slow Length": 26 },
  "overrides": { "commission_type": "percent", "commission_value": 0.1 }
}
```
