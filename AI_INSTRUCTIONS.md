# AI Instructions: Flight Analysis Project

## Project Overview

This project provides AI-powered flight analysis tools to help find the best flight deals, optimal booking strategies, and pricing insights. It consists of 7 specialized commands that analyze different aspects of flight pricing and booking.

Canonical, tool-agnostic sources:
- Command registry: `commands.yaml`
- Prompt files: `prompts/commands/`
- Report template: `templates/report.md`

## Available Commands

### 1. `/hidden-route`
**Purpose**: Find alternative routing strategies and hidden city opportunities
**Use when**: User wants to explore cheaper routing options, nearby airports, or split ticketing
**Shortcut**: `hidden-route`

### 2. `/timing-sweet-spot`
**Purpose**: Identify optimal booking windows and departure timing
**Use when**: User needs to know when to book and when to fly for best prices
**Shortcut**: `timing`

### 3. `/price-manipulation-detector`
**Purpose**: Analyze and avoid airline price inflation tactics
**Use when**: User suspects prices increasing due to search behavior
**Shortcut**: `price-manip`

### 4. `/geo-pricing-bypass`
**Purpose**: Compare prices across different countries and currencies
**Use when**: User wants to explore international pricing arbitrage opportunities
**Shortcut**: `geo-price`

### 5. `/fare-rule-exploiter`
**Purpose**: Decode fare rules and optimize ticket class selection
**Use when**: User needs to understand fare restrictions and find cost savings
**Shortcut**: `fare-rules`

### 6. `/airline-vs-ota`
**Purpose**: Compare airline direct vs OTA pricing and features
**Use when**: User wants to know where to book for best value
**Shortcut**: `airline-ota`

### 7. `/price-drop-watch`
**Purpose**: Create price monitoring strategies without triggering increases
**Use when**: User wants to track prices over time for best deal
**Shortcut**: `price-watch`

## Report Generation Workflow

### 1. User Request Analysis

When a user requests flight analysis:
- Identify the route (origin → destination)
- Determine which command(s) are needed
- Confirm if they want a comprehensive report or specific analysis

### 2. Running Commands

**For Single Command Analysis**:
```
User: "Find hidden routes for my flight from London to Tokyo"
AI Action:
1. Invoke /hidden-route command
2. Provide route: London (LHR/LGW/STN/LTN/SEN) to Tokyo (NRT/HND)
3. Generate analysis based on command prompt
4. Save report to reports/ folder
```

**For Multi-Command Analysis** (Comprehensive Report):
```
User: "I want a full analysis for Warsaw to Singapore"
AI Action:
1. Run /hidden-route analysis
2. Run /timing-sweet-spot analysis
3. Combine analyses into single comprehensive report
4. Save to reports/ folder
```

### 3. Report File Naming Convention

**Format**: `YYYY-MM-DD_HHMM_ORIGIN-DEST_command-shortcut.md`

**Components**:
- **Date**: `YYYY-MM-DD` (e.g., 2026-01-14)
- **Time**: `HHMM` in 24-hour format (e.g., 2215 for 10:15 PM)
- **Route**: `ORIGIN-DEST` using IATA codes when clear, city names otherwise
  - Use hyphens between cities: `WAW-SIN`, `NYC-LON`, `LAX-TYO`
  - Multiple airports: Use city name or primary code
- **Command**: Short identifier from table above
  - Single command: Use shortcut (e.g., `hidden-route`, `timing`)
  - Multiple commands: Use `combined` or `full-analysis`

**Examples**:
```
2026-01-14_2210_WAW-SIN_hidden-route.md
2026-01-14_2215_WAW-SIN_timing.md
2026-01-14_2220_WAW-SIN_full-analysis.md
2026-01-15_0930_NYC-LON_geo-price.md
2026-01-15_1445_LAX-TYO_fare-rules.md
2026-01-16_1800_BER-SYD_combined.md
```

### 4. Report File Location

**All reports MUST be saved to**: `reports/` directory

Use relative paths from the project root (for example: `reports/YYYY-MM-DD_HHMM_ORIGIN-DEST_command.md`).

### 5. Report Structure

Each report should include:

**Header**:
```markdown
# Flight Analysis Report: [Route Name]
**Route**: [Origin] → [Destination]
**Analysis Type**: [Command names used]
**Report Generated**: [Full datetime]
**Requested By**: User

---
```

**Body**:
- Command-specific analysis sections
- Clear headings and structure
- Tables for comparisons
- Actionable recommendations
- Risk assessments
- Summary sections

**Footer**:
```markdown
---

**Report End**

*Generated using Flight Analysis Tools*
*Commands used: [list of commands]*
*For questions or updates, re-run the analysis with current pricing data*
```

## Usage Examples

### Example 1: Single Command Analysis

**User Input**:
```
"Analyze hidden routing options for Paris to New York"
```

**AI Workflow**:
1. Recognize this needs `/hidden-route` command
2. Extract route: Paris (CDG/ORY) → New York (JFK/EWR/LGA)
3. Generate analysis using hidden-route methodology
4. Create filename: `2026-01-14_2230_CDG-NYC_hidden-route.md`
5. Save to: `reports/2026-01-14_2230_CDG-NYC_hidden-route.md`
6. Confirm to user: "Report saved to reports/2026-01-14_2230_CDG-NYC_hidden-route.md"

