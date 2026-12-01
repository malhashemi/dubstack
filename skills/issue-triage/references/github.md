# GitHub mechanics

`gh issue` covers types, labels, milestones, sub-issues, comments, and close reasons. Statuses and fields have no `gh issue` flags; set them through `gh api graphql`. Look up IDs at run time: they differ per repository and owner.

## With `gh issue`

```sh
gh issue edit <n> --type Feature --add-label security --milestone 0.3.0
gh issue comment <n> --body-file reply.md
gh issue close <n> --reason "not planned"      # repositories without statuses
gh issue close <n> --duplicate-of <original>
```

## What the repository has

One query shows the statuses and fields available, with their IDs. `planningStatuses` is null where statuses are unavailable, and `issueFields` is empty where the owner, a personal account or an organization, has not set any up in its settings.

```sh
gh api graphql -F o=<owner> -F n=<repo> -f query='
query($o:String!,$n:String!){ repository(owner:$o,name:$n){
  issueTypes(first:20){ nodes{ name } }
  planningStatuses(first:20){ nodes{ id name } }
  issueFields(first:20){ nodes{
    ... on IssueFieldSingleSelect { id name options{ id name } }
    ... on IssueFieldDate { id name } } } } }'
```

An issue's node ID comes from `gh issue view <n> --json id --jq .id`.

## Statuses

`setIssueStatus` closes or reopens the issue as the status requires, and closing an issue sets the matching closed status. Setting the status directly states the decision in one step. Closing as Duplicate needs the original's node ID.

```sh
gh api graphql -F issue=<issue node id> -F status=<status id> -f query='
mutation($issue:ID!,$status:ID!){ setIssueStatus(input:{issueId:$issue,statusId:$status}){ issue{ number state } } }'
```

For a duplicate, add `duplicateIssueId` to the input.

## Fields

```sh
gh api graphql -F issue=<issue node id> -F field=<field id> -F option=<option id> -f query='
mutation($issue:ID!,$field:ID!,$option:ID!){ setIssueFieldValue(input:{issueId:$issue,
  issueFields:[{fieldId:$field,singleSelectOptionId:$option}]}){ issue{ number } } }'
```

A date field takes `dateValue` instead of `singleSelectOptionId`. An entry can also carry `suggest: true` with a `rationale`, which stores the value as a suggestion for a person to approve rather than applying it.

## Reading back

Verify what an issue shows after applying:

```sh
gh api graphql -F o=<owner> -F n=<repo> -F num=<n> -f query='
query($o:String!,$n:String!,$num:Int!){ repository(owner:$o,name:$n){ issue(number:$num){
  state stateReason duplicateOf{ number } issueType{ name } status{ name } milestone{ title }
  labels(first:20){ nodes{ name } }
  issueFieldValues(first:10){ nodes{
    ... on IssueFieldSingleSelectValue { name field{ ... on IssueFieldSingleSelect { name } } }
    ... on IssueFieldDateValue { value field{ ... on IssueFieldDate { name } } } } }
  comments(last:5){ nodes{ author{ login } body } } } } }'
```

`stateReason` tells a close as not planned from one as completed or duplicate. Check the reply by the comment URL `gh issue comment` returned; when that URL was lost, as after an interruption, page through the comments for one by the account applying the decisions, with the approved text, that was not in the snapshot.
