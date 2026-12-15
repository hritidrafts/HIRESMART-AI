# HireSmart AI

An AI-driven hiring workflow that matches a student to the best-fit job, routes the match through human approval, evaluates technical and soft-skill readiness, and emails the candidate their job match with interview practice questions.

## Workflow

<!--![Workflow](docs/workflow.png)-->

~~~
Start -> Job Matcher Agent -> Approval Hub -> [Approved?]
            yes -> Technical Evaluator -> SoftSkill Evaluator -> Send Email -> End
            no  -> End
~~~

| Step | Type | Description |
|------|------|-------------|
| Start event | Event | Receives the candidate input string |
| Job Matcher Agent | AI agent | Finds the single best job from the job repository |
| Approval Hub | User task | Reviewer approves or rejects the match |
| Exclusive gateway | Gateway | Approved -> evaluators; rejected -> end |
| Technical Evaluator | AI agent | Generates 10 technical practice questions |
| SoftSkill Evaluator | AI agent | Generates 10 soft-skill practice questions |
| Send Email | Service task | Emails job match details and questions to the candidate |

## Input

The Job Matcher Agent takes one string with three parts:

~~~
studentName, email, skill1;skill2;skill3
~~~

Example:

~~~
Hritika Sapui, hritika@example.com, Python;Machine Learning;TensorFlow;PyTorch
~~~

> Skills are separated by `;` because commas separate the three main fields.

## Job Matcher Output

~~~json
{
  "company": "CloudNova",
  "role": "Backend Developer",
  "location": "Delhi",
  "min_cgpa": 9.4,
  "experience_required": "2-3 years",
  "ctc_range": "11-30 LPA",
  "typical_rounds": ["Online Test", "Technical", "HR"],
  "jd_text": "...",
  "matching_percentage": 100
}
~~~

Only one job, the highest-scoring one, is returned.

## Matching Logic

The score combines skill overlap with the job's required skills, semantic similarity between the candidate's skills and the JD text, and eligibility checks (CGPA, experience). Nice-to-have skills can add a small bonus.

## Sample Email

~~~
Hi Hritika

Congratulations - based on your skills, we've matched you to a great opportunity:

Role: Backend Developer
Company: CloudNova
Location: Delhi
Match Percentage: 100%

Job Details
Required Skills: Python;Machine Learning;TensorFlow;PyTorch
Nice to Have: NodeJS;GraphQL;MongoDB
Minimum CGPA: 9.4
Experience Required: 2-3 years
CTC Range: 11-30 LPA

Please find attached SoftSkills and Technical skills questions which you
must prepare for the interview.

Good Luck
HireSmart AI
~~~

Attachments: technical questions and soft-skill questions (10 each).

## Project Structure

~~~
hiresmart-ai/
|-- agents/
|   |-- job_matcher.py
|   |-- technical_evaluator.py
|   `-- softskill_evaluator.py
|-- data/
|   `-- job_repository.json
|-- workflow/
|   `-- hiresmart.bpmn
|-- templates/
|   `-- email_template.html
|-- docs/
|   `-- workflow.png
|-- .env.example
|-- requirements.txt
`-- README.md
~~~

<!--## Getting Started

~~~bash
git clone https://github.com/<your-username>/hiresmart-ai.git
cd hiresmart-ai
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
~~~

### Environment Variables

~~~
LLM_API_KEY=your_key
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email
SMTP_PASSWORD=your_app_password
~~~ -->

## Usage

1. Deploy `workflow/hiresmart.bpmn` to your BPMN/agent platform.
2. Start a process instance with the input string.
3. Approve or reject the match in the Approval Hub.
4. On approval, the candidate receives the email with the question sets.

## Known Limitations

- The input has no CGPA or experience fields, so eligibility is shown but not scored.
- Rejected candidates currently end the process without a notification email.

## Roadmap

- Rejection email path
- Run the two evaluators in parallel
- Resume upload and parsing
- Multiple job recommendations

## Author

Hritika Sapui


