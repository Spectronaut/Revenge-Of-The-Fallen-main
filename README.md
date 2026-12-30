Revenge Of The Fallen

Python 3.9

2D Runner style pygame game. 

Jump = Space Bar
Left = Left Arrow
Right = Right Arrow


# The Payload's Court: endpoint comparison tool plan

Dec 30, 2026

The Payload's Court is a small .NET 10 console tool. It sends the same GET request to the master branch and the feature branch, both reading the dev database, and reports every field that differs. It exists so that refactoring never changes a payload unnoticed.

In this plan, a record is one item of the main thing the app works with, and `recordId` is its ID.

## How the court works

Both copies of the app read the same dev rows, so a difference between them comes from the code, not from data drift.

| Role | What it is | What it does |
| --- | --- | --- |
| The parties | Master (before) and the feature branch (after) | Run side by side on two ports against the dev database |
| Discovery | The record picker | Compares record fingerprints from prod and dev, and keeps the records that match |
| The docket | One JSON file | Lists every case to run: ten records crossed with every endpoint, with the IDs filled in |
| The bailiff | The HTTP caller | Calls both ports at the same moment for each case, and times them |
| The judge | The JSON comparison | Compares raw bytes first, then the JSON, and lists each field that differs |
| The verdict | Console summary and an HTML report, the Payload's Verdict | Counts each result and shows the details of every failure |

## Who does what

Two agents are enough, and their prompts are in phases 2 and 3.

| Who | Job | Give it | Get back |
| --- | --- | --- | --- |
| You | Phase 1, defining the record categories, and running the query in dev and prod | Nothing | The notes file, `prod.csv` and `dev.csv` |
| Database agent | The record query, one prompt | Table names, key fields, category rules and the IDs the endpoints use | Two read-only scripts, one for dev and one for prod |
| Coding agent | The tool, five prompts in order | The notes file, the sample `endpoints.json` and the sample `sites.json` | `PayloadsCourt` |

## Phase 1: get both copies running by hand

Phase 1 is done when one record returns a response from the same GET on both ports. Save every command that works in a notes file, because the coding agent will copy them in phase 3.

**Check first: is the app .NET Framework or modern .NET?** Open the API project's `.csproj` and find the target framework. The steps below assume Framework (`v4.x` or `net4x`). `ASPNETCORE_ENVIRONMENT` is normally read by ASP.NET Core apps, so the app may be modern .NET (`net6.0`, `net8.0` or similar, or `netcoreapp`). In that case, replace NuGet restore, MSBuild and IIS Express with one command per copy:

```powershell
dotnet run --project C:\court\before\MyApp --no-launch-profile --urls http://localhost:5001
dotnet run --project C:\court\after\MyApp --no-launch-profile --urls http://localhost:5002
```

The flag and connection strings would then usually be in `appsettings.Development.json` instead of `web.config`.

1. Create one parent folder. Put the feature branch in one subfolder and master in another. A second clone works, and so does `git worktree`, which checks out two branches from one repo.
2. Restore NuGet packages and build both copies with MSBuild.
3. Point every database connection in both copies at dev, because the cloud database is not reachable locally and causes errors. Mocked values are fine for the other settings. Check that the new stored procedures are deployed there next to the originals.
4. Set the feature flag in each `web.config`. A missing flag means the new path, so the master copy must carry the same flag value as production.
5. Set the environment variable that picks the config, then start both under IIS Express on different ports, such as 5001 and 5002.
6. Open both Swaggers, call the same GET with the same record, and compare the two responses by eye.

Starting point for the notes file, with placeholder paths:

```powershell
# From inside the existing repo, which has the feature branch checked out
git worktree add ..\before master

# Repeat for each copy
nuget restore MyApp.sln
msbuild MyApp.sln /p:Configuration=Debug

# One terminal per copy. Set the variable in each terminal first;
# it applies to that terminal only, not the whole machine
$env:ASPNETCORE_ENVIRONMENT = "Development"
$env:DOTNET_ENVIRONMENT = "Development"
& "C:\Program Files\IIS Express\iisexpress.exe" /path:C:\court\before\MyApp /port:5001
& "C:\Program Files\IIS Express\iisexpress.exe" /path:C:\court\after\MyApp /port:5002
```

