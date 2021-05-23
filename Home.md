Here's some thoughts on the project

# Model

Here's a rough idea on the entity model:

## Project
- id
- name
- git_url

## Job
- id
- status (pending, started, failed, succeeded, aborted, timed_out)
- project_id
- commit_hash
- controller_id?

## Job_Step
- id
- name
- status (pending, started, failed, succeeded, aborted, timed_out)
- job_id
- index
- script
- script