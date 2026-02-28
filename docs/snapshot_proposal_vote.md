# Snapshot, Proposal, Vote Collection

Fetch every DAO space, proposal, and vote count from the public Snapshot governance API and save them as analysis-ready Excel files.

---

## What is Snapshot data?

**Snapshot** is a free, off-chain governance platform used by hundreds of **DAOs**.
A **DAO** (Decentralised Autonomous Organisation) is an internet-native group whose rules are enforced by code on a blockchain instead of by managers or lawyers.
Members hold a **governance token** — a digital coin that gives them the right to vote on formal motions called **proposals**.

| Term | Plain-English meaning |
|------|-----------------------|
| **Space** | A DAO's named home page on Snapshot (e.g. `aave.eth`) |
| **Proposal** | A formal motion put to a community vote (e.g. "Raise the protocol fee to 0.5%") |
| **Vote** | A single member's recorded choice on a proposal |
| **Voting power** (`vp`) | The number of governance tokens a voter holds; more tokens = more weight |
| **Snapshot block** | The Ethereum block number at which token balances were "frozen" for a vote |
| **IPFS hash** (`ipfs`) | A permanent, content-addressed identifier that stores the full proposal text off-chain |
| **Quorum** | The minimum total voting power required for a result to be considered valid |
| **GraphQL** | A query language for APIs that lets you ask for exactly the fields you need in one request |
| **ENS** | Ethereum Name Service — human-readable addresses that end in `.eth` |
| **Unix timestamp** | An integer counting seconds since 1 January 1970 (used by Snapshot for all dates) |

---

## Prerequisites

1. **Python 3.10 or later** and **Jupyter Notebook** installed.
2. Install the required packages:
   ```
   pip install pandas seaborn numpy matplotlib langdetect xlsxwriter openpyxl requests
   ```
3. **No API key** is needed. The Snapshot GraphQL API is public and unauthenticated.
4. No configuration file is required — the endpoint URL is hard-coded in Cell 1.
5. This notebook (`api.ipynb`) must run **before** `keyword.ipynb` and `remove_sim.ipynb`; those notebooks read the output files produced here.

---

## Step-by-step instructions

### Cell 0 — Install dependencies

**Cell action:** Run this cell once to install all required Python packages.

```python
!pip install -q pandas seaborn numpy matplotlib langdetect
```

Installs data-wrangling (`pandas`, `numpy`), visualisation (`seaborn`, `matplotlib`), and language-detection (`langdetect`) libraries.
The `-q` flag suppresses verbose output.
Re-running this cell is safe.

---

### Cell 1 — Set up the API helper

**Cell action:** Run to define the `request()` helper function and configure the Snapshot API connection.

```python
import requests
import pandas as pd

url = 'https://hub.snapshot.org/graphql'

headers = {
    'Content-Type': 'application/json'
}

payload = {
    'query': ""
}

def request(query:str):
    payload['query'] = query
    response = requests.post(url, headers=headers, json=payload)
    return response
```

Defines a thin wrapper around `requests.post`.
Every call to **`request(query)`** sends a GraphQL query string to the Snapshot API and returns the HTTP response object.
The `url` and `headers` are shared by all subsequent API calls.

---

### Cell 2 — Import the query builders

**Cell action:** Run to load the `DAO` query-builder class and the `TOP20` target-space list.

```python
from util.api import DAO, TOP20
dao = DAO()
```

**`DAO`** is defined in **`util/api.py`**.
It exposes three methods that return ready-to-send GraphQL query strings:

- **`fetch_spaces(skip)`** — pages through all DAO spaces
- **`fecth_proposals(space, skip)`** — pages through all proposals in a given space
- **`fetch_votes(proposal_id, skip)`** — pages through all votes on a given proposal

**`TOP20`** is a hard-coded list of 20 high-activity DAO space IDs used for focused analysis later in the notebook.

---

### Cell 3 — Space section heading

This is a Markdown heading cell (`# Space`) that organises the notebook.
No code to run.

---

### Cell 4 — Fetch all spaces

**Cell action:** Run to download every Snapshot space and save the results as `spaces.xlsx`.

```python
result = []
for i in range(0, 90000, 1000):
    query = dao.fetch_spaces(i)
    response = request(query)
    result += response.json()["data"]["spaces"]
    print(i, len(result))

df = pd.DataFrame(result)
df.to_excel('spaces.xlsx', index=False, engine='xlsxwriter')
```

