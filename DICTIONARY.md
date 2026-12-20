# Fee Schedules 2027 source dictionary

Rates are payment schedules, not observed utilization or spending, and do not establish individual coverage. Quarter and revision context matters; never sum different schedules, modifiers, geographic rates or quarters. Wide CSV state columns preserve rural/nonrural and source distinctions. TXT, XLSX and PRN alternatives are retained in source ZIPs but are not counted as additional tables. Headers are trimmed and empty/duplicate header positions receive explicit names; original headers and every source record, preamble, note and blank row are preserved in provenance and _source_rows. Third-party HCPCS/CPT descriptions and notices remain subject to their source terms.

All product columns are VARCHAR; source_row preserves original CSV record position. Technical _source_rows stores the exact parsed record as a JSON array, including non-table notes. Source ZIPs retain original bytes and companion documents.

## fees_dme27_a_cb7261731f1e_1

Source member: Former CBA Fee Schedule File - JAN2027.csv

Original header: ["HCPCS", "Mod", "Mod2", "Mod3", "CATG", "Aiken County, SC", "Akron, OH", "Albany, NY", "Albuquerque, NM", "Allentown, PA", "Arlington, VA", "Asheville, NC", "Atlanta, GA", "Augusta County, GA", "Aurora, IL", "Austin, TX", "Bakersfield, CA", "Baltimore, MD", "Baton Rouge, LA", "Beaumont, TX", "Birmingham, AL", "Boise City, ID", "Boston, MA", "Bridgeport, CT", "Bristol County, MA", "Bronx, NY", "Buffalo, NY", "Calvert County, MD", "Camden, NJ", "Cape Coral, FL", "Catoosa County, GA", "Charleston, SC", "Charlotte, NC", "Chattanooga, TN", "Chester County, SC", "Chicago, IL", "Cincinnati, OH", "Cleveland, OH", "Colorado Springs, CO", "Columbia, SC", "Columbus, OH", "Council Bluffs, IA", "Covington, KY", "Dallas, TX", "Dayton, OH", "Dearborn County, IN", "Deltona, FL", "Denver, CO", "Detroit, MI", "East St. Louis, IL", "El Paso, TX", "Elizabeth, NJ", "Flint, MI", "Fresno, CA", "Gary, IN", "Grand Rapids, MI", "Greensboro, NC", "Greenville, SC", "Hartford, CT", "Honolulu, HI", "Houston, TX", "Huntington, WV", "Indianapolis, IN", "Jackson, MS", "Jacksonville, FL", "Jeffersonville, IN", "Jersey City, NJ", "Kansas City, MO", "Kansas City, KS", "Kenosha County, WI", "Knoxville, TN", "Lake County, IL", "Lakeland, FL", "Las Vegas, NV", "Little Rock, AR", "Los Angeles County, CA", "Louisville County, KY", "McAllen, TX", "Memphis, TN", "Mercer County, PA", "Miami, FL", "Milwaukee, WI", "Minneapolis, MN", "Nashville, TN", "Nassau County, NY", "New Haven, CT", "New Orleans, LA", "North Port, FL", "Ocala, FL", "Oklahoma City, OK", "Omaha, NE", "Orange County, CA", "Orlando, FL", "Oxnard, CA", "Palm Bay, FL", "Philadelphia, PA", "Phoenix, AZ", "Pierce County, WI", "Pittsburgh, PA", "Port Chester, NY", "Portland, OR", "Poughkeepsie, NY", "Providence, RI", "Raleigh, NC", "Richmond, VA", "Riverside, CA", "Rochester, NY", "Rockingham County, NH", "Sacramento, CA", "Salt Lake City, UT", "San Antonio, TX", "San Diego, CA", "San Francisco, CA", "San Jose, CA", "Scranton, PA", "Seattle, WA", "Silver Spring, MD", "South Haven, MS", "Springfield, MA", "St. Louis, MO", "Stockton, CA", "Suffolk County, NY", "Syracuse, NY", "Tampa, FL", "Toledo, OH", "Tucson, AZ", "Tulsa, OK", "Vancouver, WA", "Virginia Beach, VA", "Visalia, CA", "Washington, DC", "Wichita, KS", "Wilmington, DE", "Worcester, MA", "Youngstown, OH", "Description"]

