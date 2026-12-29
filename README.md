# ChatSalone

Mobile messaging platform with OTP phone authentication, HMAC-SHA256 contact matching, instant phone-number DM connection, 4-tier message ticks, 24-hour image statuses with view tracking and auto-cleanup, WebRTC voice/video call signaling via `coturn`, and a **Main Host** registry with live WebSocket signups, CSV export, suspension/restoration, and audit logs.

**Developed by Hassan M. Fofanah (Skoolbwoy)**

## Quick Start

```bash
cp .env.example .env
docker compose up -d postgres redis coturn
psql "$DATABASE_URL" -f sql/001_schema.sql
npm install
npm start
```
