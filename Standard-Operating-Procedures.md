Documents for all standard operating procedures and best practices.

# PR and branching strategy - Automation Team
## 1. Branch Strategy 

### main 

<b>Purpose: </b>Stable, deployable code 

<b>Notes:</b> Only merge fully tested features from dev. No direct pushes. 

### dev

<b>Purpose: </b>Integration branch 

<b>Notes:<b> All features are merged here first. Keep stable enough for digital twin testing. 

### feature/"name"

<b>Purpose: </b>One per feature or bug 

### hotfix/"name"

<b>Purpose:</b> Urgent fixes to main 

### Guidelines: 

* Branch names use lowercase and hyphens. 

* Keep feature branches small and focused. 

* Delete feature branches after merge. 

## 2. Pull Request (PR) Rules 

Base branch: dev (except hotfixes → main) 
Review: At least 1 team member must approve 

### Checklist for PRs: 

* Small, focused, single feature/bug 

* Includes description, testing steps, and risks (use template below) 

* Code works on digital twin (or actual hardware if available) 

* Follows naming conventions and formatting rules 

* No direct pushes to main 

### PR Template: 

Feature: <Short description> 
Linked Task/Issue: #<number if applicable> 
 
Testing Steps: 
1. Run the digital twin 
2. Trigger the video choice 
3. Verify shelf light and signage 
 
Notes / Risks: 
- Any known issues or edge cases 

## 3. Commit Guidelines 

* Keep commits small and meaningful 

* Use present tense: 

* Add branching logic for FreeFuse choices 

* Fix demo lock unlock sequence 

* Optional: reference tasks: #23 

## 4. Workflow Example 

1. Create a feature branch: 

2. git checkout -b feature/video-branching 

3. Implement and test feature on digital twin 

4. Push branch and open PR to dev 

5. git push origin feature/video-branching 

6. PR review → approval → merge into dev 

7. Regularly merge dev → main when ready for demo 

# Definition of Done for FreeFuse Demo Project 

## Functionality 

* Feature or bug fix implements the intended behavior: 

* Works in both hardware-connected mode and digital twin mode. 

## Code Quality 

* Code compiles/runs without errors or warnings. 

* Code reviewed by at least one other intern before merging. 

* Code follows basic style conventions (indentation, naming, comments). 

* No obvious duplication or “dead code.” 

## Testing & Validation 

* Feature is tested manually in both demo and twin environments. 

* Any available unit tests or smoke tests pass. 

* Edge cases handled (e.g., invalid input, no hardware connected). 

* Logging verified in output (conversion, dwell, try-count recorded correctly). 

## Documentation & Handoff 

* PR includes a clear description of what was changed and why. 

* Inline comments explain tricky parts of the code. 

* If new setup/configuration is needed, README or wiki is updated. 

* Demo steps for validating the feature are written down. 
