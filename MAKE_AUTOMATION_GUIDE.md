# Beeswas Crypto Indicator - Make.com Automation Guide

## Overview

This Make.com automation blueprint provides a complete workflow for monitoring cryptocurrency indicators and sending automated alerts based on market movements.

## Features

The workflow includes:

- **Webhook Trigger**: Receives crypto price updates via webhook
- **Real-time Price Fetching**: Integrates with CoinGecko API to fetch current market data
- **Smart Routing**: Three conditional paths based on market indicators:
  - **Bullish Signal**: Triggered when 24h price change > +5%
  - **Bearish Signal**: Triggered when 24h price change < -5%
  - **Neutral**: Logged to Google Sheets for historical tracking

## Workflow Components

### 1. Webhook Trigger
- Receives crypto symbol and price data
- Can be triggered manually or by external services
- Expected payload:
  ```json
  {
    "symbol": "bitcoin",
    "price": 45000,
    "volume": 25000000000,
    "change_24h": 7.5
  }
  ```

### 2. CoinGecko API Integration
- Fetches real-time market data
- Retrieves:
  - Current USD price
  - 24-hour volume
  - 24-hour price change percentage

### 3. Conditional Routes

#### Bullish Signal (>5% increase)
- Sends Slack notification with green emoji 🚨
- Includes formatted price, change %, and volume
- Alert message emphasizes upward momentum

#### Bearish Signal (<-5% decrease)
- Sends Slack warning with alert emoji ⚠️
- Includes formatted price, change %, and volume
- Alert message indicates downward pressure

#### Neutral Signal (-5% to +5%)
- Logs data to Google Sheets for historical analysis
- Records timestamp, symbol, price, change, volume, and status

## Setup Instructions

### Step 1: Import the Blueprint

1. Log in to your Make.com account
2. Navigate to **Scenarios** in the left sidebar
3. Click the **"..."** menu button (top right)
4. Select **"Import Blueprint"**
5. Upload the `make-blueprint.json` file from this repository
6. Click **"Save"**

### Step 2: Configure Connections

The blueprint requires the following connections:

#### A. Slack Connection (for alerts)
1. Click on any Slack module in the imported scenario
2. Click **"Add"** next to the Connection field
3. Follow the OAuth process to connect your Slack workspace
4. Configure the channel name (default: `#crypto-alerts`)
5. Create the channel in Slack if it doesn't exist

#### B. Google Sheets Connection (for logging)
1. Click on the Google Sheets module
2. Click **"Add"** next to the Connection field
3. Authorize Make.com to access your Google Sheets
4. Create a new spreadsheet with the following columns:
   - Column A: Timestamp
   - Column B: Symbol
   - Column C: Price (USD)
   - Column D: 24h Change (%)
   - Column E: 24h Volume
   - Column F: Signal Type
5. Replace `/your-spreadsheet-id` with your actual spreadsheet ID
6. Update the sheet name if different from "Sheet1"

### Step 3: Set Up the Webhook

1. Click on the webhook module (first module)
2. Click **"Add"** to create a new webhook
3. Copy the generated webhook URL
4. Save the scenario

### Step 4: Customize Thresholds (Optional)

You can adjust the signal thresholds:

1. Click on the Router module (module 3)
2. Select each route to edit the filter conditions:
   - **Bullish**: Change from `5` to your preferred threshold
   - **Bearish**: Change from `-5` to your preferred threshold
   - **Neutral**: Adjust range accordingly

### Step 5: Activate the Scenario

1. Toggle the **"ON"** switch at the bottom of the scenario
2. Click **"Save"** to activate

## Testing the Workflow

### Option 1: Manual Webhook Test

Send a test request to your webhook URL:

```bash
curl -X POST https://hook.us1.make.com/your-webhook-id \
  -H "Content-Type: application/json" \
  -d '{
    "symbol": "bitcoin",
    "price": 45000,
    "volume": 25000000000,
    "change_24h": 7.5
  }'
```

