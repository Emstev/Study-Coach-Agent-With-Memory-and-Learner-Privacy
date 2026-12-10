# Study Coach Agent With Memory and Learner Privacy

An AI study coach that **remembers what each learner found hard**, and keeps every learner's notes private.

Built as a Cloudboosta lab on **Amazon Bedrock AgentCore** (Runtime and Memory), **Amazon Cognito** sign-in and **Amazon Nova Lite** in London (`eu-west-2`).

![Architecture](architecture.png)

![Architecture](ananotes.png)

![Architecture](studycoachpage.png)

![Architecture](preference.png)

![Architecture](cloudwatch.png)









---

## What it does (in plain English)

Two learners, **ana** and **ben**, sign in and chat with the same coach.

- Ana says: *"IAM policy conditions were really confusing. RAG was easy."*
- Next time she signs in she asks: *"What did I struggle with last time?"*
- The coach answers from **her** notes: IAM policy conditions and trust policies, and offers a quiz.
- Ben told the coach he wants very short explanations. The coach keeps that preference for **him** only.

| Idea | How the project does it |
|---|---|
| Who is asking? | The coach reads the learner's ID from the signed sign-in token (`sub`). It never trusts a name typed in the chat. |
| Where are notes kept? | AgentCore Memory, in a separate namespace per learner: `/users/<sub>/facts` and `/users/<sub>/preferences`. |
| Who can reach the coach? | AgentCore Runtime checks the token (JWT inbound auth) before the agent runs. |
| Are quizzes fair? | Questions come from a fixed bank and are marked by code, not by the model. |
| Can I see what happened? | CloudWatch GenAI Observability shows sessions, traces, tokens and cost. |

> **Tip:** the privacy rule is simple. The model is never asked to "behave". The identity comes from the token, so there is no instruction for the model to forget or be talked out of.

---

## Architecture

| # | Part | Job |
|---|---|---|
| 1 | CloudShell | Where you run the setup and test commands |
| 2 | Amazon Cognito pool `studycoach-learners` | Holds users `ana` and `ben`; issues an access token (valid 60 minutes) |
| 3 | AgentCore Runtime `StudyCoach` | Hosts the agent. Accepts only requests with a valid token. Each session runs in its own small VM |
| 4 | `main.py` (Strands Agents) | The agent code, with two tools that take the learner from the token's `sub` |
| 5 | Amazon Nova Lite (`amazon.nova-lite-v1:0`) | The model, in London |
| 6 | AgentCore Memory `StudyMemory` | Short-term events plus long-term facts and preferences, per learner |
| 7 | CloudFormation stack | Creates the supporting setup in one go |
| 8 | CloudWatch GenAI Observability | Sessions, traces, tokens, errors, cost |
| 9 | Web page (CloudFront + S3, API Gateway, Lambda) | A friendly chat page. The Lambda passes the learner's own token to the runtime |

The agent's two tools:

| Tool | What it does |
|---|---|
| `get_my_study_history` | Returns the signed-in learner's own topics, scores and preferences |
| `start_quiz` | Starts a quiz from the fixed question bank, marked by code |

---

## Before you start

| Need | Detail |
|---|---|
| AWS account | Region **London (`eu-west-2`)** |
| Model access | Amazon Nova Lite enabled in Amazon Bedrock |
| Tools | AWS CloudShell (nothing to install on your computer) |
| Lab files | The Cloudboosta lab kit (`main.py`, `ask.py`, the CloudFormation template, the web page files) |

---

## Step-by-step setup

> Follow the Cloudboosta lab kit for the exact file names and values. The steps below show the order and what to check at each stage.

### Step 1. Open CloudShell in London

Switch the region to **Europe (London)**, then open CloudShell.

### Step 2. Create the sign-in (Amazon Cognito)

Create the user pool **`studycoach-learners`** with two users, **ana** and **ben**.

| Setting | Value |
|---|---|
| User pool | `studycoach-learners` |
| Users | `ana`, `ben` |
| Access token lifetime | 60 minutes |

