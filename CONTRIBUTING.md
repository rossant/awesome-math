# Contributing to Awesome Math

Thank you for helping maintain this list. Read these rules before suggesting a
resource or correction. Issue and pull request creation is reserved for
repository collaborators.

## Suggest a resource

Post suggestions as comments in the pinned **Suggestions and corrections**
thread in [Discussions](https://github.com/rossant/awesome-math/discussions/categories/suggestions-and-corrections).

For each suggestion, include:

- the resource name and official URL;
- who it helps and what it adds beyond the closest entries already listed;
- concrete evidence of usefulness, such as documented educational or research
  use or substantive independent assessment; if outside evidence is limited,
  explain what exceptional value the resource demonstrates;
- your relationship to the resource, including any financial interest.

Suggest one resource per comment. Read the selection criteria below before
posting. We review suggestions occasionally and cannot promise a response or
an individual assessment.

If a suggestion is accepted, a collaborator will make the change and credit
the contributor. For a substantial contribution, a maintainer may ask you to
prepare changes in your own fork and share a link in the discussion. You do not
need collaborator access to suggest a resource or prepare changes in a fork.

## What belongs in this list

A resource should:

- have a clear use in mathematics;
- serve a clear audience;
- provide enough depth, teaching value, authority, or technical value to
  justify a permanent entry;
- add useful coverage or improve on resources already listed;
- have a stable official page;
- have a clear owner, author, institution, or maintainer;
- include an accurate description of its value.

The proposer should have reviewed the resource. Search the README, open issues,
closed issues, and pull requests before submitting it.

The subject structure is informed by the
[Mathematics Subject Classification 2020](https://msc2020.org/), with broader
groups chosen for easier browsing. Suggest the section that will help readers
find the resource. Maintainers may choose another section during review.

## Evidence of usefulness

We prioritize resources with demonstrated usefulness beyond their authors' own
examples. For software and interactive tools, this normally means documented
use by the intended audience or substantive independent assessment. Examples
include classroom use, research use, downstream integrations, and informed
reviews describing actual experience with the resource. Link concrete evidence
where available and distinguish author claims from independently supported facts.

Large audiences, institutional adoption, minimum star counts, and a minimum age
are not required. A small specialist community can provide strong evidence of
usefulness. New or little-used resources may qualify when their exceptional
mathematical, educational, or technical value is clearly demonstrated. Inclusion
is not intended primarily to help projects acquire their first users.

Expectations depend on the resource's scope. General-purpose solvers and computer
algebra systems need stronger evidence of reliability and usefulness across
their advertised coverage than a focused exposition that can be assessed
directly. Resources overlapping established entries should demonstrate a
meaningful advantage for readers, such as accessibility, language coverage, or
an unusually effective teaching approach.

Releases and active maintenance support continued stewardship. Tests check
particular technical properties. Neither substitutes for evidence of usefulness;
feature counts, stars, downloads, publicity, and directory listings alone are
also insufficient.

## Resources we usually decline

We usually decline:

- generic calculators and converters;
- tutoring marketplaces;
- SEO, affiliate, and lead-generation pages;
- thin interfaces around a general AI model or computer algebra system;
- printable worksheet and graph-paper sites;
- small personal demonstrations with narrow use;
- new projects with little evidence of quality or use;
- bulk lists that have not received careful human review.

We usually decline individual original research papers and project repositories
whose primary purpose is to present new mathematical results. These are better
suited to subject-specific literature searches, preprint archives, and specialist
journals. Surveys, expository articles, reference collections, and reusable
research software may qualify when they offer substantial value beyond
presenting the authors' own results.

Past entries do not set a minimum standard for future entries. The list may
contain older resources that no longer meet the current policy. Maintainers will
review those entries over time.

## Free and paid resources

We prefer free and open resources.

A paid resource may qualify when it is widely respected, unusually useful, and
hard to replace. The entry must state any paywall, registration requirement,
limited free plan, or other access restriction.

## Talks, essays, and event archives

Talks, essays, seminars, and workshops may qualify when they offer lasting
mathematical value. Prefer a stable series page or archive over an individual
announcement.

A recurring series should have a useful archive or clear evidence of continued
stewardship. A completed workshop should provide recordings, notes,
proceedings, code, data, or another substantial record. Pages whose main use is
registration or a current schedule are usually too temporary.

An individual expository post or case study needs a high bar. Claims about
mathematical discovery or proof should link to a paper, formal proof,
reproducible code, released data, or careful independent assessment. The
description should make the verification method and the role of human review
clear. Supporting evidence does not by itself make an original research
contribution eligible for inclusion; the resource must also fit the scope above.

We usually decline company announcements without supporting technical material,
live leaderboards, current model rankings, and posts whose value depends on
recent news.

## Self-authored resources and AI assistance

You may nominate your own work. State your relationship to it. Self-authored
resources must meet the same evidence standard above; the author's own
recommendation alone is insufficient.

You may use AI tools while preparing a contribution. Check every claim, link,
and description yourself. You remain responsible for the contribution.
AI-assisted authorship is neither a reason for rejection nor evidence of quality.

## Entry format

Use this format:

```markdown
- [Resource name](https://example.com/) - Why it is useful and who it is for.
```

Each entry should:

- link to the official landing page when possible;
- use a stable page instead of a version-specific PDF when both are available;
- contain a short, factual description;
- state the expected level when it is unclear;
- state access restrictions;
- end with a period.

Do not add format emojis to new entries.

## Corrections and maintenance

Report broken links, outdated entries, spelling errors, description problems,
and category suggestions in the same pinned discussion. Identify the entry,
explain the proposed correction, and describe how you checked it. Group related
corrections in one comment.

If you have prepared changes in your own fork, you may share a link. A
collaborator will review accepted changes, bring them into the repository,
and credit the contributor.

Collaborators should keep maintenance pull requests focused and explain what
changed and how it was checked.

Do not recommend removing a resource based only on a timeout, `403` response,
or other automated link-check result. Look for a current official page and
confirm the resource status first.

## Local checks

Before submitting a pull request, run:

```shell
python scripts/validate.py
npx --yes awesome-lint@2.3.0
```

## Review

Inclusion is an editorial decision. A declined nomination may still be useful or
well made. It may have too much overlap, too little evidence, or a scope that
fits another list better.

Maintainers may edit descriptions, choose a different section, ask for more
evidence, or close incomplete nominations.

After a suggestion is declined, add substantial new evidence as a reply to the
original discussion comment or in the existing nomination issue. Repeated
suggestions without substantial changes may be treated as duplicates.
