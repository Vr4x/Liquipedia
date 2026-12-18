# Team pages

## Recommended page architecture

The Counter-Strike Team Page Tutorial's design outline is:

1. Liquipedia links / team tab header
2. `{{Infobox team}}`
3. Short introductory information
4. `==History==` and timeline/dynamic tabs
5. `==Player Roster==`
   - `===Active===` active squad
   - `===Former===` former squad and former players
6. `==Organization==`
   - active staff
   - former organization/staff where relevant
7. `==Results==` achievements and recent matches
8. `==Trivia==`, `==Videos==`, `==Interviews==`, `==Links==`
9. `==References==` and `{{Reflist}}`
10. `{{Team roster}}` where applicable

Not every section is mandatory. Include only sections with useful, sourced content.

## Infobox

The tutorial's standard team infobox includes fields such as:

```wikitext
{{Infobox team
|name=
|image=
|location=
|location2=
|region=
|coaches=
|ceo=
|manager=
|captain=
|sponsor=
|game=
|website=
|website2=
|twitter=
|facebook=
|youtube=
|twitch=
|stream=
|reddit=
|fanclub=
|created=
|disbanded=
}}
```

Use the full team name; use the logo filename from Liquipedia Commons; distinguish organization location from team location; and only add verified staff, sponsor, game, social, creation, and disbandment information. Check current template documentation for exact field support.

## Timeline

Use dated, sourced events. Examples of useful events include roster signings/departures, coach changes, organization announcements, transfers, and disbandment/reformation. The tutorial demonstrates `{{tabs dynamic}}` for year-organized timelines. Keep entries factual and chronological; do not turn rumors into confirmed events.

## Roster and staff

The tutorial demonstrates active/former roster structures and staff entries using `{{Squad}}` and `{{Person}}`. Its staff example uses fields for ID, flag, name, role, and join date. Verify the current squad template and date conventions on the live wiki.

A team's `{{Team roster}}` navbox can automatically include players in the active squad, according to the tutorial.

## Quality checklist

- Correct team identity and any historical name distinction.
- Active and former players are not mixed.
- Every transfer/change has a date and source.
- Staff roles and dates are supported.
- Results are complete and consistent with tournament pages.
- The correct logo variant is used and has valid rights.
- The article is neutral, concise, and internally linked.