If Windows login fails when started this way, use the site settings Visual Studio already made: `/config:<solution>\.vs\<name>\config\applicationhost.config /site:<site name>`. IIS Express has Windows authentication off by default, and Visual Studio's file may have it switched on.

## Phase 2: pick the records

The query returns 100 records, and the tool puts 10 of them on the docket, spread across categories you define.

1. Define the categories, such as the record states that matter to the app. They live only in the SQL, so the tool never needs to understand them.
2. Ask the database agent for the two scripts, using the prompt below.
3. Run script A in dev and save `dev.csv`. It chooses the 100 records.
4. Paste those record IDs into script B, run it in prod, and save `prod.csv`. Letting prod choose its own 100 could return different records, and little would match.

Prompt for the database agent:

```text
Write two read-only SQL scripts that return the same columns, one row per record.
A record here means one row of: [name the main table].

Script A chooses the records: 100 records that were active recently, replicated
recently, and not changed since, spread as evenly as possible across the
categories below, so rare categories are included.
Script B returns the same columns for a list of record IDs that I paste in at
the top. Apart from how records are chosen, the two must be identical.

Columns, in this order:
1. recordId
2. category, from a CASE expression: [list the categories and their rules]
3. The related IDs our endpoints use as keys: [list them]
4. About ten key fields: [list them]
5. A count of child rows for each related table: [list them]
6. For each table we use as a data source, a column named has_<table>: 1 if
   this record has a row, else 0

Format dates and decimals explicitly, and show nulls as the text NULL, so
results from two servers can be compared as plain text. Order by recordId.
Do not write, create or change anything.
```

The source-table columns catch records that have no row in a table the new code reads from.

Leave out fields whose values are generated differently in each environment, at least at first, because they could reject almost every record. The before and after comparison is not affected, because both sides use dev.

The CSVs may hold real data. Keep them out of source control, and check company policy before giving them to a coding agent. The agent only needs the column names.

## Rules of the court

These rules are settled, and the phase 3 prompts repeat them in full.

### The docket

- A record is admissible only if every column matches exactly between `prod.csv` and `dev.csv`. The report lists rejected records and the columns that drifted.
- Ten admissible records are chosen across the categories, rarest first. A category with one admissible record still gets it.
- The choice uses a fixed seed, so the same CSVs always give the same ten. Changing the seed gives a fresh ten.
- The finished docket is saved before any call is made, so it can be checked and rerun.

**Read the source gaps every time.** A record with a row in dev but none in prod is rejected from the docket, so the judge never sees it. Tables can be loaded differently in each environment, and testing in dev alone will not show it. A gap in a table the new code reads from is a reason to stop and check, even if every case is acquitted.

### The bailiff

- It calls before and after at the same moment for each case, signed in as the current Windows user.
- It keeps the raw bytes and does not follow redirects.
- It makes one throwaway call per endpoint to each side before timing anything.
- A case is slow when after takes at least twice as long as before and at least 500 ms longer. It is then rerun three times on its own, and the middle times decide.

### The judge

Strict by default: anything that is not explicitly a warning is guilty.

| Verdict | When | Fails the run |
| --- | --- | --- |
| Acquitted | The bodies are identical, byte for byte | No |
| Technicality | Same data, different formatting: spacing, key order or character escaping | No, warning |
| Date warning | The only data differences are dates, and both sides have a real date | No, warning |
| Guilty | Any other difference, including those listed below | Yes |
| Mistrial | Both sides returned the same error or redirect status | Yes |
| Dismissed | The record has no value for a key the endpoint needs | No, listed |

Always guilty:

- The status codes or content types differ.
- A value is null, empty or missing on one side only, dates included. .NET's default date, `0001-01-01`, counts as empty.
- A number is written differently, such as `10` and `10.0`.
- A type changed, such as `5` and `"5"`.
- An array has the same items in a different order.

