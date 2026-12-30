# Sosa Tools API

These 103 tools are available from the REST API and the MCP server.

- REST: `https://sosa.link/api/v1/{tool}`
- Tool list: https://sosa.link/api/v1
- OpenAPI: https://sosa.link/api/openapi.json
- MCP: `https://sosa.link/mcp`
- Docs: https://sosa.link/developers

A copy of the OpenAPI file is in [`openapi.json`](openapi.json).


## Converters

- `convert_units` — [Unit Converter](https://sosa.link/unitConverter). Convert a value between units of length, mass, temperature, volume, area, speed, time or data size. Returns the converted value.
- `convert_timezone` — [Timezone Converter](https://sosa.link/timezoneConverter). Convert a date and time from one time zone to another, with daylight saving applied. Accepts IANA zones (Australia/Sydney), city names (London, New York), abbreviations (EST, PST, AEST, GMT, UTC) and offsets (UTC+5:30).
- `convert_currency` — [Currency Calculator](https://sosa.link/currencyCalculator). Convert an amount between world currencies using current exchange rates (updated hourly). Use ISO 4217 codes such as USD, EUR, GBP, AUD or JPY.

## Developer

- `hash_text` — [Hash Generator](https://sosa.link/hashGenerator). Hash text with MD5, SHA-1, SHA-256 or SHA-512 and return the hex digest. Use algorithm all to get every hash at once.
- `base64` — [Base64 Encoder / Decoder](https://sosa.link/base64). Encode text to Base64 or decode Base64 back to text. Supports the URL-safe alphabet.
- `url_encode` — [URL Encoder / Decoder](https://sosa.link/urlCodec). Percent-encode text for use in a URL, or decode a percent-encoded string.
- `generate_uuid` — [UUID Generator](https://sosa.link/uuid). Generate random version 4 UUIDs (GUIDs).

## Generators

- `generate_password` — [Password Generator](https://sosa.link/password). Generate strong random passwords from a cryptographically secure source, with a strength estimate.

## Developer

- `unix_timestamp` — [Unix Timestamp Converter](https://sosa.link/unixTimestamp). Convert a Unix timestamp to a readable date, or a date to a Unix timestamp. With no input it returns the current time.

## Converters

- `number_base` — [Binary, Decimal and Hex Converter](https://sosa.link/numberBase). Convert whole numbers of any size between binary, octal, decimal, hexadecimal and other bases from 2 to 36.

## Developer

- `format_json` — [JSON Formatter](https://sosa.link/jsonFormatter). Pretty-print, minify or validate JSON.

## Text and content

- `word_count` — [Word Counter](https://sosa.link/wordCount). Count words, characters, characters without spaces, sentences, paragraphs and lines, and estimate reading and speaking time.
- `case_convert` — [Case Converter](https://sosa.link/caseConverter). Convert text to upper, lower, title, sentence, camel, snake, kebab or pascal case. Leave case out to get every style.
- `slugify` — [Slug Generator](https://sosa.link/slugGenerator). Turn a title or phrase into a clean URL slug, with accents converted to plain letters.

## Converters

- `roman_numerals` — [Roman Numeral Converter](https://sosa.link/romanNumerals). Convert a number from 1 to 3999 to Roman numerals, or Roman numerals back to a number. The direction is detected from the input.
- `number_to_words` — [Number to Words Converter](https://sosa.link/englishNumbers). Write a number in English words, for example 1250 becomes one thousand two hundred fifty. Handles negatives, decimals and numbers up to 33 digits.
- `morse_code` — [Morse Code Translator](https://sosa.link/morseCode). Encode text to international Morse code or decode Morse code to text. Letters are separated by spaces and words by a slash.

## Calculators

- `percentage` — [Percentage Calculator](https://sosa.link/percentageCalculator). Percentage maths: x% of y, x is what percent of y, percentage change from x to y, or y increased or decreased by x%.
- `date_difference` — [Date Difference Calculator](https://sosa.link/dateDifference). Count the days, weeks, months, years and business days (Monday to Friday) between two dates.

## Money and banking

- `loan_payment` — [Loan Repayment Calculator](https://sosa.link/loanCalculator). Work out the regular repayment, total paid and total interest for a loan or mortgage with a fixed interest rate.
- `compound_interest` — [Compound Interest Calculator](https://sosa.link/compoundInterest). Grow savings with compound interest and optional regular monthly deposits. Returns the final balance, total deposits, total interest and a year-by-year table.

## Health and fitness

- `bmi` — [BMI Calculator](https://sosa.link/bodyIndex). Calculate body mass index (BMI) from weight and height, with the WHO adult category and the healthy weight range for that height.

## Image and design

- `color_convert` — [Color Picker](https://sosa.link/colorPicker). Convert a color between HEX, RGB, HSL, HSV and CMYK.
- `contrast_ratio` — [Color Contrast Checker](https://sosa.link/contrastChecker). Check the WCAG 2 contrast ratio between a text color and a background color, with AA and AAA pass results for normal and large text.

## Developer

- `ipv4_subnet` — [IPv4 Subnet Calculator](https://sosa.link/ipv4Subnet). Parse an IPv4 address and CIDR prefix and return the mask, network, broadcast, host range, host count and address type.
- `chmod` — [chmod Calculator](https://sosa.link/chmodCalculator). Convert Unix owner, group and other permissions between octal and symbolic form, and return a chmod command for the usual nine bits.
- `cron_explain` — [Crontab Checker](https://sosa.link/crontabHelper). Read a five-field cron line in plain English and list the next five run times in the chosen time zone.
- `format_yaml` — [YAML Formatter](https://sosa.link/yamlFormatter). Format YAML into a tidy layout, or validate it. Comments and document markers are dropped when formatting.
- `format_sql` — [SQL Formatter](https://sosa.link/sqlFormatter). Indent common SELECT, INSERT, UPDATE, DELETE and CREATE statements so major clauses sit on their own lines. This is a layout helper for everyday SQL.

## Money and banking

- `car_loan` — [Car Loan Calculator](https://sosa.link/carLoanCalculator). Work out car loan repayments from the car price, deposit and trade-in, with on-road costs, loan fees and an optional balloon (residual) payment. Returns the repayment per period, amount financed, total interest, total cost of the car, the balloon, the rate including fees (comparison rate or APR) and a year-by-year schedule. Works for any country and currency. The yearly rate is split evenly across repayments, as car lenders do.

## Pay and tax

- `salary_to_hourly` — [Salary to Hourly Calculator](https://sosa.link/salaryToHourly). Convert a pay rate between hourly, daily, weekly, fortnightly, monthly and yearly, using hours per week, days per week and paid weeks per year, with optional overtime and paid leave. Returns gross pay (before tax) for every period, overtime pay, and pay per hour actually worked. Works for any country and currency. Monthly pay is the yearly total divided by 12.

## Money and banking

- `retirement_plan` — [Retirement and FIRE Calculator](https://sosa.link/retirementCalculator). Project retirement savings month by month to a set retirement age, or find the earliest age you could reach FIRE (financial independence, retire early). Returns the FIRE number (yearly spending divided by the safe withdrawal rate), the age FIRE is reached, savings at retirement in future money and in today's money, the safe yearly income, whether the money lasts to the planned age or the age it runs out, the addition needed to reach FIRE, and a year-by-year table. Works for any country and currency. Returns are before tax.
- `rent_vs_buy` — [Rent vs Buy Calculator](https://sosa.link/rentVsBuy). Compare buying a home with renting and investing the difference, month by month. Returns net wealth after the chosen number of years if you buy and if you rent, which comes out ahead and by how much, the break-even year, the monthly mortgage repayment, total rent, mortgage interest, owning, buying and selling costs, and a year-by-year table. Works for any country and currency. Results are before tax.
- `inflation` — [Inflation Calculator](https://sosa.link/inflationCalculator). Adjust an amount for inflation between two years using official consumer price index data for United States (US, from 1913), United Kingdom (UK, from 1800), Australia (AU, from 1923), Canada (CA, from 1914), New Zealand (NZ, from 1926), Eurozone (EZ, from 1996) and Ireland (IE, from 1922). Returns the equivalent value, total inflation, average yearly inflation, the change in buying power, the index values used, and the data source. Full years use the yearly average index and the latest year uses the newest month or quarter published. Data as at December 2026.

## Pay and tax

- `sales_tax` — [US Sales Tax Calculator](https://sosa.link/salesTaxCalculator). Add US sales tax to a price, or work out the tax in a tax-inclusive total, for any of the 50 states or DC. Uses the state rate plus the population-weighted average local rate, your exact local rate, or your full combined rate. Returns the state, local and total tax, the price before and after tax, the rates used and the state's combined-rate rank. Rates from the Tax Foundation as of July 1, 2026.
- `vat_gst` — [GST and VAT Calculator](https://sosa.link/gstVatCalculator). Add GST or VAT to a price, or take it out of a tax-inclusive price, using current standard or reduced rates for 39 countries: the 27 EU member states, the United Kingdom, Australia, New Zealand, Canada (GST, HST, PST and QST by province), Switzerland, Norway, Singapore, India, South Africa, Japan, the United Arab Emirates and Saudi Arabia. Returns the tax, the prices before and after tax, the rate used and its label, the tax name, and every rate listed for the country. Rates as at December 2026.

## Money and banking

- `stamp_duty_au` — [Stamp Duty Calculator (Australia)](https://sosa.link/stampDutyCalculator). Work out Australian stamp duty (transfer duty) on a property purchase in NSW, VIC, QLD, WA, SA, TAS, ACT or NT. Returns the duty before concessions, the first home buyer, owner-occupier or pensioner concession saving, the foreign purchaser surcharge, the duty payable, land titles transfer and mortgage registration fees, total upfront government costs, eligibility notes, and the duty at the same price in every state. Australia only. Rates as at December 2026 for contracts from 1 July 2026.

## Pay and tax

- `super_projection_au` — [Superannuation Calculator (Australia)](https://sosa.link/superCalculator). Project an Australian superannuation balance at retirement, in future dollars and today's dollars. Applies the 12% super guarantee up to the $270,830 maximum contribution base, 15% contributions tax, Division 293 tax, the low income super tax offset (LISTO) and the government co-contribution. Returns the balance with and without salary sacrifice, the income tax and Medicare levy saved by salary sacrificing this year and the take-home pay cost, government contributions, contribution cap warnings and a year-by-year table. Australia only. Rates as at December 2026 (2026-27 income year).

## Money and banking

- `fire_plan_au` — [FIRE Calculator Australia](https://sosa.link/auFireCalculator). Australian FIRE calculator in AUD. Returns the FIRE number (yearly spending divided by the safe withdrawal rate), the earliest age work can stop, whether super is locked until preservation age, investments outside super for the bridge years, optional Age Pension from 67 using Services Australia rates from 20 September 2026, whether the money lasts to the plan-to age, and a year-by-year table. Australia only. Figures as at December 2026. Estimates for planning only, not financial advice.

## Health and fitness

- `tdee` — [TDEE Calculator](https://sosa.link/tdeeCalculator). Estimate total daily energy expenditure from age, sex, height, weight and activity. Uses the Mifflin-St Jeor equation. Results are estimates, not medical advice.
- `body_fat` — [Body Fat Calculator](https://sosa.link/bodyFatCalculator). Estimate body fat percentage with the US Navy tape method, or with Jackson-Pollock 3-site or 7-site skinfolds. Results are estimates, not medical advice.
- `ideal_weight` — [Ideal Weight Calculator](https://sosa.link/idealWeightCalculator). Compare Devine, Robinson, Miller and Hamwi ideal weights for an adult height, with the BMI 18.5 to 24.9 weight range. Results are estimates, not medical advice.
- `protein` — [Protein Calculator](https://sosa.link/proteinCalculator). Estimate daily protein from body weight and a goal: general 0.8 g/kg, active 1.2 to 1.6 g/kg, or training 1.6 to 2.2 g/kg. Optional body fat uses lean mass. Results are estimates, not medical advice.

## Developer

- `html_entities` — [HTML Entity Encoder / Decoder](https://sosa.link/htmlEntities). Escape text for HTML, or decode HTML entities back to plain text.
- `jwt_decode` — [JWT Decoder](https://sosa.link/jwtDecoder). Decode a JSON Web Token header and payload. The signature is not verified.

## Web and network

- `user_agent` — [User Agent Parser](https://sosa.link/userAgent). Parse a user agent string into browser, version, operating system and whether it looks mobile.

## Developer

- `markdown_to_html` — [Markdown Preview](https://sosa.link/markdownPreview). Convert Markdown to HTML for headings, lists, links, code, quotes and emphasis.

## Converters

- `format_xml` — [XML Formatter](https://sosa.link/xmlFormatter). Pretty-print XML and check that tags are well formed.
- `xml_to_json` — [XML to JSON](https://sosa.link/xmlToJson). Convert XML into JSON. Attributes become @keys, repeated tags become arrays, and text is kept.
- `json_to_xml` — [JSON to XML](https://sosa.link/jsonToXml). Convert JSON into XML. Nested objects become child elements, arrays repeat tags, and @keys become attributes.
- `csv_to_json` — [CSV to JSON](https://sosa.link/csvToJson). Convert CSV text into JSON. Quoted fields, escaped quotes and custom delimiters are supported.
- `json_to_csv` — [JSON to CSV](https://sosa.link/jsonToCsv). Convert JSON arrays or objects into CSV. Nested values are written as JSON text inside the cell.
- `yaml_to_json` — [YAML to JSON](https://sosa.link/yamlToJson). Convert YAML into JSON. Comments are ignored.
- `json_to_yaml` — [JSON to YAML](https://sosa.link/jsonToYaml). Convert JSON into indented YAML.
- `html_to_markdown` — [HTML to Markdown](https://sosa.link/htmlToMarkdown). Convert HTML headings, lists, links, images, tables and emphasis into Markdown. Script and style contents are skipped.

## Developer

- `meta_tags` — [Meta Tag Generator](https://sosa.link/metaTag). Build title, description, Open Graph and optional favicon tags from a site URL, title, description and keywords.

## Text and content

- `line_tools` — [Sort Lines and Remove Duplicates](https://sosa.link/lineTools). Sort, dedupe, reverse, trim, drop empty lines or number the lines of a text.
- `text_diff` — [Text Diff Checker](https://sosa.link/textDiff). Compare two texts line by line and return added, removed and unchanged lines.
- `find_replace` — [Find and Replace](https://sosa.link/findReplace). Find and replace plain text, with optional case-sensitive matching.
- `lorem_ipsum` — [Lorem Ipsum Generator](https://sosa.link/loremIpsum). Generate placeholder paragraphs, sentences or words.

## Converters

- `cooking_convert` — [Cups to ml and Cooking Converter](https://sosa.link/cookingConverter). Convert US cooking volumes among teaspoons, tablespoons, cups, fluid ounces, pints, quarts, gallons, millilitres and litres.
- `shoe_size` — [Shoe Size Converter](https://sosa.link/shoeSizeConverter). Convert adult shoe sizes among US, UK and EU charts, with an approximate foot length in centimetres.
- `paper_size` — [Paper Sizes: A4 and Letter](https://sosa.link/paperSize). Return Letter or A4 dimensions in millimetres, inches and pixels, plus printable area and the scale needed to fit the other size.
- `date_format` — [Date Format Converter](https://sosa.link/dateFormatConverter). Parse ISO, US, EU or Unix dates and rewrite them as ISO, US, EU, Unix, UTC and a custom pattern.
- `file_size` — [File Size Converter](https://sosa.link/fileSizeConverter). Convert a file size into bytes, SI units such as KB and MB, and IEC units such as KiB and MiB.

## Discord

- `discord_snowflake` — [Discord Snowflake Decoder](https://sosa.link/discordSnowflake). Decode the creation time stored in a Discord user, server, channel or message ID. This does not look up the account.
- `discord_timestamp` — [Discord Timestamp Generator](https://sosa.link/discordTimestamp). Build Discord timestamp markdown for all nine styles from a date and time.
- `discord_permissions` — [Discord Permission Calculator](https://sosa.link/discordPermissions). Turn Discord permission names into the integer used by bots and roles, or decode an integer back to permission names.

## Generators

- `password_strength` — [Password Strength Checker](https://sosa.link/passwordStrength). Score a password from length, character variety, common passwords, repeats and sequences. The password is not stored.
- `extract_proxies` — [Proxy Extractor](https://sosa.link/proxy). Extract IPv4 proxy values in ip:port form from pasted text. Only addresses with octets from 0 to 255 and ports from 1 to 65535 are kept.

## Random and fun

- `random_number` — [Random Number Generator](https://sosa.link/randomNumber). Generate one or more random whole numbers in a chosen range, optionally unique.

## Calculators

- `age` — [Age Calculator](https://sosa.link/ageCalculator). Calculate exact age in years, months and days from a birth date.
- `tip` — [Tip Calculator](https://sosa.link/tipCalculator). Work out the tip, total and amount per person for a bill.
- `gpa` — [GPA Calculator](https://sosa.link/gpaCalculator). Calculate GPA, and optionally WAM, from course grades and credits on Australian 7-point, 4-point and US 4.0 scales.

## Money and banking

- `simple_interest` — [Simple Interest Calculator](https://sosa.link/simpleInterest). Work out simple interest for days, weeks, months or years and compare it with yearly compounding.
- `savings_goal` — [Savings Goal Calculator](https://sosa.link/savingsGoal). Find the deposit needed each period to reach a savings goal, or how long a chosen deposit will take.
- `credit_card_payoff` — [Credit Card Payoff Calculator](https://sosa.link/creditCardPayoff). See how long it takes to clear a credit card with a fixed payment, minimum payments, or a target number of months.

## Health and fitness

- `bmr` — [BMR Calculator](https://sosa.link/bmrCalculator). Estimate resting calorie burn with Mifflin-St Jeor, Harris-Benedict and optional Katch-McArdle. Results are estimates, not medical advice.
- `macros` — [Macro Calculator](https://sosa.link/macroCalculator). Split a calorie target into protein, carbohydrate and fat grams. Results are estimates, not medical advice.
- `heart_rate_zones` — [Heart Rate Zone Calculator](https://sosa.link/heartRateZonesCalculator). Find training heart rate zones from age and optional resting heart rate. Results are estimates, not medical advice.
- `one_rep_max` — [One Rep Max Calculator](https://sosa.link/oneRepMaxCalculator). Estimate a one rep max from a lighter set and show training loads. Results are estimates, not medical advice.
- `sleep` — [Sleep Calculator](https://sosa.link/sleepCalculator). Suggest bedtimes or wake times based on sleep cycles. Results are estimates, not medical advice.
- `ffmi` — [FFMI Calculator](https://sosa.link/ffmiCalculator). Work out fat-free mass index from height, weight and body fat. Results are estimates, not medical advice.
- `waist_height` — [Waist to Height Ratio Calculator](https://sosa.link/waistHeightCalculator). Compare waist size with height. Results are a general guide, not medical advice.
- `waist_hip` — [Waist to Hip Ratio Calculator](https://sosa.link/waistHipCalculator). Compare waist and hip measurements with the usual adult guides. Results are a general guide, not medical advice.
- `relative_fat_mass` — [Relative Fat Mass Calculator](https://sosa.link/relativeFatMassCalculator). Estimate body fat from height and waist measurement. Results are estimates, not medical advice.
- `body_roundness` — [Body Roundness Index Calculator](https://sosa.link/bodyRoundnessCalculator). Calculate body roundness index from waist and height. Results are estimates, not medical advice.
- `water_intake` — [Water Intake Calculator](https://sosa.link/waterIntakeCalculator). Estimate daily water from body weight, exercise and climate. Results are estimates, not medical advice.
- `caffeine` — [Caffeine Calculator](https://sosa.link/caffeineCalculator). Add up caffeine from common drinks and compare it with a 400 mg adult guide, or 200 mg in pregnancy. Results are estimates, not medical advice.
- `creatine` — [Creatine Calculator](https://sosa.link/creatineCalculator). Show a daily creatine amount and an optional loading plan. Results are estimates, not medical advice.
- `calorie_deficit` — [Calorie Deficit Calculator](https://sosa.link/calorieDeficitCalculator). See the daily deficit, target calories and how many weeks a goal weight would take. Results are estimates, not medical advice.
- `calorie_target` — [Calorie Calculator](https://sosa.link/calorieCalculator). Set a daily calorie and macro target to lose, maintain or gain weight. Results are estimates, not medical advice.
- `recomposition` — [Body Recomposition Calculator](https://sosa.link/recompositionCalculator). Set calorie and protein targets for losing fat and gaining muscle together. Results are estimates, not medical advice.
- `reverse_diet` — [Reverse Diet Calculator](https://sosa.link/reverseDietCalculator). Plan a week-by-week return from diet calories to maintenance. Results are estimates, not medical advice.
- `muscle_mass` — [Muscle Mass Calculator](https://sosa.link/muscleMassCalculator). Estimate skeletal muscle mass with the Lee limb equation or the Heymsfield waist equation. Results are estimates, not medical advice.
- `body_shape` — [Body Shape Index Calculator](https://sosa.link/bodyShapeCalculator). Calculate a body shape index from waist, height and weight. Results are estimates, not medical advice.
- `visceral_fat` — [Visceral Fat Calculator](https://sosa.link/visceralFatCalculator). Estimate visceral fat area from waist, thigh, age and, for women, BMI. Results are estimates, not medical advice.
- `alcohol_calories` — [Alcohol Calorie Calculator](https://sosa.link/alcoholCalorieCalculator). Count the calories in beer, wine or spirits from volume and alcohol strength. Results are estimates, not medical advice.
- `portion` — [Food Portion Calculator](https://sosa.link/portionCalculator). Work out a food portion for a calorie target, or the calories in a weighed portion.
- `fasting` — [Fasting Window Calculator](https://sosa.link/fastingCalculator). Show eating and fasting times for common intermittent fasting patterns.
- `vitamins` — [Vitamin and Mineral Calculator](https://sosa.link/vitaminCalculator). Look up daily vitamin and mineral reference intakes by age and sex. Results are reference values, not medical advice.
- `calories_burned` — [Calories Burned Calculator](https://sosa.link/caloriesBurnedCalculator). Estimate calories burned for walking, running, sport and other activities. Results are estimates, not medical advice.
- `vo2_max` — [VO2 Max Calculator](https://sosa.link/vo2MaxCalculator). Estimate VO2 max from a Cooper run, Rockport walk, Uth heart-rate ratio, 1.5-mile run, Queens College step test or race-time VDOT. Results are estimates, not medical advice.
