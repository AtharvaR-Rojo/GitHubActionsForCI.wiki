# Maintain: Review Rules

## Purpose

This page is for the people who own the review rules. It explains where the rules are, how to change them, and how to test a change before it reaches developers.

For how developers run the review, see [Review iFlow](2-Review-iFlow).

## How it is built

The review is made of three files:

| File | Role | Who edits it |
|---|---|---|
| `.github/rules/cpi-rules.yaml` | The rule catalogue. Every rule, allowed value and message is here | Rule owners |
| `.github/rules/cpi_validator.py` | The engine that reads the rules and applies them. It contains logic only, no rule values | Maintainers, rarely |
| `.github/workflows/CPI_iflow_Review.yml` | The reusable workflow that runs the engine and writes the summary | Maintainers, rarely |

**Almost every change is a change to `cpi-rules.yaml` only.** The file starts with a comment block that documents the format, so you can also read it as the reference.

## Anatomy of a rule

```yaml
- id: PKG-002
  title: Package business domain is allowed
  scope: package
  type: value_check
  params:
    value: "{package.domain}"
    operator: in
    expected: *business_domains
  fail_message: Unknown business domain
  hint: "Use one of the business domains from the naming conventions"
```

| Field | Meaning |
|---|---|
| `id` | Unique ID shown in the report. Prefix by group: `PKG`, `ART`, `IF` |
| `title` | One line saying what is checked |
| `scope` | `package` runs once per package, `artifact` once per artifact, `iflow` once per iFlow file inside the artifact |
| `type` | Which check to use (see below) |
| `params` | Settings for that check type |
| `severity` | `error` (default) fails the gate. `warning` is shown but never fails the gate |
| `enabled` | `true` (default) or `false` |
| `when` | Optional filter. The rule runs only if all conditions match, for example `package_types: [itf]` or `artifact_types: [IF]` |
| `pass_message`, `fail_message`, `hint` | Texts shown in the report. The hint tells the developer how to fix the finding |

### Check types

| Type | Use it to |
|---|---|
| `name_regex` | Check that a name matches a pattern. Parts of the name can be saved and reused by later rules |
| `value_check` | Compare a value with an expected value or list (`in`, `equals`, `contains`, `matches`, `starts_with`, `ends_with`, and the same with a `not_` prefix) |
| `xml_contains` | Require or forbid a text pattern in the iFlow XML |
| `xpath` | Look at specific elements of the iFlow XML with an XPath query |
| `zip_files` | Require or forbid files inside the artifact zip |
| `file_content` | Forbid or require text inside files of the artifact zip, for example scripts |
| `package_files` | Require or forbid files in the package folder |
| `header_names` | Check the names of headers or properties created by Content Modifiers against allowed and forbidden prefixes |

### Placeholders

Rules can use values of the item being checked, such as `{package.name}`, `{package.domain}`, `{package.type}`, `{package.key}`, `{package.tag.<tagName>}`, `{artifact.name}`, `{artifact.type}` and `{artifact.trigger}`.

A placeholder only has a value once the rule that sets it has passed. If it is missing, rules that depend on it are shown as **SKIP** instead of failing a second time.

## Common changes

| I want to… | Do this |
|---|---|
| Stop a rule from running | Set `enabled: false` on the rule |
| Make a rule advice only | Set `severity: warning`. It is then shown as a warning and never fails the gate |
| Allow a new business domain, package type, artifact type, trigger or header prefix | Add the value to the matching list under `lists:` at the top of the file. Every rule that uses the list picks it up |
| Change the text developers see | Edit `fail_message` or `hint` |
| Apply a rule only to some items | Add a `when` block |
| Add a new rule | Copy a similar rule, give it a **new unique `id`**, change `title`, `type`, `params` and the messages |

### Example: add a rule

This rule warns when a Groovy script contains the word `password`:

```yaml
- id: IF-060
  title: Scripts do not contain the word password
  scope: iflow
  type: file_content
  params:
    path: 'script/.*\.groovy$'
    pattern: 'password'
  severity: warning
  fail_message: A script mentions a password
  hint: "Keep credentials in a security artifact, not in a script"
```

Use single quotes for patterns so that backslashes are kept as written. Choose an `id` that is not used yet. The file's header comment has more ready-made recipes (forbid a file type, forbid a step type, require a setting).

## Testing a change

1. Create a branch in `integration-devops-framework` and edit `cpi-rules.yaml` there.
2. Open **Actions**, select **CPI IFlow Review (Manual)**, and in **Use workflow from** choose your branch. The manual review uses the rules and engine of the branch it is started from.
3. Enter a package or an iFlow that you know should pass, and one that should fail.
4. Read the summary. The report ends with a table of every rule and how often it passed, warned, failed or was skipped. Check that your rule behaves as you intended.
5. Merge the branch when the result is right.

The engine checks the rules file when it loads it. A rule with a missing field, an unknown type, an unknown operator or a duplicate `id` stops the run with a clear message, and no findings are reported.

You can also run the engine on your own computer. It needs Python 3 with the packages `pyyaml` and `lxml`:

```bash
python .github/rules/cpi_validator.py --source <folder with packages> --rules .github/rules/cpi-rules.yaml --package "<package>"
```

## When a change to the Python file is needed

Only when a rule needs something the check types cannot express, for example a new kind of check, a new operator or a new placeholder. In that case:

- Keep rule values out of the Python file. It must contain logic only.
- Document the new type in the header comment of `cpi-rules.yaml`.
- Update this page and [Review iFlow](2-Review-iFlow).

## Keeping the rules in line with the naming conventions

The rules turn the bMx CPI naming conventions into checks. When the conventions change, update the matching rules and lists, and the hint texts that quote the convention.

## Related pages

- [Review iFlow](2-Review-iFlow)
- [Maintain: CI/CD](3-Maintain-CICD)
- [FAQ](4-FAQ)
