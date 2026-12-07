# Mergington High School Security Policy

## Reporting a Vulnerability

The security of our school's website and student data is very important to us.
If you find a vulnerability, please report it privately so we can fix it before
it can be used to harm students or staff.

- **Do not** create a public issue for the vulnerability.
- Use GitHub's private vulnerability reporting feature to submit the report.
- Include steps to reproduce the issue and any screenshots, if available.
- Tell us whether the issue exposes any student data, even indirectly.

The IT Club will acknowledge your report within 3 school days and provide an
initial assessment of the issue.

## Supported Versions

We actively maintain the most recent version of the site. The latest commit on the
`main` branch is considered supported. Older versions, including published
releases or forks of this repository, are not supported. Security fixes will only
be released for the supported version.

| Version | Supported |
| ------- | ------------------ |
| latest  | :white_check_mark: |
| < latest | :x: |

## Response and Disclosure

The IT Club faculty advisor and the student tech team will work to:

1. Confirm the issue and understand its scope.
2. Fix the issue on the supported version.
3. Release the fix and, if necessary, notify affected users.

We ask that you keep your report private until the fix is released and we have
published a security advisory. We will credit you in the advisory unless you
ask us not to.

## Scope

This policy applies to the code in this repository, including the website and its
APIs. It does not apply to third-party services that the website uses, such as the
school's learning management system or email service.

## Attribution

This security policy is adapted from guidance in the GitHub documentation on
[adding a security policy to your repository](https://docs.github.com/en/code-security/getting-started/adding-a-security-policy-to-your-repository).