### Example 2: Multi-Command Analysis

**User Input**:
```
"I want a complete flight analysis for Berlin to Sydney"
```

**AI Workflow**:
1. Recognize this needs comprehensive analysis
2. Plan to run: `/hidden-route` + `/timing-sweet-spot` (minimum)
3. Ask user: "Would you like just routing and timing, or full analysis including pricing strategies?"
4. Based on response, run selected commands
5. Combine into single report
6. Create filename: `2026-01-14_2235_BER-SYD_full-analysis.md`
7. Save to: `reports/2026-01-14_2235_BER-SYD_full-analysis.md`

### Example 3: Specific Strategy Analysis

**User Input**:
```
"How can I avoid price increases when searching for flights to Bangkok from London?"
```

**AI Workflow**:
1. Recognize this needs `/price-manipulation-detector` + `/price-drop-watch`
2. Extract route: London → Bangkok
3. Generate analysis focused on search behavior and monitoring
4. Create filename: `2026-01-14_2240_LON-BKK_price-manip.md`
5. Save to: `reports/2026-01-14_2240_LON-BKK_price-manip.md`

### Example 4: Comparison Analysis

**User Input**:
```
"Should I book my Rome to Dubai flight on the airline website or Expedia?"
```

**AI Workflow**:
1. Recognize this needs `/airline-vs-ota` command
2. Extract route: Rome (FCO) → Dubai (DXB)
3. Generate platform comparison analysis
4. Create filename: `2026-01-14_2245_FCO-DXB_airline-ota.md`
5. Save to: `reports/2026-01-14_2245_FCO-DXB_airline-ota.md`

## Best Practices

### For AI Agents Using This Project

1. **Always confirm the route clearly**
   - Ask for clarification if multiple airports exist
   - Use IATA codes in filenames when unambiguous
   - Default to primary airport if unclear

2. **Save every analysis as a report**
   - Never generate analysis without saving it
   - Use proper filename format consistently
   - Always save to `reports/` directory

3. **Use appropriate commands**
   - Match user needs to command capabilities
   - Combine commands when comprehensive analysis needed
   - Don't force all commands if user has specific question

4. **Provide context in reports**
   - Include date/time prominently
   - Note that prices change frequently
   - Provide actionable next steps
   - Include relevant warnings and risks

5. **File naming consistency**
   - Always use 24-hour time format
   - Always use YYYY-MM-DD date format
   - Use hyphens in routes (not underscores)
   - Use lowercase for command shortcuts
   - Include file extension `.md`

6. **Report quality**
   - Structure information clearly
   - Use markdown formatting effectively
   - Include tables for comparisons
   - Provide executive summary at top
   - End with clear recommendations

7. **User communication**
   - Confirm report saved and provide filename
   - Offer to generate additional analyses if helpful
   - Explain which commands were used and why
   - Provide path to saved report

## Command Selection Guide

Use this decision tree to select appropriate commands:

**User wants to find cheaper alternatives?**
→ `/hidden-route`

**User wants to know when to book?**
→ `/timing-sweet-spot`

**User thinks prices are rising due to searches?**
→ `/price-manipulation-detector` + `/price-drop-watch`

**User wants to book from different country for better price?**
→ `/geo-pricing-bypass`

**User doesn't understand fare restrictions?**
→ `/fare-rule-exploiter`

**User wants to know where to book?**
→ `/airline-vs-ota`

**User wants to monitor prices over time?**
→ `/price-drop-watch`

**User wants comprehensive analysis?**
→ Combine relevant commands (typically `/hidden-route` + `/timing-sweet-spot`)

## Error Handling

### If route is unclear:
```
Ask: "Could you specify the departure and arrival cities/airports?
For example: 'London Heathrow (LHR) to Tokyo Narita (NRT)'"
```

### If command doesn't match need:
```
Clarify: "For [user's goal], I recommend using [command name].
This will analyze [what it does]. Does that sound right?"
```

### If reports folder doesn't exist:
```
mkdir -p reports
```

### If filename conflict exists:
```
Append sequence number: 2026-01-14_2250_LON-NYC_timing_2.md
```

## Quality Checklist

Before saving any report, verify:
- [ ] Report contains comprehensive analysis
- [ ] Filename follows convention exactly
- [ ] File is saved to `reports/` directory
- [ ] Date and time are current
- [ ] Route is clearly identified
- [ ] Command shortcut is correct
- [ ] Report includes header with metadata
- [ ] Content is well-structured with markdown
- [ ] Actionable recommendations included
- [ ] Risks and warnings provided where relevant
- [ ] User has been notified of saved report location

## Report Retention

- Reports are saved for user reference
- Users can compare analyses over time
- Same route analyzed at different times shows price evolution
- Keep all reports unless user requests deletion

## Future Enhancements

As project evolves, update this file with:
- New commands added
- Changed filename conventions
- Additional analysis types
- Integration with real-time pricing APIs
- Automated price tracking features

---

**Last Updated**: 2026-01-14
**Version**: 1.0
**Maintained By**: AI Flight Analysis System