Storage columns: ["HCPCS", "Mod", "Mod2", "Mod3", "CATG", "Aiken County, SC", "Akron, OH", "Albany, NY", "Albuquerque, NM", "Allentown, PA", "Arlington, VA", "Asheville, NC", "Atlanta, GA", "Augusta County, GA", "Aurora, IL", "Austin, TX", "Bakersfield, CA", "Baltimore, MD", "Baton Rouge, LA", "Beaumont, TX", "Birmingham, AL", "Boise City, ID", "Boston, MA", "Bridgeport, CT", "Bristol County, MA", "Bronx, NY", "Buffalo, NY", "Calvert County, MD", "Camden, NJ", "Cape Coral, FL", "Catoosa County, GA", "Charleston, SC", "Charlotte, NC", "Chattanooga, TN", "Chester County, SC", "Chicago, IL", "Cincinnati, OH", "Cleveland, OH", "Colorado Springs, CO", "Columbia, SC", "Columbus, OH", "Council Bluffs, IA", "Covington, KY", "Dallas, TX", "Dayton, OH", "Dearborn County, IN", "Deltona, FL", "Denver, CO", "Detroit, MI", "East St. Louis, IL", "El Paso, TX", "Elizabeth, NJ", "Flint, MI", "Fresno, CA", "Gary, IN", "Grand Rapids, MI", "Greensboro, NC", "Greenville, SC", "Hartford, CT", "Honolulu, HI", "Houston, TX", "Huntington, WV", "Indianapolis, IN", "Jackson, MS", "Jacksonville, FL", "Jeffersonville, IN", "Jersey City, NJ", "Kansas City, MO", "Kansas City, KS", "Kenosha County, WI", "Knoxville, TN", "Lake County, IL", "Lakeland, FL", "Las Vegas, NV", "Little Rock, AR", "Los Angeles County, CA", "Louisville County, KY", "McAllen, TX", "Memphis, TN", "Mercer County, PA", "Miami, FL", "Milwaukee, WI", "Minneapolis, MN", "Nashville, TN", "Nassau County, NY", "New Haven, CT", "New Orleans, LA", "North Port, FL", "Ocala, FL", "Oklahoma City, OK", "Omaha, NE", "Orange County, CA", "Orlando, FL", "Oxnard, CA", "Palm Bay, FL", "Philadelphia, PA", "Phoenix, AZ", "Pierce County, WI", "Pittsburgh, PA", "Port Chester, NY", "Portland, OR", "Poughkeepsie, NY", "Providence, RI", "Raleigh, NC", "Richmond, VA", "Riverside, CA", "Rochester, NY", "Rockingham County, NH", "Sacramento, CA", "Salt Lake City, UT", "San Antonio, TX", "San Diego, CA", "San Francisco, CA", "San Jose, CA", "Scranton, PA", "Seattle, WA", "Silver Spring, MD", "South Haven, MS", "Springfield, MA", "St. Louis, MO", "Stockton, CA", "Suffolk County, NY", "Syracuse, NY", "Tampa, FL", "Toledo, OH", "Tucson, AZ", "Tulsa, OK", "Vancouver, WA", "Virginia Beach, VA", "Visalia, CA", "Washington, DC", "Wichita, KS", "Wilmington, DE", "Worcester, MA", "Youngstown, OH", "Description"]

Rows: 617

## fees_dme27_a_cb7261731f1e_2

Source member: Former CBA National Mail-Order DTS Fee Schedule - JAN2027.csv

Original header: ["HCPCS", "Mod", "Mod2", "Mod3", "CATG", "National Mail-Order", "Description"]

Storage columns: ["HCPCS", "Mod", "Mod2", "Mod3", "CATG", "National Mail-Order", "Description"]

Rows: 8

## fees_dme27_a_cb7261731f1e_3

Source member: Former CBA ZIP Code File - JAN2027.csv

Original header: ["CBA State", "CBA ZIP Code", "CBA Name Short", "CBA Name", "Year/Qtr"]

Storage columns: ["CBA State", "CBA ZIP Code", "CBA Name Short", "CBA Name", "Year/Qtr"]

Rows: 16124

## fees_dme27_a_cb7261731f1e_4

Source member: DME Rural Zip Code Quarter 1 2027.csv

Original header: ["STATE", "DMEPOS RURAL ZIP CODE", "YEAR/QTR"]

Storage columns: ["STATE", "DMEPOS RURAL ZIP CODE", "YEAR/QTR"]

