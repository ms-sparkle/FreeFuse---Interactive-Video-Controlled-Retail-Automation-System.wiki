Documents for all standard operating procedures and best practices.

# PR and branching strategy - Automation Team
1. Branch Strategy 

main 

Purpose: Stable, deployable code 

Notes: Only merge fully tested features from dev. No direct pushes. 

dev 

Purpose: Integration branch 

Notes: All features are merged here first. Keep stable enough for digital twin testing. 

feature/<name> 

Purpose: One per feature or bug 

hotfix/<name> 

Purpose: Urgent fixes to main 

Guidelines: 

Branch names use lowercase and hyphens. 

Keep feature branches small and focused. 

Delete feature branches after merge. 

2. Pull Request (PR) Rules 

Base branch: dev (except hotfixes → main) 
Review: At least 1 team member must approve 

Checklist for PRs: 

Small, focused, single feature/bug 

Includes description, testing steps, and risks (use template below) 

Code works on digital twin (or actual hardware if available) 

Follows naming conventions and formatting rules 

No direct pushes to main 

PR Template: 

Feature: <Short description> 
Linked Task/Issue: #<number if applicable> 
 
Testing Steps: 
- Step 1: Run the digital twin 
- Step 2: Trigger the video choice 
- Step 3: Verify shelf light and signage 
 
Notes / Risks: 
- Any known issues or edge cases 

3. Commit Guidelines 

Keep commits small and meaningful 

Use present tense: 

✅ Add branching logic for FreeFuse choices 

✅ Fix demo lock unlock sequence 

Optional: reference tasks: #23 

4. Workflow Example 

Create a feature branch: 

git checkout -b feature/video-branching 

Implement and test feature on digital twin 

Push branch and open PR to dev 

git push origin feature/video-branching 

PR review → approval → merge into dev 

Regularly merge dev → main when ready for demo 

 