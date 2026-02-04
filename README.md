# Update PR branch

Action to commit and push changes to a pull request.

## workflow usage

```yml
name: Format Blueberry

on:
  push:
    branches:
      - "**"
    tags-ignore:
      - "**"
  issue_comment:

permissions: {}

jobs:
  whitespace:
    name: Whitespace
    permissions:
      contents: read
      pull-requests: read
    runs-on: ubuntu-slim
    steps:
      - name: Check out (read only)
        if: github.event_name != 'issue_comment'
        uses: actions/checkout@v6

      - name: Check out (read write)
        if: github.event_name == 'issue_comment'
        uses: actions/checkout@v6
        with:
          ssh-key: "${{ secrets.SSH_PUSH_KEY }}"
          ref: refs/pull/${{ github.event.issue.number }}/head

  - steps:
    - name: Check Blueberry format
      id: format
      uses: .../check-blueberry-format@main
      with:
        fail-on-not-formatted: true
        write-formatted-files: true
    - name: update
      id: update
      if: steps.format.outcome == 'failure' && github.event_name == 'issue_comment' && contains(github.event.comment.body, '/format-blueberry')
      uses: check-spelling-sandbox/symmetrical-octo-carnival@main
```

## inputs

Name | Default | Description
-|-|-
author-name | `github.actor` | Name for git commit author
author-email | "`github.actor_id`+`github.actor_name`\@users.noreply.github.com" | Email address for git commit author
commit-message-header | "Automatic Updates" | First line of commit message
commit-message-body | _none_ | Lines to include at the beginning of the commit message body
fail-if-no-commit-needed | _no_ | Fail if there is nothing to commit
gh-token | `github.token` | GitHub token for use to retrieve pull-request metadata (for private repositories this needs [`permissions: { "pull-requests": "read" }`](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token#modifying-the-permissions-for-the-github_token); for public repositories nothing should be required)
suppress-comment-reference | _no_ | Prevent inclusion of comment reference at end of commit message body (by default, a reference to the triggering comment will be included in the commit message)

See GitHub docs for more information about [`github`](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#github-context) properties.
