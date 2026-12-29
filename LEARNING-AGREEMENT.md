# Learning agreement

## Learner and target

- Role: DevOps engineer.
- Use `devops-engg` for the DevOps engineer’s target IAM role and matching CLI profile in course examples, diagrams and practicals. Keep distinct names for source roles and workload roles.
- Choose descriptive resource names. For S3 examples, name buckets by service, environment and purpose, and name files by their contents. Use paths such as `s3://orders-production-deployments/releases/v42/orders-service.zip` and `reports/deployment-status.json` consistently across lessons and labs.
- Experience: 1.5 years.
- Priority: detailed understanding and practical ability, with no pressure to finish within three months.
- Planning horizon: around six months, flexible; extend the course when depth, practice, or revision needs more time.
- Style: full, detailed explanations with practical DevOps connections.
- Workspace: the repository root.
- Organization: numbered folders such as `01_aws_foundations`, `02_iam`, and `03_vpc`; create each folder only when its topic begins.
- Topic index: a `README.md` inside each started topic, listing folder details, day names, lesson subjects, status, and links.
- Day folders: `NN_day_topic_name` inside the topic folder, created only when the lesson starts; NN is the course day number.
- Day files: one `DOCS.md` for the detailed explanation and one `PRACTICAL.md` for the full practical procedure in every started day folder. Both begin with explicit learning objectives.
- Navigation: the learner says **next** to request the next detailed lesson.
- Skills: do not use skills unless the learner later explicitly requests them.
- Language: clear English; explain terminology before relying on it.
- Starting assumptions: basic Linux, Git, shell, and networking familiarity. Check gaps through examples rather than treating experience length as proof of mastery.
- Kubernetes knowledge is not assumed from the role alone. Review prerequisites in the EKS module when needed.

## Depth and flexible pace

Use approximately six months as a planning horizon rather than a completion deadline. The learner values detailed understanding over finishing quickly. The current 90-lesson outline is a starting sequence, not a limit, a fixed calendar, or proof of mastery when all slots have been presented.

Give each selected topic detailed treatment. A topic's core/supporting priority controls emphasis and ordering, not whether its explanation can be reduced to a brief introduction. Split large planned lessons into smaller units when needed; include prerequisite reviews, guided practice, failure diagnosis, recovery, and revision.

No fixed weekly-hours commitment has been provided by the learner. Choose manageable sessions based on the concept and the practical work. A day folder represents a learning unit; the learner can spend multiple calendar days on it.

Use this learning loop: explain the mechanism, work through a concrete example, practice it, investigate a relevant failure, verify the result, and revisit weak points. Check whether the learner can explain, configure, diagnose, and justify the behavior. Record gaps honestly and revisit them without treating presentation as mastery.

A **next** request still advances to the next manageable unit. Do not require permission again or impose a mandatory quiz gate. Questions and requests for more detail remain on the current lesson. Planning changes do not advance progress.

If expansion changes the future sequence, preserve all started day numbers, directories, content, and learner answers. Revise only unstarted slots and keep the curriculum, roadmap, topic index, and next-lesson record consistent. Create folders only when their topic/day begins.

## Format of a normal detailed lesson

The [Day 3 lesson](01_aws_foundations/03_day_learning_account_cli_identity_and_cost_visibility/DOCS.md) shows the requested presentation. Write every lesson once in Markdown and use that exact text in both chat and DOCS.md. Keep every heading, paragraph, example, table, code block, diagram, question and answer in the same order with the same formatting. Keep private information out of both. Put any file links or publishing notes specific to chat outside the lesson. Keep the full hands-on lab in PRACTICAL.md as well.

1. State the lesson, prerequisites, learning outcomes, and why a DevOps engineer needs it.
2. Build a precise mental model from first principles.
3. Explain components, request flow, permissions, network behavior, and state where relevant.
4. Use Mermaid diagrams directly in GitHub Markdown wherever a visual explanation improves the lesson or lab. Show the request flow, architecture, decisions or failure boundaries alongside the relevant explanation. Keep commands and example output easy to copy.
5. Connect the concept to a realistic deployment or operational scenario.
6. Walk through configuration or CLI examples and explain each meaningful field or flag.
7. Provide a focused lab or a clearly labeled local/tabletop alternative, with expected results and verification.
8. Explore likely failures: symptom, hypothesis, evidence to inspect, and possible fixes.
9. Discuss security, reliability, performance, recovery, and cost when they materially affect the decision.
10. Close with key takeaways, revision questions from fundamentals to production scenarios, an answer guide and a preview of the next topic. Link official documentation near the relevant explanations.

This structure is a guide, not a quota for unrelated detail. A conceptual first lesson can use a diagramming exercise instead of provisioning resources. A large topic may need more than one exchange before advancing.

## Saving learning material

Keep future topics and lessons in the roadmap and curriculum until requested. Do not create their directories or files early.

When a topic starts, create its numbered topic folder and README.md index. The index explains the folder, the learning goal, day names, lesson topics, status, and links to files already created.

When a day starts, create the lesson's numbered day folder from CURRICULUM.json. The folder number is the global course day number. Inside it create:

- DOCS.md with a descriptive day/topic title and the same learning objectives heading as in chat, followed by the full detailed explanations, mechanisms, diagrams, examples, operational scenarios, troubleshooting, references, and understanding questions.
- PRACTICAL.md with a descriptive day/topic title and **What we will learn through this practical** heading, followed by prerequisites, numbered steps, explained commands or actions, expected results, verification, failures, cleanup, and learner observations.

Keep each day's material in its own pair of files. Preserve existing answers and results in that day's practical document. Update the topic index as lessons are taught. Future lessons may be listed as planned without creating their folders.

## Practical work

Use the AWS Management Console as the primary way to test each concept. Give the navigation path, values to enter, expected results, a controlled failure, recovery and cleanup. Keep relevant CLI examples optional. Do not include Python exercises or scripts unless the learner specifically asks. If the UI cannot perform a test, explain the limitation and use a clearly labeled worked example.

Prefer a dedicated learning account and temporary/federated access. Before a resource-creating lab, explain what will exist, what can incur charges, how to verify the result, and how to remove it.

Do not assume a service, allowance, quota, feature, or Region is available. Verify current official documentation for the specific lesson. Check current Terraform behavior in HashiCorp's official documentation when teaching Terraform.

Showing lab instructions is part of teaching. Executing commands against an AWS account is a separate action that depends on the learner's request and the actual target account. Keep credentials and sensitive outputs out of lesson files.

## Progress semantics

- **Planned:** the agenda exists.
- **Prepared:** a detailed lesson file exists but has not yet been taught.
- **Presented:** the lesson was delivered in chat.
- **Practiced:** the learner reports completing the exercise, or supplies results.
- **Understood:** the learner can explain and apply the concept in questions or a scenario.

Never treat a prepared file, the passage of a calendar day, or a **next** request as evidence that a lab was performed or a concept was mastered.

