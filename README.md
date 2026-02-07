# Flight Analysis AI Tools

Professional flight pricing analysis and optimization tools powered by AI.

## Overview

This project provides 7 specialized AI commands to analyze flight routes, find cheaper alternatives, optimize booking timing, and avoid pricing manipulation. Perfect for travelers who want to get the best flight deals using data-driven strategies.

## AI Tool Compatibility

This repo is tool-agnostic. Canonical sources for all AI tools:
- `commands.yaml`
- `prompts/commands/`
- `templates/report.md`
- `AI_COMPATIBILITY.md`

## Quick Start

### Available Commands

| Command | Purpose | When to Use |
|---------|---------|-------------|
| `/hidden-route` | Find alternative routing strategies | Want cheaper routes via nearby airports or hidden city tickets |
| `/timing-sweet-spot` | Find optimal booking windows | Need to know when to book and when to fly |
| `/price-manipulation-detector` | Avoid price inflation | Suspect prices rising due to your searches |
| `/geo-pricing-bypass` | Compare international pricing | Want to book from cheaper market/currency |
| `/fare-rule-exploiter` | Decode fare restrictions | Don't understand ticket class differences |
| `/airline-vs-ota` | Compare booking platforms | Deciding where to book (airline vs Expedia, etc.) |
| `/price-drop-watch` | Monitor prices effectively | Want to track prices without triggering increases |

### How to Use

1. **Single Analysis**: Ask for specific analysis
   ```
   "Find hidden routes for London to Tokyo"
   "When should I book my flight to Singapore?"
   ```

2. **Comprehensive Analysis**: Request full analysis
   ```
   "Create full flight analysis for Warsaw to Singapore"
   "Analyze all options for my New York to Paris trip"
   ```

3. **Find Your Reports**: All analyses are saved in `reports/` folder
   - Filename format: `YYYY-MM-DD_HHMM_ORIGIN-DEST_analysis-type.md`
   - Example: `2026-01-14_1100_WAW-SIN_full-analysis.md`

## Example Analyses

### Example 1: Budget Traveler
```
"I want the cheapest way to get from Berlin to Tokyo"
```
AI will run: `/hidden-route` + `/timing-sweet-spot`
Output: Comprehensive routing alternatives and optimal booking timing

### Example 2: Smart Searcher
```
"How do I search for flights to Bali without prices going up?"
```
AI will run: `/price-manipulation-detector` + `/price-drop-watch`
Output: Clean search protocol and monitoring strategy

### Example 3: International Booker
```
"Can I get cheaper flights booking from a different country?"
```
AI will run: `/geo-pricing-bypass`
Output: Multi-market price comparison and legal access methods

## What You Get

Each report includes:
- ✅ Detailed price analysis
- ✅ Alternative routing options
- ✅ Optimal booking windows
- ✅ Risk assessments
- ✅ Step-by-step strategies
- ✅ Platform comparisons
- ✅ Actionable recommendations
- ✅ Cost savings estimates

## Project Structure

```
flights/
├── commands.yaml          # Command registry (tool-agnostic)
├── .claude/
│   └── commands/          # AI command definitions
│       ├── hidden-route.md
│       ├── timing-sweet-spot.md
│       ├── price-manipulation-detector.md
│       ├── geo-pricing-bypass.md
│       ├── fare-rule-exploiter.md
│       ├── airline-vs-ota.md
│       └── price-drop-watch.md
├── reports/               # Generated flight analyses
│   └── YYYY-MM-DD_HHMM_ORIGIN-DEST_type.md
├── prompts/               # Tool-agnostic prompts
│   └── commands/          # Command prompt files
├── templates/             # Shared report templates
│   └── report.md
├── AI_COMPATIBILITY.md    # Tool-agnostic usage guide
├── AI_INSTRUCTIONS.md     # Instructions for AI agents
└── README.md             # This file
```

## Report Naming Convention

Reports are automatically named with:
- **Date**: YYYY-MM-DD (when generated)
- **Time**: HHMM in 24-hour format
- **Route**: ORIGIN-DEST (airport codes or city names)
- **Type**: Analysis type (hidden-route, timing, full-analysis, etc.)

