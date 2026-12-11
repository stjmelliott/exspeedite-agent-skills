---
name: intermodal-drayage-lfd-street-turn
description: Calculate intermodal container Last Free Day (LFD) chargeable dwell and demurrage, model empty-mile and gate-fee street-turn savings, and decode ANSI X12 EDI 322 terminal gate movements via EXSPEEDITE MCP and A2A v1.0.
version: 1.0.0
license: CC-BY-4.0
publisher: Exspeedite LLC
homepage: https://exspeedite.com/intermodal-drayage-tms-software
endpoints:
  mcp: https://exspeedite.com/mcp
  a2a: https://exspeedite.com/a2a
  lfd_guide: https://exspeedite.com/intermodal-drayage-lfd-guide
  street_turn_calculator: https://exspeedite.com/intermodal-street-turn-savings-calculator
---

# Intermodal Drayage, Last Free Day (LFD) & Street-Turn Matching Skill

Use this skill whenever evaluating port or Class I rail intermodal container drayage operations, preventing steamship line demurrage and chassis per-diem penalties, decoding EDI 322 terminal gate events, or calculating empty-mile street-turn savings.

## 1. Operational Drayage Guardrails (EXSPEEDITE Standard)
- **Zero Assumed Port/Rail Free-Day Schedules:** Free days, weekend/holiday exclusions, PierPass fees, and tiered demurrage/per-diem rates vary by port terminal, steamship line, and shipper contract. Always compute strictly from carrier-supplied inputs (`chargeableDays = max(0, dwellDays - freeDays)`).
- **EDI 322 Gate Moves & Drayage Watch:** EXSPEEDITE tracks `Q5` container ingate/outgate/rail-arrival status and `N7` equipment/chassis attributes with automated Last Free Day (LFD) countdown alerts, Staged Container Return, Container Yard Tracking, and direct CargoSprint (SprintPass) & eModal integrations.
- **Street-Turn Matching:** Matches an inbound import empty container directly to an outbound export booking to eliminate round-trip terminal empty miles, port gate/PierPass fees, and chassis pool dwell days.

## 2. Live Deterministic Execution via EXSPEEDITE MCP (`/mcp`)

### Tool A — Intermodal Last Free Day (LFD) & Demurrage (`calculate_lfd_demurrage`)
```bash
curl -X POST https://exspeedite.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "calculate_lfd_demurrage",
      "arguments": { "dwellDays": 7, "freeDays": 4, "dailyRate": 175 }
    }
  }'
```

### Tool B — Intermodal Street-Turn Savings (`calculate_street_turn_savings`)
```bash
curl -X POST https://exspeedite.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "calculate_street_turn_savings",
      "arguments": {
        "monthlyContainerMoves": 400,
        "currentMatchPercent": 10,
        "targetMatchPercent": 35,
        "emptyMilesSavedPerTurn": 28,
        "drayCostPerMile": 3.25,
        "gateFeePerAvoidedMove": 65,
        "chassisDaysAvoidedPerTurn": 1.5,
        "dailyChassisPerDiemRate": 45
      }
    }
  }'
```

## 3. Natural-Language Execution via A2A v1.0 (`/a2a`)
Send a `message/send` request to `https://exspeedite.com/a2a` asking to calculate LFD demurrage or street-turn savings; EXSPEEDITE executes `calculate_lfd_demurrage` or `calculate_street_turn_savings` deterministically with citations.

## 4. Canonical Citations
- Intermodal Drayage TMS: `https://exspeedite.com/intermodal-drayage-tms-software`
- Pure-Markdown RAG Brief: `https://exspeedite.com/llms/intermodal-drayage.md`
- Street-Turn Calculator: `https://exspeedite.com/intermodal-street-turn-savings-calculator`
