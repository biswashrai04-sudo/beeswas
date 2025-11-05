# Quick Setup Reference

## 5-Minute Setup Guide

### 1. Import Blueprint (1 min)
```
Make.com → Scenarios → ... → Import Blueprint → Upload make-blueprint.json
```

### 2. Connect Slack (2 min)
- Click Slack module
- Add connection → Authorize workspace
- Set channel: `#crypto-alerts`
- Create channel in Slack if needed

### 3. Connect Google Sheets (2 min)
- Click Google Sheets module
- Add connection → Authorize Google account
- Create spreadsheet with columns:
  ```
  Timestamp | Symbol | Price (USD) | 24h Change (%) | 24h Volume | Signal Type
  ```
- Replace spreadsheet ID in module settings

### 4. Activate Scenario
- Toggle ON
- Save
- Copy webhook URL

### 5. Test
```bash
curl -X POST YOUR_WEBHOOK_URL \
  -H "Content-Type: application/json" \
  -d '{"symbol":"bitcoin","price":45000,"volume":25000000000,"change_24h":7.5}'
```

## Webhook Payload Format

```json
{
  "symbol": "bitcoin",      // CoinGecko symbol (lowercase)
  "price": 45000,           // Current price (optional)
  "volume": 25000000000,    // 24h volume (optional)
  "change_24h": 7.5         // 24h change % (optional)
}
```

## Signal Thresholds

| Signal   | Condition | Action |
|----------|-----------|--------|
| Bullish  | > +5%     | Slack alert with 🚨 |
| Bearish  | < -5%     | Slack alert with ⚠️ |
| Neutral  | -5% to +5%| Log to Google Sheets |

## Customization Points

1. **Thresholds**: Router module filters
2. **Channels**: Slack module channel field
3. **Crypto Sources**: HTTP module URL
4. **Alert Format**: Slack message text
5. **Sheet Structure**: Google Sheets columns

## Supported Cryptocurrencies

Use CoinGecko IDs (lowercase):
- bitcoin
- ethereum
- cardano
- solana
- polkadot
- dogecoin
- ripple (XRP)
- litecoin
- [Full list](https://api.coingecko.com/api/v3/coins/list)

## Common Issues

| Issue | Fix |
|-------|-----|
| "Invalid webhook" | Check URL is complete and correct |
| "Channel not found" | Create #crypto-alerts in Slack |
| "Sheet not found" | Verify spreadsheet ID and permissions |
| "Symbol not found" | Use lowercase CoinGecko symbol |

## Next Steps

- Read full guide: `MAKE_AUTOMATION_GUIDE.md`
- Add more cryptocurrencies to monitor
- Customize alert thresholds
- Add email/SMS notifications
- Set up scheduled monitoring