Example: `2026-01-14_2230_JFK-LAX_timing.md`

This makes it easy to:
- Find analyses by date
- See which route was analyzed
- Identify the type of analysis
- Compare analyses over time

## Command Details

### `/hidden-route`
Breaks down routes into:
- Hidden city ticketing opportunities
- Nearby airport alternatives
- Multi-leg combinations
- Split ticketing options
- Price gap explanations

### `/timing-sweet-spot`
Analyzes:
- Optimal booking windows (weeks in advance)
- Best days to book (day of week)
- Cheapest departure periods
- Seasonal pricing patterns
- Fare reset timing

### `/price-manipulation-detector`
Reveals:
- How cookies track searches
- Device-based pricing differences
- Location-based price inflation
- Clean search protocols
- Step-by-step avoidance strategy

### `/geo-pricing-bypass`
Compares:
- Prices across countries/currencies
- Regional market differences
- Legal access methods
- Payment considerations
- Total cost with fees

### `/fare-rule-exploiter`
Decodes:
- Ticket class restrictions
- Change/cancellation rules
- Routing permissions
- Validity periods
- Cost optimization strategies

### `/airline-vs-ota`
Evaluates:
- Direct airline booking
- Major OTAs (Expedia, Kayak, etc.)
- Regional platforms
- Fee structures
- Service quality vs price

### `/price-drop-watch`
Creates:
- Alert setup strategy
- Search frequency rules
- Timing optimization
- Behavioral guidelines
- Booking decision framework

## Tips for Best Results

1. **Be Specific**: Provide exact cities/airports when possible
2. **Mention Dates**: Include travel dates or flexibility level
3. **State Priorities**: Budget vs convenience, flexibility needs
4. **Ask Questions**: Follow up for clarification on any strategy
5. **Save Reports**: Reference past analyses when booking

## Use Cases

### Business Travelers
- Understand fare class differences (`/fare-rule-exploiter`)
- Compare airline direct vs OTA (`/airline-vs-ota`)
- Optimize change/cancellation policies

### Budget Travelers
- Find hidden routing options (`/hidden-route`)
- Identify booking sweet spots (`/timing-sweet-spot`)
- Monitor prices effectively (`/price-drop-watch`)

### Frequent Flyers
- Maximize loyalty program value
- Understand geo-pricing opportunities
- Avoid search-based price inflation

### International Travelers
- Compare cross-border pricing (`/geo-pricing-bypass`)
- Find optimal connection hubs
- Navigate complex routing options

## Limitations & Disclaimers

- ⚠️ Analyses based on historical patterns and industry knowledge
- ⚠️ Actual prices change in real-time
- ⚠️ Some strategies carry risks (clearly explained in reports)
- ⚠️ Always verify current prices before booking
- ⚠️ Reports are for informational purposes only
- ⚠️ Some tactics may violate airline terms of service (noted in reports)

## Privacy & Search Safety

This project teaches you how to:
- Search without triggering price increases
- Use private browsing effectively
- Manage cookies and tracking
- Rotate search patterns
- Set up passive monitoring

## Contributing

To add new analysis commands:
1. Create command file in `prompts/commands/`
2. Optionally mirror it in `.claude/commands/` for Claude compatibility
3. Update `commands.yaml`
4. Update `AI_INSTRUCTIONS.md`
5. Update `README.md`
6. Test with sample route

## Version History

- **v1.0** (2026-01-14): Initial release with 7 core commands
  - Hidden route analysis
  - Timing optimization
  - Price manipulation detection
  - Geo-pricing comparison
  - Fare rule decoding
  - Platform comparison
  - Price monitoring strategy

## Support

For questions or improvements:
- Review generated reports in `reports/` folder
- Check `AI_INSTRUCTIONS.md` for AI behavior
- Examine command files in `.claude/commands/`

## License

This is a personal flight analysis tool. Use at your own discretion.

---

**Happy travels and happy savings!** ✈️💰

*Get the best flight deals by understanding how airline pricing really works.*