Slow is a separate warning, so a case can be acquitted and slow. The first version has no ignore list and no overrides, because those could hide a real bug.

## Phase 3: build the tool with the coding agent

The tool is a normal .NET 10 console project, not a web app. Send five asks in order, and check each one before sending the next. Start with a few endpoints, including one that is known to differ, and add the rest once the results make sense.

Two files are written by hand. `endpoints.json` lists the endpoints, and its placeholders must match the CSV column names:

```json
{
  "seed": 1,
  "recordCount": 10,
  "endpoints": [
    { "name": "Get record", "path": "/api/records/{recordId}" },
    { "name": "Get contact", "path": "/api/contacts/{contactId}" }
  ]
}
```

`sites.json` describes the two copies of the app. This sample uses IIS Express; for modern .NET, `exe` is `dotnet` and `arguments` is the `dotnet run` line from phase 1:

```json
{
  "before": {
    "url": "http://localhost:5001",
    "exe": "C:\\Program Files\\IIS Express\\iisexpress.exe",
    "arguments": "/path:C:\\court\\before\\MyApp /port:5001",
    "environment": {
      "ASPNETCORE_ENVIRONMENT": "Development",
      "DOTNET_ENVIRONMENT": "Development"
    }
  },
  "after": {
    "url": "http://localhost:5002",
    "exe": "C:\\Program Files\\IIS Express\\iisexpress.exe",
    "arguments": "/path:C:\\court\\after\\MyApp /port:5002",
    "environment": {
      "ASPNETCORE_ENVIRONMENT": "Development",
      "DOTNET_ENVIRONMENT": "Development"
    }
  }
}
```

### Ask 1: the docket

```text
Create a .NET 10 C# console project called PayloadsCourt, in its own folder and
separate from the application's solution. Program.cs uses top-level
statements and only reads the command and calls the other classes in order.
Give each role its own class and file, added as I ask for it: Docket, Bailiff,
Judge, Verdict (the reports) and Courthouse (starts and stops the sites). Use
C# record types for the data passed between them, such as a case, a response and a
ruling. The Judge must not make HTTP calls or read files, so it can be reused
in unit tests later.
Build only what I describe, and ask me if anything is unclear.

Add a "docket" command that reads prod.csv, dev.csv and endpoints.json (sample
attached) and writes docket.json. It makes no HTTP calls.

1. Parse the CSVs properly, including quoted fields. Stop with an error if the
   two headers differ or a recordId appears twice in one file.
2. Match rows by recordId. A record is admissible only if every column is identical
   as text. List each rejected record with the columns that differ, or the file
   it is missing from. Then print a "Source gaps" section: for each column
   whose name starts with has_, count the records where prod and dev disagree,
   in each direction, and list their recordIds.
3. Choose recordCount admissible records, spread across the values in the category
   column. Go round the categories, fewest admissible records first, taking one
   record from each until there are enough. Within a category, order the records
   by a SHA-256 hash of the seed plus recordId, so the same input always gives
   the same choice. List any category that got no record. If there are too few
   records, use them all and say so.
4. Cross every endpoint with every chosen record. Fill each {placeholder} from
   the CSV column of that name, URL-encoded. If the value is empty or the text
   NULL, mark the case Dismissed with the reason. If no such column exists,
   stop with an error.
5. Write every case to docket.json: endpoint name, recordId, category, final
   path, and Dismissed reason if any. Print a summary.
```

**Check:** run it twice and confirm `docket.json` is the same both times. Read through the ten records.

### Ask 2: the bailiff

```text
Add a "run" command to PayloadsCourt that reads docket.json and sites.json
(sample attached) and calls both sites. For now both sites are already running.

- Send only GET requests. Never send any other method.
- Use an HttpClient whose handler has UseDefaultCredentials = true and
  AllowAutoRedirect = false. Leave automatic decompression off.
- Before timing anything, make one throwaway call per endpoint to each site.
- For each case, start the before and after requests at the same time and wait
  for both. Run at most 4 cases in parallel. Use a 100 second timeout.
- Keep the status code, Content-Type header, body as raw bytes, and duration.
  Do not convert or tidy the body.
- Save both bodies unchanged to responses/<case>/before.json and after.json.
- If a request times out or cannot connect, record that error for that side
  and carry on with the other cases.
- After all cases finish, find the slow ones: after took at least 2 times as
  long as before AND at least 500 ms longer. Rerun each of those 3 times, one
  case at a time with nothing else running. If the median times still meet
  both conditions, mark the case Slow and record both medians.

For now, print each case with both status codes, both durations and Slow.
```