Rows: 15907

## fees_dme27_a_cb7261731f1e_5

Source member: DMEPEN27_JAN.csv

Original header: ["HCPCS", "Mod", "Mod2", "AL (NR)", "AL (R)", "AR (NR)", "AR (R)", "AZ (NR)", "AZ (R)", "CA (NR)", "CA (R)", "CO (NR)", "CO (R)", "CT (NR)", "CT (R)", "DC (NR)", "DC (R)", "DE (NR)", "DE (R)", "FL (NR)", "FL (R)", "GA (NR)", "GA (R)", "IA (NR)", "IA (R)", "ID (NR)", "ID (R)", "IL (NR)", "IL (R)", "IN (NR)", "IN (R)", "KS (NR)", "KS (R)", "KY (NR)", "KY (R)", "LA (NR)", "LA (R)", "MA (NR)", "MA (R)", "MD (NR)", "MD (R)", "ME (NR)", "ME (R)", "MI (NR)", "MI (R)", "MN (NR)", "MN (R)", "MO (NR)", "MO (R)", "MS (NR)", "MS (R)", "MT (NR)", "MT (R)", "NC (NR)", "NC (R)", "ND (NR)", "ND (R)", "NE (NR)", "NE (R)", "NH (NR)", "NH (R)", "NJ (NR)", "NJ (R)", "NM (NR)", "NM (R)", "NV (NR)", "NV (R)", "NY (NR)", "NY (R)", "OH (NR)", "OH (R)", "OK (NR)", "OK (R)", "OR (NR)", "OR (R)", "PA (NR)", "PA (R)", "RI (NR)", "RI (R)", "SC (NR)", "SC (R)", "SD (NR)", "SD (R)", "TN (NR)", "TN (R)", "TX (NR)", "TX (R)", "UT (NR)", "UT (R)", "VA (NR)", "VA (R)", "VT (NR)", "VT (R)", "WA (NR)", "WA (R)", "WI (NR)", "WI (R)", "WV (NR)", "WV (R)", "WY (NR)", "WY (R)", "AK (NR)", "AK (R)", "HI (NR)", "HI (R)", "PR (NR)", "PR (R)", "VI (NR)", "VI (R)", "Description"]

Storage columns: ["HCPCS", "Mod", "Mod2", "AL (NR)", "AL (R)", "AR (NR)", "AR (R)", "AZ (NR)", "AZ (R)", "CA (NR)", "CA (R)", "CO (NR)", "CO (R)", "CT (NR)", "CT (R)", "DC (NR)", "DC (R)", "DE (NR)", "DE (R)", "FL (NR)", "FL (R)", "GA (NR)", "GA (R)", "IA (NR)", "IA (R)", "ID (NR)", "ID (R)", "IL (NR)", "IL (R)", "IN (NR)", "IN (R)", "KS (NR)", "KS (R)", "KY (NR)", "KY (R)", "LA (NR)", "LA (R)", "MA (NR)", "MA (R)", "MD (NR)", "MD (R)", "ME (NR)", "ME (R)", "MI (NR)", "MI (R)", "MN (NR)", "MN (R)", "MO (NR)", "MO (R)", "MS (NR)", "MS (R)", "MT (NR)", "MT (R)", "NC (NR)", "NC (R)", "ND (NR)", "ND (R)", "NE (NR)", "NE (R)", "NH (NR)", "NH (R)", "NJ (NR)", "NJ (R)", "NM (NR)", "NM (R)", "NV (NR)", "NV (R)", "NY (NR)", "NY (R)", "OH (NR)", "OH (R)", "OK (NR)", "OK (R)", "OR (NR)", "OR (R)", "PA (NR)", "PA (R)", "RI (NR)", "RI (R)", "SC (NR)", "SC (R)", "SD (NR)", "SD (R)", "TN (NR)", "TN (R)", "TX (NR)", "TX (R)", "UT (NR)", "UT (R)", "VA (NR)", "VA (R)", "VT (NR)", "VT (R)", "WA (NR)", "WA (R)", "WI (NR)", "WI (R)", "WV (NR)", "WV (R)", "WY (NR)", "WY (R)", "AK (NR)", "AK (R)", "HI (NR)", "HI (R)", "PR (NR)", "PR (R)", "VI (NR)", "VI (R)", "Description"]

Rows: 50

## fees_dme27_a_cb7261731f1e_6

