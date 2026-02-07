# Quick Reference Guide

## Commands at a Glance

### 🔍 Route Analysis
```bash
/hidden-route       # Find cheaper alternative routes
/timing-sweet-spot  # When to book and fly
```

### 💰 Price Optimization
```bash
/price-manipulation-detector  # Avoid price inflation
/geo-pricing-bypass          # Book from cheaper markets
/fare-rule-exploiter         # Optimize ticket classes
```

### 📊 Booking Platforms
```bash
/airline-vs-ota     # Where to book for best value
/price-drop-watch   # Monitor prices effectively
```

## Common Use Cases

| What You Want | Commands to Use |
|---------------|-----------------|
| **Cheapest possible flight** | `/hidden-route` + `/timing-sweet-spot` |
| **When to book** | `/timing-sweet-spot` |
| **Avoid price increases** | `/price-manipulation-detector` + `/price-drop-watch` |
| **Book from abroad** | `/geo-pricing-bypass` |
| **Understand ticket restrictions** | `/fare-rule-exploiter` |
| **Airline vs Expedia** | `/airline-vs-ota` |
| **Track prices safely** | `/price-drop-watch` |
| **Full analysis** | Multiple commands combined |

## Example Requests

### Quick Analysis
- "Find hidden routes for NYC to London"
- "When should I book my flight to Tokyo?"
- "Should I book on United.com or Expedia?"

### Comprehensive Analysis
- "Full analysis for Warsaw to Singapore"
- "I need everything on Paris to New York flights"
- "Complete guide for booking Los Angeles to Sydney"

### Specific Problems
- "Prices keep going up when I search"
- "Can I book cheaper from a different country?"
- "What's the difference between economy saver and flex?"

## Report Locations

All reports saved to: `reports/`

## Tool-Agnostic Sources

- Command registry: `commands.yaml`
- Prompts: `prompts/commands/`
- Report template: `templates/report.md`
- Compatibility guide: `AI_COMPATIBILITY.md`

Example filenames:
- `2026-01-14_1100_WAW-SIN_full-analysis.md`
- `2026-01-15_1430_NYC-LON_hidden-route.md`
- `2026-01-16_0900_LAX-TYO_timing.md`

## Quick Tips

### For Cheapest Flights
1. Use `/hidden-route` to find alternatives
2. Use `/timing-sweet-spot` to book at right time
3. Book Tuesday/Wednesday afternoons
4. Fly Tuesday/Wednesday
5. Book 8-10 weeks in advance

### For Price Tracking
1. Use `/price-drop-watch` for strategy
2. Set up Google Flights alerts
3. Search in incognito mode
4. Clear cookies between searches
5. Don't search more than 2x per day

### For International Booking
1. Use `/geo-pricing-bypass` to compare markets
2. Check airline's country-specific sites
3. Consider currency and payment fees
4. Understand risks and restrictions

## Command Shortcuts in Reports

| Shortcut | Full Command |
|----------|--------------|
| `hidden-route` | /hidden-route |
| `timing` | /timing-sweet-spot |
| `price-manip` | /price-manipulation-detector |
| `geo-price` | /geo-pricing-bypass |
| `fare-rules` | /fare-rule-exploiter |
| `airline-ota` | /airline-vs-ota |
| `price-watch` | /price-drop-watch |
| `full-analysis` | Multiple commands combined |
| `combined` | Multiple specific commands |

## File Naming Format

```
YYYY-MM-DD_HHMM_ORIGIN-DEST_command.md

Examples:
2026-01-14_2230_JFK-LAX_timing.md
2026-01-15_1400_BER-SYD_full-analysis.md
2026-01-16_0930_LON-BKK_price-watch.md
```

## Project Structure

```
flights/
├── commands.yaml          # Command registry
├── .claude/commands/      # 7 AI commands
├── reports/              # Your flight analyses
├── prompts/commands/      # Tool-agnostic prompts
├── templates/report.md    # Report template
├── AI_COMPATIBILITY.md    # Tool-agnostic usage
├── AI_INSTRUCTIONS.md    # For AI (don't edit)
├── README.md            # Full documentation
├── QUICK_REFERENCE.md   # This file
└── .gitignore          # Git configuration
```

## Getting Started

1. **Choose your route**: "I'm flying from X to Y"
2. **State your need**: "I want to find the cheapest option"
3. **AI runs analysis**: Using appropriate commands
4. **Get report**: Saved to `reports/` folder
5. **Take action**: Follow recommendations

## Best Practices

✅ **Do:**
- Be specific about cities/airports
- Mention your travel dates
- State your priorities (budget/flexibility)
- Ask follow-up questions
- Save reports for reference

❌ **Don't:**
- Expect real-time prices (use reports as guides)
- Ignore risk warnings in reports
- Assume strategies work for all routes
- Skip reading full analysis

## Need Help?

- **Full documentation**: See `README.md`
- **AI instructions**: See `AI_INSTRUCTIONS.md`
- **Tool-agnostic guide**: See `AI_COMPATIBILITY.md`
- **Past analyses**: Check `reports/` folder
- **Command details**: See `.claude/commands/` folder

## One-Liners

**Budget travel**: "Find the cheapest way from [A] to [B]"
**Smart booking**: "When and where should I book [A] to [B]?"
**Full analysis**: "Complete flight analysis for [A] to [B]"
**Price safety**: "How do I search for [A] to [B] without prices rising?"
**Platform choice**: "Should I book [A] to [B] on airline or OTA?"

---

*Save this file for quick reference when requesting flight analyses!*
