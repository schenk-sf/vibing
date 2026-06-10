# Demo Build Rules — Read This Before Building Anything

## You are building a DEMO, not a production org.

### What you CAN build:
- Custom Objects, Fields, Record Types, Page Layouts
- Simple Flows (Screen Flows, basic Record-Triggered)
- Permission Sets (simple, visible to all)
- Agentforce Agents (topics, actions, personas)
- Sample data (realistic, customer-branded)
- Reports and Dashboards
- Lightning Web Components with hardcoded mock data only

### What you MUST NOT build:
- Apex triggers or classes (breaks demos silently)
- Validation rules (blocks demo data entry)
- Complex approval processes
- LWCs with @wire adapters or real API calls
- Anything that requires specific permissions to see

### Golden rule: If it could break during a live customer call, don't build it.

always before planning read the @demoinstructions.MD 