Source member: DMEPOS27_JAN.csv

Original header: ["HCPCS", "Mod", "Mod2", "JURIS", "CATG", "Ceiling", "Floor", "AL (NR)", "AL (R)", "AR (NR)", "AR (R)", "AZ (NR)", "AZ (R)", "CA (NR)", "CA (R)", "CO (NR)", "CO (R)", "CT (NR)", "CT (R)", "DC (NR)", "DC (R)", "DE (NR)", "DE (R)", "FL (NR)", "FL (R)", "GA (NR)", "GA (R)", "IA (NR)", "IA (R)", "ID (NR)", "ID (R)", "IL (NR)", "IL (R)", "IN (NR)", "IN (R)", "KS (NR)", "KS (R)", "KY (NR)", "KY (R)", "LA (NR)", "LA (R)", "MA (NR)", "MA (R)", "MD (NR)", "MD (R)", "ME (NR)", "ME (R)", "MI (NR)", "MI (R)", "MN (NR)", "MN (R)", "MO (NR)", "MO (R)", "MS (NR)", "MS (R)", "MT (NR)", "MT (R)", "NC (NR)", "NC (R)", "ND (NR)", "ND (R)", "NE (NR)", "NE (R)", "NH (NR)", "NH (R)", "NJ (NR)", "NJ (R)", "NM (NR)", "NM (R)", "NV (NR)", "NV (R)", "NY (NR)", "NY (R)", "OH (NR)", "OH (R)", "OK (NR)", "OK (R)", "OR (NR)", "OR (R)", "PA (NR)", "PA (R)", "RI (NR)", "RI (R)", "SC (NR)", "SC (R)", "SD (NR)", "SD (R)", "TN (NR)", "TN (R)", "TX (NR)", "TX (R)", "UT (NR)", "UT (R)", "VA (NR)", "VA (R)", "VT (NR)", "VT (R)", "WA (NR)", "WA (R)", "WI (NR)", "WI (R)", "WV (NR)", "WV (R)", "WY (NR)", "WY (R)", "AK (NR)", "AK (R)", "HI (NR)", "HI (R)", "PR (NR)", "PR (R)", "VI (NR)", "VI (R)", "Description"]

Storage columns: ["HCPCS", "Mod", "Mod2", "JURIS", "CATG", "Ceiling", "Floor", "AL (NR)", "AL (R)", "AR (NR)", "AR (R)", "AZ (NR)", "AZ (R)", "CA (NR)", "CA (R)", "CO (NR)", "CO (R)", "CT (NR)", "CT (R)", "DC (NR)", "DC (R)", "DE (NR)", "DE (R)", "FL (NR)", "FL (R)", "GA (NR)", "GA (R)", "IA (NR)", "IA (R)", "ID (NR)", "ID (R)", "IL (NR)", "IL (R)", "IN (NR)", "IN (R)", "KS (NR)", "KS (R)", "KY (NR)", "KY (R)", "LA (NR)", "LA (R)", "MA (NR)", "MA (R)", "MD (NR)", "MD (R)", "ME (NR)", "ME (R)", "MI (NR)", "MI (R)", "MN (NR)", "MN (R)", "MO (NR)", "MO (R)", "MS (NR)", "MS (R)", "MT (NR)", "MT (R)", "NC (NR)", "NC (R)", "ND (NR)", "ND (R)", "NE (NR)", "NE (R)", "NH (NR)", "NH (R)", "NJ (NR)", "NJ (R)", "NM (NR)", "NM (R)", "NV (NR)", "NV (R)", "NY (NR)", "NY (R)", "OH (NR)", "OH (R)", "OK (NR)", "OK (R)", "OR (NR)", "OR (R)", "PA (NR)", "PA (R)", "RI (NR)", "RI (R)", "SC (NR)", "SC (R)", "SD (NR)", "SD (R)", "TN (NR)", "TN (R)", "TX (NR)", "TX (R)", "UT (NR)", "UT (R)", "VA (NR)", "VA (R)", "VT (NR)", "VT (R)", "WA (NR)", "WA (R)", "WI (NR)", "WI (R)", "WV (NR)", "WV (R)", "WY (NR)", "WY (R)", "AK (NR)", "AK (R)", "HI (NR)", "HI (R)", "PR (NR)", "PR (R)", "VI (NR)", "VI (R)", "Description"]

Rows: 3538
