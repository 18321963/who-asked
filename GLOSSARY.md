# GitHub Review Workflow

This context describes an Orca workflow that screens GitHub work for `who-asked` review, records review outcomes, and looks for evidence-backed improvements to the skill.

## Language

**Review basis**:
The user need, requirement, user story, acceptance condition, or concrete problem against which a task or change is assessed.

**Screening**:
The initial decision about whether a GitHub item calls for `who-asked` review.

**Hard signal**:
A concrete review failure or rule gap: a missed finding, a false positive, or a conflict between `who-asked` rules.

**Current PR summary**:
The single up-to-date `who-asked` review comment on a pull request; earlier conclusions are retained inside its history section.

**Approval checkpoint**:
An Orca conversation where the user confirms or edits a major blocking conclusion before it is published to GitHub.