### Option 2: Make.com Test Feature

1. Right-click on the webhook module
2. Select **"Run this module only"**
3. Enter test data in the dialog
4. Click **"OK"**
5. Observe the execution flow

## Usage Examples

### Monitor Bitcoin
```json
{
  "symbol": "bitcoin",
  "price": 45000,
  "volume": 25000000000,
  "change_24h": 7.5
}
```

### Monitor Ethereum
```json
{
  "symbol": "ethereum",
  "price": 3000,
  "volume": 15000000000,
  "change_24h": -6.2
}
```

### Monitor Multiple Cryptos

Set up a scheduler to trigger the webhook for different cryptocurrencies:

1. Add a **Schedule** module before the webhook
2. Configure it to run every 5 minutes
3. Add an **Iterator** to loop through your crypto list
4. Connect to the existing flow

## Customization Ideas

### 1. Add Email Notifications
- Insert a **Gmail** or **Email** module after the Slack notifications
- Send detailed reports to stakeholders

### 2. Add SMS Alerts for Critical Signals
- Integrate **Twilio** module for urgent alerts
- Set threshold at >10% or <-10% for critical signals

### 3. Store Historical Data in Database
- Replace Google Sheets with **MySQL** or **PostgreSQL** module
- Enable advanced analytics and queries

### 4. Add Multiple Crypto Sources
- Add more HTTP modules for different APIs
- Aggregate data from CoinMarketCap, Binance, etc.
- Compare prices across exchanges

### 5. Advanced Indicators
- Add **Math** modules to calculate:
  - Moving averages
  - RSI (Relative Strength Index)
  - MACD indicators
- Create more sophisticated trading signals

## Monitoring and Maintenance

### Check Execution History
1. Go to **Scenarios** > **History**
2. Review successful and failed executions
3. Click on any execution to see detailed logs

### Handle Errors
- Enable email notifications for errors in scenario settings
- Set up error handlers for API rate limits
- Configure retry logic for failed API calls

### Optimize Performance
- Adjust scenario schedule based on your needs
- Monitor operations usage in your Make.com plan
- Use filters to reduce unnecessary executions

## Troubleshooting

### Common Issues

**Issue**: Webhook not receiving data
- **Solution**: Check webhook URL is correct and accessible
- Verify payload format matches expected structure

**Issue**: Slack messages not sending
- **Solution**: Verify Slack connection is active
- Check channel name is correct and bot has access

**Issue**: Google Sheets not updating
- **Solution**: Verify spreadsheet ID is correct
- Check sheet name matches configuration
- Ensure Make.com has proper permissions

**Issue**: CoinGecko API errors
- **Solution**: Check API rate limits (50 calls/minute for free tier)
- Verify crypto symbol is correct (use lowercase)
- Consider adding delays between requests

## API Rate Limits

### CoinGecko (Free Tier)
- 50 calls per minute
- 10,000-50,000 calls per month
- Consider upgrading for higher frequency monitoring

### Make.com Operations
- Free plan: 1,000 operations/month
- Core plan: 10,000 operations/month
- Pro plan: 100,000 operations/month

## Security Best Practices

1. **Protect Your Webhook URL**: Don't share publicly
2. **Use API Keys**: Store in Make.com's secure connection storage
3. **Limit Permissions**: Grant minimal required access to Google Sheets
4. **Monitor Usage**: Regularly check for unusual activity
5. **Rotate Credentials**: Periodically update API keys and connections

## Support and Resources

- **Make.com Documentation**: https://www.make.com/en/help
- **CoinGecko API Docs**: https://www.coingecko.com/en/api
- **Slack API Docs**: https://api.slack.com/
- **Repository Issues**: Report issues on GitHub

## License

This automation blueprint is provided as-is for use with the Beeswas crypto indicator project.

## Contributing

Feel free to submit improvements or additional automation ideas via pull requests!
