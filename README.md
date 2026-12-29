## .workflow

This is a special repository that contains generic workflows that can be used by
other repositories. The workflows are stored in the `.github/workflows`
directory and can be referenced in other repositories using the `uses` keyword
in a workflow file.

### Implemented workflows

- `manage-linked-branch-issue.yml`: This workflow manages linked branches when
  an issue is opened or deleted. It ensures that the corresponding branch is
  created or deleted based on the issue's status.