**Check:** compare one saved response with what Swagger shows for the same record.

### Ask 3: the judge

```text
Add the judge to PayloadsCourt. Be strict: any difference that is not
explicitly a warning below is Guilty. There is no ignore list and no override
option.

Judge each case in this order, and stop at the first rule that applies:
1. Only one side timed out or failed to connect: Guilty. Both did: Mistrial.
2. The status codes differ: Guilty.
3. The status is the same but not 2xx: Mistrial.
4. The Content-Type headers differ: Guilty.
5. The body bytes are identical: Acquitted.
6. Either body is not valid JSON: Guilty.
7. Compare the two JSON trees and collect every difference:
   - No differences: Technicality.
   - Every difference is "date changed": Date warning.
   - Anything else: Guilty.

How to compare the trees:
- Do NOT use JsonNode.DeepEquals, because it treats 10 and 10.0 as equal. Walk
  the trees with JsonDocument and JsonElement.
- Objects: match properties by exact, case-sensitive name. Property order does
  not matter. A property on one side only is "missing" or "extra". A missing
  property and a null property are different.
- Null on one side only: "null on one side".
- Different JSON types: "type changed".
- Numbers: compare GetRawText() exactly, so 10, 10.0 and 10.00 all differ.
- Strings: compare the decoded values exactly. If they differ and BOTH are
  dates, it is "date changed". Otherwise it is "value changed".
- A string is a date only if it matches an ISO 8601 date or date-time, or the
  older .NET form /Date(1234567890000)/. Do not use DateTime.TryParse to
  decide. A date of 0001-01-01 counts as empty, so if only one side has it,
  report "null on one side".
- Arrays: order matters. If both sides hold the same items in a different
  order, report one "order changed". If the lengths differ, report "length
  changed" with both counts, then the items with no match on the other side.
  Otherwise compare item by item.

The report:
- Print the total for each verdict, plus the number of Slow cases.
- Then print each Guilty, Mistrial, Date warning, Technicality and Slow case,
  in that order: endpoint, recordId, category, both URLs, and the paths of the
  saved responses.
- Under each, print one line per difference: field path (such as
  contacts[2].middleName), kind, before value, after value. Print at most 20,
  then the total count.
- List Dismissed cases with their reasons.
- Write everything, with no 20 limit, to report.json.
- Exit with code 1 if any case is Guilty or Mistrial, otherwise 0.

Also add a "selftest" command that judges these pairs without any HTTP calls,
and prints pass or fail for each. Unless stated, both have status 200 and the
same Content-Type.

   before                          after                           expected
1  {"a":1,"b":2}                   {"a":1,"b":2}                   Acquitted
2  {"a":1,"b":2}                   { "b": 2, "a": 1 }              Technicality
3  {"a":10}                        {"a":10.0}                      Guilty
4  {"a":5}                         {"a":"5"}                       Guilty
5  {"a":null}                      {}                              Guilty
6  {"a":"abc"}                     {"a":null}                      Guilty
7  {"d":"2026-01-01T00:00:00"}     {"d":"2026-01-02T00:00:00"}     Date warning
8  {"d":"2026-01-01T00:00:00"}     {"d":null}                      Guilty
9  {"d":"2026-01-01T00:00:00"}     {"d":"0001-01-01T00:00:00"}     Guilty
10 {"d":"2026-01-01","a":1}        {"d":"2026-01-02","a":2}        Guilty
11 [1,2,3]                         [3,2,1]                         Guilty
12 [1,2,3]                         [1,2]                           Guilty
13 {"a":"x"}                       {"a":"x "}                      Guilty
14 {"a":1} status 200              {"a":1} status 500              Guilty
15 {"a":1} status 500              {"a":1} status 500              Mistrial
```