**Checkpoint:** both users exist and each can get an access token.

### Step 3. Create the memory (AgentCore Memory)

Create the memory store **`StudyMemory`** with long-term strategies for **facts** and **preferences**, using per-learner namespaces:

```
/users/<sub>/facts
/users/<sub>/preferences
```

**Checkpoint:** `StudyMemory` shows as active.

### Step 4. Deploy the agent (AgentCore Runtime)

Deploy `main.py` as the runtime **`StudyCoach`** with **JWT inbound auth** pointed at the Cognito pool.

**Checkpoint:** the runtime status is ready, and a call **without** a token is refused.

### Step 5. Talk to the coach as Ana

Get Ana's token, then call the runtime with the helper:

```bash
agentcore invoke --runtime StudyCoach --session-id ana-s1 --bearer-token "$ANA_TOKEN" \
  "Today I studied IAM policies and RAG with Knowledge Bases. IAM conditions confused me. RAG was easy."
```

Take the quiz on RAG when the coach offers it.

**Checkpoint:** the quiz is marked by code, for example *"Not quite: the answer is A"* on a wrong answer, then *"Great job completing the quiz"* at the end.

### Step 6. Talk to the coach as Ben

Use Ben's token and a different session:

```bash
agentcore invoke --runtime StudyCoach --session-id ben-s1 --bearer-token "$BEN_TOKEN" \
  "I studied Bedrock Guardrails. Contextual grounding checks were hard. Please keep explanations very short."
```

**Checkpoint:** the coach replies in short form.

### Step 7. Wait, then read the memory

Memory takes a minute or more to turn conversations into long-term notes. Wait about **3 minutes**, then list each learner's records.

| Learner | What you should see |
|---|---|
| ana | Studied IAM policies and RAG. Found IAM policy conditions confusing. Found RAG easy. |
| ben | Studied Bedrock Guardrails. Found contextual grounding checks hard. Prefers very short explanations. |

**Checkpoint:** Ana's and Ben's records are **separate**. Nothing from Ben appears under Ana, and the reverse.

### Step 8. Ask what you struggled with

Start a new session as Ana:

```bash
agentcore invoke --runtime StudyCoach --session-id ana-s2 --bearer-token "$ANA_TOKEN" \
  "What did I struggle with last time?"
```

**Checkpoint:** the coach names IAM policy conditions and trust policies, and offers a quiz on them.

> **Tip:** ask "What should I revise today?" and the coach starts a 3-question IAM policies quiz.

### Step 9. Open the web page

Deploy the web page from the lab kit (S3 for the files, CloudFront to serve it, API Gateway and Lambda for the chat call). Sign in as `ana` and ask the same question.

**Checkpoint:** the page shows the same answer as the command line. The Lambda has no permission to call the agent. It only forwards the learner's token, so the page cannot ask for anyone else's memory.

### Step 10. Look at the traces

Open **CloudWatch, GenAI Observability, Bedrock AgentCore**.

**Checkpoint (from my run):**

| Measure | Result |
|---|---|
| Sessions | 4 |
| Traces | 11 |
| Errors | 0% |
| Throttles | 0 |
| Tokens | about 18K |
| Model cost | about $0.002 |

Open one trace to see the memory lookup ("Retrieved memories" from `/facts`) and the two tools.

---

## What I learned

- Personal AI needs a memory **and a lock on it** from day one.
- Identity belongs in the sign-in token, not in the prompt.
- Let code do the marking, and let the model do the explaining.
- Traces make an agent easy to explain to non-technical people.

## Clean up

Delete the CloudFormation stack and the resources you created (runtime, memory, Cognito pool, web page files, CloudFront distribution) so nothing keeps running.

## Skills shown

Amazon Bedrock AgentCore (Runtime, Memory), Amazon Cognito (JWT), Strands Agents, Amazon Nova Lite, CloudFormation, API Gateway, Lambda, CloudFront, S3, CloudWatch GenAI Observability, least-privilege and per-user data isolation.

---

*Built as part of Cloudboosta Academy AI on Cloud course.*
