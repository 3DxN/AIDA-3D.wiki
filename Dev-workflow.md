# Development workflow

This page outlines the process of contributing code to the main branch of https://github.com/3DxN/AIDA-3D.


## Steps:

1) Go to project board https://github.com/orgs/3DxN/projects/2/views/1 and create an issue. If targeting the `3DxN/AIDA-3D` repo, format the issue name as `A3-[ascending number]:  [short descriptive text]`.
 Describe what to do and what is the definition of done (dod). Assignee and ticket type (bug, feature, task etc.) may be added. Further labels and estimates may be useful.

2) If beneficial, add further comments to the issue created. Once the task is sufficiently clear, move into column `Ready` on the Kanban board https://github.com/orgs/3DxN/projects/2/views/2.

3) To start working on an issue, move the issue to column `In progress` on the Kanban board. Create a new branch off master, following naming pattern `A3-[#]_[shortText].  The branch name cannot have spaces; use underscores instead. 
This branch may be created locally, e.g.,:
```
git checkout -b "A3-544_fix_remove_cryptominer"
```

4) Do work. When committing, format commit messages as "A3-[#]: [text]". For instance, do
```
git commit -am "A3-544: Close backdoor"
```
Apply as many commits as required. Prefer commits each time an individual code change addressing a single issue is applied. 

If it turns out unrelated changes are required, prefer not to commit to the same branch, but start separately at step (1).


5) Push changes to the remote: `git push`. If there is not remote, set it up for tracking by copy&paste the error message line `git push` returns.

6) If ready, on Github make a pull request to the master branch and assign at least one reviewer. Let the reviewer know that there is something to review to avoid delays. Shift the issue on the Kanban board to the `In Review` column.

7) Push changes or comment on GH following reviewer feedback. Once done, click on `Request review`. 

8) If reviewer approves, merge to master. The branch may be erased. Move issue on Kanban board to `Done` column.