**Check:** all 15 self-tests pass. Then change one field on purpose in the feature branch, and confirm the judge finds it.

### Ask 4: opening court

```text
Add a --launch option to the "run" command. The attached notes file has the
exact commands that build and start both copies of the app on my machine. Use
those commands as they are.

1. Read sites.json. Warn if the environment variables differ between the sites.
   Stop with a clear message if either port is already in use.
2. Build both copies with the commands from the notes file. If a build fails,
   show its output and stop.
3. Start each site from its exe and arguments, using ProcessStartInfo with
   UseShellExecute = false. Add that site's variables to
   ProcessStartInfo.Environment. Never set user-level or machine-level
   variables. Print each site's variable names and values.
4. Wait until each site gives any HTTP response, for up to 2 minutes. If one
   does not, show its output and stop.
5. Run the docket, then stop both sites and any child processes. Do this even
   if a case fails, an error is thrown or I press Ctrl+C.
```

**Check:** `dotnet run -- run --launch` completes, and neither site is still running afterwards.

### Ask 5: the Payload's Verdict

```text
At the end of every "run", also write verdict.html, titled "The Payload's
Verdict", and print its path.

- One self-contained file: no external scripts, styles, fonts or images.
- At the top: the overall ruling, the total for each verdict, the number of
  Slow cases, and the date and time. The ruling is GUILTY if any case is Guilty,
  MISTRIAL if there are none but any case is a Mistrial, otherwise ACQUITTED,
  with the number of warnings beside it.
- Then the cases in the same order as the console report. Each one opens to
  show its differences, with before and after side by side.
- HTML-encode every value that comes from a response.
- Use the same results as report.json. Do not judge anything again.

Add a little courtroom theatre to the console:
- When "run" starts, print "All rise. The Payload's Court is now in session."
- If the ruling is GUILTY, play two short gavel knocks with Console.Beep.
- When it ends, print "Court is adjourned."
- A --quiet option turns off the lines and the sound. The theatre must never
  change a verdict or the exit code, and a sound error must be ignored.
```

**Check:** the totals in `verdict.html` match the console. The report holds real payload values, so treat it like the CSVs when sharing it.

If time runs short, skip asks 4 and 5, and start both copies by hand.

## First case: prove it catches a known difference

The tool earns trust by catching a difference you already know about. If it acquits that case, fix the tool before relying on it.

1. Choose an endpoint where the original path and the new path are known to return different payloads. Run the same branch in both copies, with the flag set to the original path in the before copy and to the new path in the after copy.
2. Run this before correcting the difference. The stored procedures in dev must still be the versions that cause it.
3. Add that endpoint and a record that triggers the difference to the docket by hand. If the trigger is a missing row in a source table, first check that the row is also missing in dev. Otherwise the tool will wrongly acquit.
4. Run the court. The expected verdict is Guilty, naming the field that differs. After the code is corrected, the same case should be Acquitted.

## Open questions

- [ ] What does the target framework line in the API project's `.csproj` say?
- [ ] Which categories should the records be split into?
- [ ] Which keys do the endpoints use besides record ID?
- [ ] Which few endpoints go first? Include one that is known to differ.
- [ ] Do any GET endpoints write something, such as an audit log?
- [ ] Do the two copies share a cache, such as Redis? If so, one side could read the other's result.

## Left for later

- **Save endpoints:** they would write twice to the same database, so they need their own approach, possibly separate before and after databases deployed from the DACPAC.
- **Verify:** a snapshot library that stores approved responses in source control, so payload changes show up in code review.
- **Sharing:** turn the prompts above into a skill the team can use to build their own copy.
- **Unit tests:** once the app is on .NET 10, a test project can run both versions in memory on every pull request. The docket and the judge carry over, and only the bailiff changes.

The tool only covers the records on the docket. A record in a state nobody picked can still break in production, so the feature flag stays as the quick rollback.
