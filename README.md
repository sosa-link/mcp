# Sosa Tools MCP server

Sosa Tools is a remote MCP server for calculators, converters, and developer utilities from [sosa.link](https://sosa.link/).

![Sosa Tools](icon.svg)

- Server URL: `https://sosa.link/mcp`
- Transport: Streamable HTTP
- Authentication: optional. The free tier needs no key. A paid `Authorization: Bearer` API key raises the limits.
- Docs: [https://sosa.link/developers](https://sosa.link/developers)
- Registry name: `link.sosa/tools`

The server runs on sosa.link. This repository is the public listing, connection notes, and `server.json` for MCP directories.

## In this repository

- [`server.json`](server.json) — Official MCP Registry record
- [`mcp.json`](mcp.json) — Cursor connection config
- [`openapi.json`](openapi.json) — OpenAPI 3.1 file for the REST API
- [`tools.md`](tools.md) — the 103 API and MCP tools
- [`examples.md`](examples.md) — REST request examples
- [`llms.md`](llms.md) — notes for AI agents, with links to [llms.txt](https://sosa.link/llms.txt)
- [`CHANGELOG.md`](CHANGELOG.md)

## Connect

### Cursor

Add this to `.cursor/mcp.json` in a project, or to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sosa-link": {
      "url": "https://sosa.link/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "sosa-link": {
      "type": "http",
      "url": "https://sosa.link/mcp"
    }
  }
}
```

### Claude

In Claude, open Settings, then Connectors, choose Add custom connector, and paste `https://sosa.link/mcp`.

Claude Desktop can also use `mcp-remote`:

```json
{
  "mcpServers": {
    "sosa-link": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://sosa.link/mcp"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http sosa-link https://sosa.link/mcp
```

### ChatGPT

Turn on Developer mode, then create a connector with the MCP URL `https://sosa.link/mcp`. Authentication can stay off for the free tier.

## Paid access

Send a paid key as `Authorization: Bearer sosa_...`. An invalid or unpaid key is rejected and does not fall back to the free limits.

- Free: 10 requests a minute and 100 requests a day per IP
- Paid: 600 requests a minute and 100,000 requests a day per API key

