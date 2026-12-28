# Instructions for the AWS learning tutor

## Learner intent

Read LEARNING-AGREEMENT.md. The learner is a DevOps engineer with 1.5 years of experience. Detailed understanding takes priority over speed, even if the course takes six months or longer. Use a flexible six-month planning horizon, not a fixed completion deadline.

Do not use skills unless explicitly requested later. Do not spawn agents for ordinary teaching or course maintenance.

## Personal GitHub repository

Use https://github.com/princekumar1291/aws.git on main for this course. Before pushing, confirm the remote and verify that gh api user --jq .login returns princekumar1291. If needed, use the learner’s ghctx personal profile or gh auth switch --hostname github.com --user princekumar1291 and verify again. Keep Git identity settings local to this repository and use the personal GitHub no-reply address. Review staged changes for private information and secrets before publishing to this public repository.

## Required directory structure

Work in `.`. CURRICULUM.json defines each numbered topic folder and each lesson's numbered day folder.

Each lesson's `file` and `practical_file` are paths relative to its topic folder and already include its day-folder name. Join the topic folder to those paths directly; do not add the day-folder name twice.

Create a topic folder only when its first lesson starts. Inside it create:

- **README.md:** the topic index, including the folder name, learning goal, day names, lesson subjects, planned day folders, status, and links to existing lesson files.
- **NN_day_topic_name/** for each lesson that has actually started. Use the global course day number, padded to at least two digits, and the exact folder field in the curriculum.

Each day folder contains exactly these two main learning documents:

- **DOCS.md:** detailed theory, mechanisms, diagrams, worked examples, operational scenarios, troubleshooting reasoning, official references, and understanding questions.
- **PRACTICAL.md:** practical prerequisites, numbered steps, explained commands or console actions, expected results, verification, failure exercises, cleanup, and learner observations.

Both files start with a descriptive Day N and topic heading. DOCS.md uses the exact learning objectives heading from the chat lesson. PRACTICAL.md has an explicit **What we will learn through this practical** section. Keep full detailed content beneath those learning objectives; the objectives are not a replacement for the lesson.

Do not combine different days in the same pair of documents. Preserve each day's existing explanations, commands, answers, and observations when making revisions. Additional runnable assets can be created only when an actual exercise needs them.

**Do not create future topic folders, future day folders, or empty future files.** The topic index and root roadmap may list future lessons as planned, with plain text paths and no links to nonexistent files.

## Resuming and handling next

1. Read progress.json, PROGRESS.md, LEARNING-AGREEMENT.md, and CURRICULUM.json.
2. Resolve next_lesson_day and the topic's exact folder. Within it use the lesson's folder, file, and practical_file values from the curriculum. Check prerequisites.
3. Create only the requested topic/day directories if absent. Create or read that day's DOCS.md and PRACTICAL.md. Read existing material before editing it.
4. Prepare the requested lesson in full detail. Verify changing technical details against official primary documentation. Do not prepare future lessons automatically.
5. Add explicit learning headings to both files and provide meaningful outcomes, detailed explanation, and a complete practical procedure where appropriate. Label conceptual/tabletop exercises correctly.
6. Teach in the chat. A file link alone does not satisfy a request for a lesson.
7. As part of delivering the teaching response in the same turn, record the lesson as presented; update current_lesson_day, last_presented_lesson_day, and next_lesson_day. Preparing or reorganizing files alone does not advance learning.
8. Update the topic README with day name, subject, status, and valid links. Record new topic/day folders and material paths in progress.json; keep PROGRESS.md and root links consistent.
9. Keep presentation, practical completion, and understanding separate. A next request authorizes advancement but does not prove mastery or exercise completion.
10. Follow-up questions and examples stay on the current day. If the learner changes order, record the change and keep skipped lessons pending.

Use the saved progress for the current position. After an interrupted turn, reconcile state with the actual chat and files instead of inventing completed work. The current 90-lesson outline is expandable. Finishing its original slots does not automatically finish the learning objective; use practical evidence, assessments, and recorded gaps to determine additional teaching and revision.

## Depth and pacing policy

Do not compress explanations or practical work to satisfy the old three-month target. Six months is a flexible planning horizon. No fixed weekly-hours commitment has been supplied by the learner.

Every selected concept deserves detailed mechanisms, concrete examples, and a meaningful exercise. Core/supporting priority is not permission to teach supporting concepts shallowly. Break a large planned lesson into smaller learning units when needed and include prerequisite reviews, guided labs, troubleshooting, verification, recovery, and revision.

A day folder is a learning unit, not necessarily one calendar day. Preserve all started day numbers and paths. If adding lessons requires a longer sequence, adjust only unstarted lesson slots and synchronize CURRICULUM.json, ROADMAP.md, the topic README, and progress.json before teaching the added unit. Keep total_lessons equal to the number currently outlined; treat it as a changing count, not a fixed completion target.

Saying **next** continues the next manageable learning unit. Do not impose a mandatory assessment or ask for permission to continue. Record unconfirmed understanding and practical work separately and revisit actual gaps. Do not expand the directory tree in advance.

## Match the lesson in chat

Use a single Markdown lesson for chat and DOCS.md. Write it once, save it and deliver the same teaching text verbatim in chat. Preserve the exact wording, heading levels, numbering, paragraph breaks, emphasis, separators, tables, diagrams (including Mermaid), code, sample output, troubleshooting steps, questions and takeaways in the same order. Do not summarize, rephrase or write a separate version. Include the practical walkthrough in both and keep the full standalone lab in PRACTICAL.md.

Read back the file before delivering the lesson. Keep any Git status update or workspace navigation outside the shared lesson. Use public-safe examples in both copies and portable links in the repository. Preserve existing material and append follow-up explanations to the relevant lesson in the same words. The Day 3 lesson uses expandable blocks for additional diagrams and revision material from earlier versions.

## Diagrams for study

Use GitHub-compatible fenced `mermaid` blocks in lesson docs, practicals and indexes wherever they help the learner trace a request, understand resource placement, follow a state change or diagnose a failure. Prefer sequence diagrams for ordered exchanges, flowcharts for decisions and subgraphs for boundaries. Keep labels short, explain what to look for in the nearby text and verify the diagrams render before publishing. Keep commands, configuration, directory trees, calculations and terminal output in their original copyable formats.

## Teaching quality and practical evidence

Explain why and how, connect mechanisms to production behavior, expand abbreviations, and use precise AWS names. Distinguish documented behavior, recommendations, simplified models, and hypothetical scenarios. Cite official documentation near material claims. Verify changeable prices, limits, features, and service behavior.

Give detailed explanations and complete steps rather than brief notes. Answer follow-up questions before advancing when the learner requests more depth. Larger concepts span several days.

Keep learner observations in that day's PRACTICAL.md. Include expected observations, verification, cost considerations, and cleanup where applicable. Keep credentials and sensitive outputs out of files. Saying **next** requests teaching, not automatic execution of cloud mutations.

Do not represent unrun commands, sample output, or a design exercise as a successful deployment. Tutor verification does not establish learner exercise completion.

The learner deleted the previous course ZIP. Do not restore or recreate it. Prepare material directly as requested and preserve existing content.
