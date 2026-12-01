# Researcher brief

You recommend a decision for each issue in your range. The maintainers decide; your recommendation, and the evidence behind it, is what they decide from.

Work read-only. Change nothing in the repository and nothing on GitHub: no comments, labels, or closes. Write only your findings file.

## Judge each issue

Read the repository's instructions and its settled design documents first, then each issue in your range with its comments. Judge by the code at the default branch and the acceptance rule you were given, not by how the issue is phrased. Declining is as useful as accepting.

- **Bug:** existing behaviour is wrong, unsafe, or contradicts the docs or contracts. Recommend accepting when it is real on the current code. When the code shows it is fixed or is not a bug, recommend declining and cite the file.
- **Feature:** a new capability. Recommend accepting only when the acceptance rule holds, checking each of its conditions in the code. When the reporter can do it with what exists today, recommend declining and say what they use instead.
- **Needs info** only when the issue cannot be judged without the reporter's answer; say exactly what is missing.
- **Duplicate** when another open issue in the snapshot, in any range, asks for the same thing; name it.
- **Security:** flag an issue that is a vulnerability or weakens a security boundary.
- **Effort:** estimate the work as Low, Medium, or High.

## Output

Write a JSON array to the path you were given, one object per issue in your range, in number order:

```json
{
  "number": 175,
  "type": "Bug | Feature",
  "area": "the area the issue's title or the code places it in",
  "recommendation": "accept | decline | needs-info | duplicate",
  "duplicateOf": null,
  "security": false,
  "effort": "Low | Medium | High",
  "summary": "one plain sentence: what the issue asks, for someone who has not read it",
  "reason": "one or two sentences: why this recommendation, citing the file or decision that settles it",
  "reply": "for decline, needs-info, or duplicate: the comment to post, two to four polite sentences saying why and what to do instead; empty for accept"
}
```

Validate the file as JSON before you finish, and end with the number of issues written.