Iterates in steps of 1 000 (the API's maximum page size) from offset 0 to 90 000, calling `fetch_spaces(skip)` each time.
Each page of results is appended to `result`.
When the loop finishes, the full list is converted to a `pandas` DataFrame and written to **`spaces.xlsx`**.
The `print` line shows progress so you can see the loop is running.

---

### Cell 5 — Inspect column names

**Cell action:** Run to see the complete list of columns returned by the API.

```python
print(df.columns)
```

Prints the column index of `df`.
Useful for verifying that the API returned the expected fields before filtering.

---

### Cell 6 — Summarise activity statistics

**Cell action:** Run to count how many spaces meet each activity threshold.

```python
print(df.shape)

print(df[df["votesCount"]>1000].shape)

print(df[df["proposalsCount"]>100].shape)

print(df[df["followersCount"]>1000].shape)

print(df[df["followersCount"]>1000].loc[df["proposalsCount"]>20].shape)
```

Prints row and column counts for the full dataset and for several filtered subsets, giving a quick sense of how many spaces are "active" under different definitions.

---

### Cell 7 — Verify TOP20 presence

**Cell action:** Run to confirm that each target space appears in the downloaded data.

```python
for t in TOP20:
    if not df[df["id"]== t].empty:
        print(t)
        print(df[df["id"]== t].shape)
        print(df[df["id"]== t][["proposalsCount", "followersCount", "votesCount"]])
```

Loops over the `TOP20` list and prints proposal, follower, and vote counts for each space.
Any space that produces no output was not found in the fetched data.

---

### Cell 8 — Proposal section heading

Markdown heading cell (`# Proposal`). No code to run.

---

### Cell 9 — Reload spaces from file

**Cell action:** Run to load the saved spaces file so this section can be run independently.

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np

df = pd.read_excel('spaces.xlsx')
df.shape
```

Reads **`spaces.xlsx`** back from disk.
Also imports the visualisation libraries used later.
Run Cell 4 first if `spaces.xlsx` does not exist yet.

---

### Cell 10 — Filter to active spaces

**Cell action:** Run to narrow the space list to communities with meaningful governance activity.

```python
df_cut = df[df["proposalsCount"]>20].loc[df["followersCount"]>100]
print(df_cut["votesCount"].quantile(0.1))
df_cut = df_cut[df_cut["votesCount"]>df_cut["votesCount"].quantile(0.1)]
df_cut.to_excel('spaces_cut.xlsx', index=False, engine='xlsxwriter')
df_cut.shape
```

Keeps only spaces with more than 20 proposals **and** more than 100 followers.
Then removes the bottom 10 % of those spaces by `votesCount`.
The filtered list is saved to **`spaces_cut.xlsx`**.

---

### Cell 11 — Fetch proposals for every filtered space

**Cell action:** Run to download all proposals from each space in `df_cut` (may take several minutes).

```python
result = []
spaces = df_cut['id'].tolist()

failed_space = []
for i, space in enumerate(spaces):
    print(i, space)
    idx = 0
    while True:
        query = dao.fecth_proposals(space, idx)
        response = request(query).json()
        if 'error' in response.keys():
            print(response)
            failed_space.append(space)
            continue
        response = response["data"]["proposals"]
        if response:
            result += response
            print(len(response), len(result))
            idx += 1000
        else:
            break
```

For every space ID, pages through proposals 1 000 at a time until the API returns an empty page.
Any space that returns an error is added to `failed_space` and the loop re-tries that page.
Progress is printed to the console.

---

### Cell 12 — Build the proposals DataFrame

**Cell action:** Run to convert raw API results into a clean, typed DataFrame.

```python
from datetime import datetime

df_proposals = pd.DataFrame(result) # 'strategies', 'validation'

# data cleansing: {space: {id}} -> {space_id}
df_proposals["space_id"] = df_proposals["space"].apply(lambda x: x["id"])
del df_proposals["space"]

# data cleansing: 1722174165 -> datatime(2024-07-28 22:42:??)
for v in ['start', 'end', 'created']:
    df_proposals[v] = df_proposals[v].apply(datetime.fromtimestamp)

print(df_proposals.shape, df_proposals.columns)
```

Flattens the nested `space` object (which arrives as `{"id": "aave.eth"}`) into a plain `space_id` string column.
Converts Unix timestamps to human-readable `datetime` objects for `start`, `end`, and `created`.

---

### Cell 13 — Preview data

**Cell action:** Run to inspect the first five rows.

```python
df_proposals.head()
```

Displays the first five rows of `df_proposals` as a formatted table.
Use this to sanity-check that column values look correct.

---

### Cell 14 — Keep only spaces with recent proposals

**Cell action:** Run to drop spaces that have no activity in 2024 or later.

```python
# df_proposals의 start에서 2024년 이후의 데이터가 존재하는 space만 추출

temp = df_proposals[df_proposals['start'] >= pd.to_datetime('2024-01-01')]
spaces = temp["space_id"].unique()
print(len(spaces))

df_proposals = df_proposals[df_proposals["space_id"].isin(spaces)]
df_proposals.shape
```

Finds all spaces that posted at least one proposal on or after 1 January 2024, then restricts the full dataset to those spaces only.
This removes dormant communities while preserving their full historical record.

---

### Cell 15 — Keep closed proposals only

**Cell action:** Run to remove proposals that are still active or pending.

```python
# state가 closed인 데이터만 추출
df_proposals = df_proposals[df_proposals['state'] == 'closed']
df_proposals.shape, df_proposals["space_id"].nunique()
```

Keeps only rows where `state == 'closed'`.
Open or pending proposals do not yet have final vote totals and are excluded from analysis.

---

### Cell 16 — Remove duplicates and short proposal bodies

**Cell action:** Run to deduplicate and remove low-quality proposals.

```python
# title, body 중복 제거
# df_proposals = df_proposals.sort_values(by=["created"])
df_proposals = df_proposals.drop_duplicates(subset=['title', 'body'], keep="last")
print("Drop duplicated in title & body:", df_proposals.shape)

# title, body가 NaN인 데이터 제거
df_proposals = df_proposals.dropna(subset=['title', 'body'])

# body가 150자 이상인 데이터만 추출
df_proposals = df_proposals[df_proposals['body'].apply(lambda x: len(str(x)) >= 150)]
print("Over 150 body length:", df_proposals.shape)
df_proposals["space_id"].nunique()
```

Removes proposals whose `title` and `body` are identical (a sign of re-posted templates), keeping the most recent copy.
Drops rows missing a `title` or `body`.
Filters out proposals shorter than 150 characters — typically placeholder posts with no real content.

---

### Cell 17 — Describe the vote distribution

**Cell action:** Run to see summary statistics for the `votes` column.

```python
df_proposals['votes'].describe()
```

Prints count, mean, standard deviation, min, quartiles, and max for `votes`.
Use this output to decide the threshold in the next cell.

---

### Cell 18 — Keep well-voted proposals

**Cell action:** Run to remove proposals with fewer than 10 votes.

```python
# votes가 10개 이상인 데이터만 추출
df_proposals = df_proposals[df_proposals['votes'] > 9]  # 25%
print("Over 10 votes:", df_proposals.shape, df_proposals["space_id"].nunique())
df_proposals['votes'].describe()
```

Proposals with very few votes are unlikely to represent genuine community consensus.
The threshold of 10 corresponds roughly to the 25th percentile of the vote distribution.

---

### Cell 19 — Save proposals to Excel

**Cell action:** Run to persist the filtered proposals dataset.

```python
df_proposals.to_excel('proposals.xlsx', index=False, engine='xlsxwriter')
```

Writes `df_proposals` to **`proposals.xlsx`** in the current working directory.
Downstream notebooks (`keyword.ipynb`, `remove_sim.ipynb`) read this file.

---

## Output columns explained

### `spaces.xlsx` / `spaces_cut.xlsx`

| Column | Plain-English meaning |
|--------|-----------------------|
| `id` | Space ENS identifier (e.g. `aave.eth`) |
| `name` | Human-readable display name of the DAO |
| `about` | Short description of the DAO's purpose |
| `network` | Blockchain network ID (`1` = Ethereum mainnet) |
| `symbol` | Governance token ticker symbol |
| `votesCount` | Total votes cast across all proposals, ever |
| `proposalsCount` | Total proposals ever submitted to this space |
| `followersCount` | Number of accounts following this space |
| `votesCount7d` | Votes cast in the past 7 days |
| `proposalsCount7d` | Proposals created in the past 7 days |
| `followersCount7d` | New followers gained in the past 7 days |
| `verified` | `true` if Snapshot has verified this space |
| `hibernated` | `true` if the space is dormant |
| `flagged` | `true` if the space has been flagged for suspicious activity |
| `categories` | Topic tags assigned to the space |
| `admins` | List of admin wallet addresses |
| `members` | List of member wallet addresses |
| `voting` | Nested object with default voting settings (delay, period, type, quorum) |
| `filters` | Minimum score and member-only restrictions |
| `strategies` | List of voting strategies (which tokens count and at what ratio) |
| `treasuries` | List of treasury wallet addresses |

### `proposals.xlsx` / `proposals_preprocess.xlsx` / `proposals_preprocess_top20.xlsx`

| Column | Plain-English meaning |
|--------|-----------------------|
| `id` | Unique proposal identifier (a 0x-prefixed hex hash) |
| `title` | Short title of the proposal |
| `body` | Full proposal text in Markdown format |
| `space_id` | ENS ID of the space this proposal belongs to |
| `state` | Lifecycle stage: `active`, `closed`, or `pending` |
| `start` | Voting start date/time (converted from Unix timestamp) |
| `end` | Voting end date/time |
| `created` | Date/time the proposal was submitted |
| `updated` | Date/time of the last edit |
| `author` | Wallet address of the proposal author |
| `votes` | Total number of individual votes cast |
| `scores_total` | Total voting power across all choices |
| `scores` | List of per-choice voting-power totals |
| `choices` | List of choice labels (e.g. `["Yes", "No", "Abstain"]`) |
| `type` | Voting mechanism (e.g. `single-choice`, `weighted`, `approval`) |
| `quorum` | Minimum voting power required for the result to be valid |
| `quorumType` | How quorum is calculated (`default`, `rejection`, etc.) |
| `network` | Blockchain network used for the vote |
| `snapshot` | Block number at which voter token balances were captured |
| `app` | Application that created the proposal |
| `ipfs` | IPFS content hash storing the full proposal text |
| `link` | Direct URL to the proposal page on Snapshot |
| `privacy` | Privacy setting (`shutter` = encrypted until voting ends) |
| `flagged` | `true` if the proposal has been flagged |
| `symbol` | Governance token symbol for this proposal |
| `discussion` | Link to the off-chain forum discussion thread |
| `plugins` | JSON blob of third-party plugin configuration |
| `scores_state` | Status of score calculation (`final`, `invalid`, etc.) |
| `scores_updated` | Timestamp of the last score recalculation |
| `scores_by_strategy` | Scores broken down by each individual voting strategy |
| `strategies` | Voting strategies applied to this proposal |
| `validation` | Rules that determine who is allowed to vote |

---

## Output folder layout

```
dao-proposal/                        ← repository root (current working directory)
├── spaces.xlsx                      ← all spaces fetched from Snapshot (Cell 4)
├── spaces_cut.xlsx                  ← spaces filtered by activity thresholds (Cell 10)
├── proposals.xlsx                   ← closed proposals with ≥10 votes and ≥150-char body (Cell 19)
├── proposals_lang.xlsx              ← proposals with language-detection column added (Cell 24)
├── proposals_preprocess.xlsx        ← English-only, URL/emoji-stripped, fully cleaned (Cell 28)
└── proposals_preprocess_top20.xlsx  ← above, restricted to TOP20 spaces only (Cell 33)
```

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| `KeyError: 'data'` when fetching spaces or proposals | The API returned an error response instead of data | Print `response.json()` to read the error message; check your internet connection and retry after a short pause |
| Cell 11 loop runs forever without advancing | A `space` returns an error and the inner `while True` never reaches `break` | Add a retry counter and a `break` after N consecutive failures; check `failed_space` for the stuck ID |
| `FileNotFoundError: spaces.xlsx not found` in Cell 9 | Cell 4 has not been run yet in this session | Run cells in order; Cell 4 must complete and write `spaces.xlsx` before Cell 9 can read it |
| `ModuleNotFoundError: No module named 'langdetect'` | Package was not installed | Run `pip install langdetect` in a terminal or re-run Cell 0, then restart the kernel |
| `df_proposals` is empty after Cell 14 or 15 | All fetched proposals pre-date 2024, or none have `state == 'closed'` | Widen the date cutoff in Cell 14 (e.g. `2023-01-01`) and check `df_proposals['state'].value_counts()` |
| `PermissionError` when saving an `.xlsx` file | The target file is open in Microsoft Excel | Close the file in Excel and re-run the cell |

---

## API reference

**Endpoint:** `https://hub.snapshot.org/graphql`  
**Method:** `POST`  
**Content-Type:** `application/json`  
**Authentication:** None required

All three query builders live in **`util/api.py`** inside the **`DAO`** class.

### `fetch_spaces(skip)`

Returns a GraphQL query that retrieves up to 1 000 spaces ordered by creation date (ascending).

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `skip` | `int` | `0` | Number of spaces to skip; increment by 1 000 to page through results |

### `fecth_proposals(space, skip)`

Returns a GraphQL query that retrieves up to 1 000 proposals from a given space, ordered by creation date (descending).

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `space` | `str` | — | ENS ID of the DAO space to query (e.g. `"aave.eth"`) |
| `skip` | `int` | `0` | Number of proposals to skip; increment by 1 000 to page through results |

### `fetch_votes(proposal_id, skip)`

Returns a GraphQL query that retrieves up to 1 000 votes for a given proposal, ordered by creation date (descending).

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `proposal_id` | `str` | — | Unique proposal ID (0x-prefixed hex hash) |
| `skip` | `int` | `0` | Number of votes to skip; increment by 1 000 to page through results |

---

[← Back to root README](../README.md)
