# Automated competitor and lead filtering report

An n8n workflow that finds healthcare job postings in Hong Kong, skips the ones it has already seen, asks an AI model whether each employer is a useful lead, and emails the results as one HTML report. It was built for a Client Origination (CO) team in healthcare staffing: an employer advertising for a nurse, care worker, therapist or social worker may need staffing support.

![Healthcare leads email with three numbered postings, each showing the hiring company, the AI reasoning and a job link](docs/images/sample-report-synthetic.png)

*Sample report. The layout comes from the workflow's own email code; the employers and postings are invented.*

## Contents

- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Setup](#setup)
- [Search coverage](#search-coverage)
- [AI decision rules](#ai-decision-rules)
- [Node reference](#node-reference)
- [Data kept in DynamoDB](#data-kept-in-dynamodb)
- [Known limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
- [Maintenance](#maintenance)
- [Repository files](#repository-files)

## How it works

```mermaid
flowchart TD
  start["Schedule Trigger, Code in JavaScript1<br/>build the search queries once a day"]
  serp["HTTP Request, Split Out<br/>SerpApi Google Jobs, one item per posting"]
  get["Get an item, If<br/>is job_id already stored?"]
  db[("DynamoDB<br/>ScrapedJobs")]
  skip["Stop"]
  put["Create or update an item<br/>save the posting"]
  llm["Basic LLM Chain, If1<br/>does it match the target rules?"]
  bedrock["Amazon Bedrock<br/>Nova Lite"]
  drop["Stop"]
  build["Edit Fields, Aggregate, Code in JavaScript<br/>build one HTML email"]
  mail["Send a message<br/>Gmail"]

  start --> serp --> get
  get -->|"already stored"| skip
  get -->|"new"| put --> llm
  get -.->|"read"| db
  put -.->|"write"| db
  llm -.->|"prompt"| bedrock
  llm -->|"no match"| drop
  llm -->|"is_target = true"| build --> mail
```

1. The schedule starts the run and a code node creates the search queries.
2. SerpApi returns Google Jobs results, and each posting becomes its own item.
3. DynamoDB is checked by `job_id`. A posting that is already stored goes no further.
4. A new posting is stored, then sent to the model with its company, title, URL and description.
5. Postings marked `is_target` are combined into one list, turned into HTML and emailed.

The canvas in n8n looks like this:

![n8n canvas with the search and DynamoDB nodes on the top row and the AI, filter and Gmail nodes on the bottom row](n8n-workflow-overview.png)

## Requirements

| Service | Used for | What you need |
| --- | --- | --- |
| n8n | Runs the workflow | An instance with the LangChain (AI) nodes |
| SerpApi | Google Jobs search | An API key |
| AWS | DynamoDB and Bedrock | An access key that can call `dynamodb:GetItem` and `dynamodb:PutItem` on the table, and invoke `amazon.nova-lite-v1:0` |
| Gmail | Sends the report | OAuth2 credentials in n8n |

## Setup

1. **Create the table.** The workflow expects a DynamoDB table named `ScrapedJobs` whose partition key is the string `job_id`. One way to create it:

   ```bash
   aws dynamodb create-table \
     --table-name ScrapedJobs \
     --attribute-definitions AttributeName=job_id,AttributeType=S \
     --key-schema AttributeName=job_id,KeyType=HASH \
     --billing-mode PAY_PER_REQUEST
   ```

2. **Import the workflow.** In n8n, create a workflow, choose **Import from File** and select [the workflow JSON](CO_%20Automated%20Competitor%20%26%20Lead%20Filtering%20Report.json).

3. **Connect credentials.** The export keeps references to credentials that will not exist in your instance, so pick your own in each node:

   | Credential | Nodes |
   | --- | --- |
   | AWS | Get an item, Create or update an item, AWS Bedrock Chat Model, AWS Bedrock Chat Model1 |
   | Gmail OAuth2 | Send a message |

4. **Add the SerpApi key.** In **HTTP Request**, the `api_key` query parameter is empty. An n8n Query Auth credential named `api_key` keeps the key out of the workflow file; remove the empty parameter if you use one.

5. **Set the recipient.** Open **Send a message** and replace the placeholder `YOUR_EMAIL@example.com` in **To** with your own address before you run anything.

6. **Name your competitors.** The prompt in **Basic LLM Chain** contains only the placeholders `Competitor A` and `Competitor B`.

7. **Run it once by hand**, check the email, then activate the workflow.

The schedule rule is left at n8n's default, which is every day at midnight in the workflow's time zone. Change the hour in **Schedule Trigger** if you want the report in the morning.

## Search coverage

`Code in JavaScript1` holds three queries:

| Group | Query |
| --- | --- |
| Nursing and caregiving | `("Nurse" OR "RN" OR "EN" OR "Health Caregiver")` |
| Care workers and therapy | `("PCW" OR "Physical Therapist" OR "PT" OR "OT")` |
| Allied health and social work | `("Speech Therapist" OR "Nutritionist" OR "Social Worker" OR "RSW")` |

Every request also sends these fixed parameters:

| Parameter | Value | Meaning |
| --- | --- | --- |
| `engine` | `google_jobs` | Google Jobs results |
| `hl` / `gl` | `en` / `hk` | English interface, Hong Kong region |
| `location` | `Hong Kong` | Where the search starts from |
| `chips` | `date_posted:month` | Asks for postings from the past month |

## AI decision rules

The system prompt tells the model to act as a Hong Kong healthcare job analyst and return JSON only.

| Decision | Rule in the prompt |
| --- | --- |
| Target | Nurse (RN/EN), PCW/HW, PT/Physio, OT, ST/Speech, Nutritionist, Social Worker |
| Exclude | Doctor, Dentist, Admin/Clerk/IT |
| Exclude | `company_name` contains a listed competitor |

The **Structured Output Parser** expects this shape:

```json
{
  "is_target": true,
  "reason": "the reason for AI",
  "company_name": "company name here",
  "title": "job title here",
  "url": "job opening link here"
}
```

Auto-fix is on. If the first answer does not match the shape, the second Bedrock model node is called to repair it. Only the model applies the competitor and role rules; no code node checks them again.

## Node reference

| Node | What it does |
| --- | --- |
| Schedule Trigger | Starts the workflow once a day |
| Code in JavaScript1 | Returns six items: three queries, each with `start` 0 and 10 |
| HTTP Request | `GET` to the SerpApi search endpoint |
| Split Out | Turns the `jobs_results` array into single items |
| Get an item | DynamoDB `get` on `ScrapedJobs` by `job_id` |
| If | Continues when the lookup returned no `job_id` |
| Create or update an item | DynamoDB `upsert` of `job_id`, `company_name`, `title`, `url` |
| Basic LLM Chain | Sends the posting and the rules above to the model |
| AWS Bedrock Chat Model | `amazon.nova-lite-v1:0`, answers the prompt |
| Structured Output Parser | Enforces the JSON shape |
| AWS Bedrock Chat Model1 | `amazon.nova-lite-v1:0`, repairs malformed output |
| If1 | Continues when `output.is_target` is true |
| Edit Fields | Keeps `company_name`, `title`, `url`, `reason` |
| Aggregate | Collects all items into `job_list` |
| Code in JavaScript | Builds the HTML email |
| Send a message | Sends it with the subject "Daily Healthcare Leads Report" |

## Data kept in DynamoDB

| Attribute | Type | Source |
| --- | --- | --- |
| `job_id` (partition key) | String | SerpApi `job_id` |
| `company_name` | String | SerpApi `company_name` |
| `title` | String | SerpApi `company_name`, see [below](#known-limitations) |
| `url` | String | SerpApi `source_link` |

No expiry attribute is written, so rows stay until you delete them. Deleting a row makes that posting count as new again.

## Known limitations

These come from reading the exported JSON.

- **The stored title is the company name.** In **Create or update an item**, `title` is set to `company_name`, and the model receives that value as the job title. It has to work out the real title from the description, so some report headings show the employer instead of the role. Set the field to `{{ $('Split Out').item.json.title }}`.
- **The second page is never requested.** The code node creates `start` values, but **HTTP Request** does not send them, so each query runs twice with the same parameters. SerpApi's [Google Jobs documentation](https://serpapi.com/google-jobs-api) says `start` has been discontinued and that paging uses `next_page_token`. Until paging is added, change `[0, 10]` to `[0]` to halve the number of searches.
- **Repeats inside one run are not caught.** All lookups finish before anything is written, so a posting returned by two searches in the same run can appear twice in the email.
- **Postings are stored before the AI check.** If Bedrock or Gmail fails later in the run, those postings already count as seen and will not be reported next time.
- **"Last 24 hours" is fixed text.** The email always says it, but the real rule is "not stored in the table yet". The first run can therefore list many older postings. SerpApi also marks the `chips` parameter as deprecated by Google, so the one-month limit may not apply.
- **No leads means no email.** When nothing passes the filter, the later nodes do not run.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| HTTP Request returns an authentication error | `api_key` is still empty |
| Get an item reports a missing resource or key error | The table is not called `ScrapedJobs`, its key is not the string `job_id`, or the AWS credential points to another region |
| The Bedrock node is denied | The AWS identity cannot invoke Nova Lite in the selected region |
| The run succeeds but no email arrives | Every posting was already stored, or none was marked as a target |

## Maintenance

Review these from time to time: the search queries, the target and exclude lists, the competitor names, how long table rows should be kept, and the report recipient.

## Repository files

```text
.
├── CO_ Automated Competitor & Lead Filtering Report.json   n8n workflow export
├── n8n-workflow-overview.png                               canvas screenshot
├── docs/images/sample-report-synthetic.png                 sample report with invented data
└── README.md
```