Pricing: [https://sosa.link/pricing](https://sosa.link/pricing)

## Results

Every tool result includes `tool_url`, a link to the matching page on sosa.link, with the inputs filled in where the page supports it. Please show that link when you present a result.

## Tools

The live tool list is also available at [https://sosa.link/api/v1](https://sosa.link/api/v1).

### Converters

- `convert_units` — Unit Converter. Convert a value between units of length, mass, temperature, volume, area, speed, time or data size.
- `convert_timezone` — Timezone Converter. Convert a date and time from one time zone to another, with daylight saving applied.
- `convert_currency` — Currency Calculator. Convert an amount between world currencies using current exchange rates.
- `number_base` — Binary, Decimal and Hex Converter. Convert whole numbers between binary, octal, decimal, hexadecimal and other bases from 2 to 36.
- `roman_numerals` — Roman Numeral Converter. Convert a number from 1 to 3999 to Roman numerals, or Roman numerals back to a number.
- `number_to_words` — Number to Words Converter. Write a number in English words.
- `morse_code` — Morse Code Translator. Encode text to Morse code or decode Morse code to text.
- `format_xml` — XML Formatter. Pretty-print XML and check that tags are well formed.
- `xml_to_json` — XML to JSON. Convert XML into JSON.
- `json_to_xml` — JSON to XML. Convert JSON into XML.
- `csv_to_json` — CSV to JSON. Convert CSV text into JSON.
- `json_to_csv` — JSON to CSV. Convert JSON arrays or objects into CSV.
- `yaml_to_json` — YAML to JSON. Convert YAML into JSON.
- `json_to_yaml` — JSON to YAML. Convert JSON into indented YAML.
- `html_to_markdown` — HTML to Markdown. Convert HTML into Markdown.
- `cooking_convert` — Cups to ml and Cooking Converter. Convert US cooking volumes into metric volumes.
- `shoe_size` — Shoe Size Converter. Convert adult shoe sizes among US, UK and EU charts.
- `paper_size` — Paper Sizes: A4 and Letter. Return Letter or A4 dimensions and printable area.
- `date_format` — Date Format Converter. Rewrite a date as ISO, US, EU, Unix, UTC or a custom pattern.
- `file_size` — File Size Converter. Convert a file size into bytes, SI units and IEC units.

### Developer

- `hash_text` — Hash Generator. Hash text with MD5, SHA-1, SHA-256 or SHA-512.
- `base64` — Base64 Encoder / Decoder. Encode text to Base64 or decode Base64 back to text.
- `url_encode` — URL Encoder / Decoder. Percent-encode text for a URL, or decode it.
- `generate_uuid` — UUID Generator. Generate random version 4 UUIDs.
- `unix_timestamp` — Unix Timestamp Converter. Convert a Unix timestamp to a date, or a date to a timestamp.
- `format_json` — JSON Formatter. Pretty-print, minify or validate JSON.
- `ipv4_subnet` — IPv4 Subnet Calculator. Parse an IPv4 address and CIDR prefix.
- `chmod` — chmod Calculator. Convert Unix permissions between octal and symbolic form.
- `cron_explain` — Crontab Checker. Read a five-field cron line in plain English.
- `format_yaml` — YAML Formatter. Format or validate YAML.
- `format_sql` — SQL Formatter. Indent common SQL statements.
- `html_entities` — HTML Entity Encoder / Decoder. Escape text for HTML, or decode HTML entities.
- `jwt_decode` — JWT Decoder. Decode a JSON Web Token header and payload. The signature is not verified.
- `markdown_to_html` — Markdown Preview. Convert Markdown to HTML.
- `meta_tags` — Meta Tag Generator. Build title, description and Open Graph tags.

### Generators

- `generate_password` — Password Generator. Generate strong random passwords.
- `password_strength` — Password Strength Checker. Score a password. The password is not stored.
- `extract_proxies` — Proxy Extractor. Extract IPv4 `ip:port` values from pasted text.

### Text and content

- `word_count` — Word Counter. Count words, characters, sentences and paragraphs.
- `case_convert` — Case Converter. Convert text between common letter cases.
- `slugify` — Slug Generator. Turn a title into a URL slug.
- `line_tools` — Sort Lines and Remove Duplicates. Sort, dedupe, reverse, trim or number lines.
- `text_diff` — Text Diff Checker. Compare two texts line by line.
- `find_replace` — Find and Replace. Find and replace plain text.
- `lorem_ipsum` — Lorem Ipsum Generator. Generate placeholder text.

### Calculators

- `percentage` — Percentage Calculator. Work out percentages and percentage change.
- `date_difference` — Date Difference Calculator. Count the time between two dates.
- `age` — Age Calculator. Calculate age in years, months and days.
- `tip` — Tip Calculator. Work out the tip, total and amount per person.
- `gpa` — GPA Calculator. Calculate GPA and optional WAM.

### Money and banking

- `loan_payment` — Loan Repayment Calculator. Work out repayments for a loan or mortgage.
- `compound_interest` — Compound Interest Calculator. Grow savings with compound interest.
- `car_loan` — Car Loan Calculator. Work out car loan repayments, including fees and an optional balloon payment.
- `retirement_plan` — Retirement and FIRE Calculator. Project retirement savings or a FIRE age.
- `fire_plan_au` — FIRE Calculator Australia. Find an Australian FIRE number and the age work can stop, with super and optional Age Pension.
- `rent_vs_buy` — Rent vs Buy Calculator. Compare buying a home with renting.
- `inflation` — Inflation Calculator. Adjust an amount for inflation using official CPI data.
- `stamp_duty_au` — Stamp Duty Calculator (Australia). Work out Australian property transfer duty.
- `simple_interest` — Simple Interest Calculator. Work out simple interest.
- `savings_goal` — Savings Goal Calculator. Find the deposit needed to reach a savings goal.
- `credit_card_payoff` — Credit Card Payoff Calculator. See how long a credit card takes to clear.

### Health and fitness

- `bmi` — BMI Calculator. Calculate body mass index.
- `tdee` — TDEE Calculator. Estimate total daily energy expenditure.
- `body_fat` — Body Fat Calculator. Estimate body fat percentage.
- `ideal_weight` — Ideal Weight Calculator. Compare common ideal-weight formulas.
- `protein` — Protein Calculator. Estimate daily protein.
- `bmr` — BMR Calculator. Estimate resting calorie burn.
- `macros` — Macro Calculator. Split a calorie target into macros.
- `heart_rate_zones` — Heart Rate Zone Calculator. Find training heart rate zones.
- `one_rep_max` — One Rep Max Calculator. Estimate a one rep max.
- `sleep` — Sleep Calculator. Suggest bedtimes or wake times.
- `ffmi` — FFMI Calculator. Work out fat-free mass index.
- `waist_height` — Waist to Height Ratio Calculator. Compare waist size with height.
- `waist_hip` — Waist to Hip Ratio Calculator. Compare waist and hip measurements.
- `relative_fat_mass` — Relative Fat Mass Calculator. Estimate body fat from height and waist.
- `body_roundness` — Body Roundness Index Calculator. Calculate body roundness index.
- `water_intake` — Water Intake Calculator. Estimate daily water.
- `caffeine` — Caffeine Calculator. Add up caffeine from drinks.
- `creatine` — Creatine Calculator. Show a daily creatine amount.
- `calorie_deficit` — Calorie Deficit Calculator. See the daily deficit and time to a goal weight.
- `calorie_target` — Calorie Calculator. Set a daily calorie and macro target.
- `recomposition` — Body Recomposition Calculator. Set calorie and protein targets.
- `reverse_diet` — Reverse Diet Calculator. Plan a return from a diet to maintenance.
- `muscle_mass` — Muscle Mass Calculator. Estimate skeletal muscle mass.
- `body_shape` — Body Shape Index Calculator. Calculate a body shape index.
- `visceral_fat` — Visceral Fat Calculator. Estimate visceral fat area.
- `alcohol_calories` — Alcohol Calorie Calculator. Count calories in beer, wine or spirits.
- `portion` — Food Portion Calculator. Work out a food portion for a calorie target.
- `fasting` — Fasting Window Calculator. Show eating and fasting times.
- `vitamins` — Vitamin and Mineral Calculator. Look up reference intakes.
- `calories_burned` — Calories Burned Calculator. Estimate calories burned in activity.
- `vo2_max` — VO2 Max Calculator. Estimate VO2 max.

Health results are estimates, not medical advice.

### Image and design

- `color_convert` — Color Picker. Convert a color between HEX, RGB, HSL, HSV and CMYK.
- `contrast_ratio` — Color Contrast Checker. Check WCAG contrast between two colors.

### Pay and tax

- `salary_to_hourly` — Salary to Hourly Calculator. Convert a pay rate between pay periods.
- `sales_tax` — US Sales Tax Calculator. Add or remove US sales tax.
- `vat_gst` — GST and VAT Calculator. Add or remove GST or VAT.
- `super_projection_au` — Superannuation Calculator (Australia). Project an Australian super balance.

### Web, Discord and other tools

- `user_agent` — User Agent Parser. Parse a user agent string.
- `discord_snowflake` — Discord Snowflake Decoder. Decode the creation time in a Discord ID.
- `discord_timestamp` — Discord Timestamp Generator. Build Discord timestamp markdown.
- `discord_permissions` — Discord Permission Calculator. Convert Discord permission names to the bot permission integer.
- `random_number` — Random Number Generator. Generate random whole numbers in a chosen range.

## Registry metadata

`server.json` in this repository is the Official MCP Registry record for `link.sosa/tools`.

`glama.json` names the GitHub account that maintains this listing.
