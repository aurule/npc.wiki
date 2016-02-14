# NPC Listings

The NPC listings created by the `list` command are a handy way to get displayable versions of every character into one place, like a campaign website. Here's how they work under the hood.

## Gathering the Files

The characters in a listing are modified slightly before being passed to the formatter.

1. Characters with the `@skip` directive are omitted from the output.
2. The `@type` is replaced by the contents of the `@faketype` tag.
3. Any characters that still have no `@type` tag are given the "Unknown" type. The character file is not changed.

After all the files have been gathered, they are sorted alphabetically by the last word in their main name.

## Output Formats

There are currently two supported output formats: JSON and Markdown. Each one is designed to create a different kind of listing.

### JSON Listings

[JSON](http://www.json.org/) listings are the simplest. They simply contain the character data after it's been gathered. This format is designed to be used for passing this data to other programs for further manipulation.

Metadata in a JSON listing is simply an extra dict. It will always have a key named `meta` with a value of `True` so that it can easily be recognized.

### Markdown Listings

[Markdown](https://en.wikipedia.org/wiki/Markdown) listings are more involved and are designed to create readable web pages after being put through a markdown parser. NPC uses basic Markdown syntax, so the generated listing should work fine with whatever parser you use.

#### Metadata

The metadata in a Markdown listing can be included as YAML Front Matter or [MultiMarkdown metadata](https://github.com/fletcher/MultiMarkdown/wiki/MultiMarkdown-Syntax-Guide#metadata). YAML front matter appears like this:

```yaml
---
title: NPC Listing
created: 2016-02-14T16:12:49.359675
---
```

And MultiMarkdown Metadata appears like this:

```markdown
Title: NPC Listing
Created: 2016-02-14T16:12:49.359675
```

#### General Format

The details of each character are written to the listing based on their type (or fake type, if that was provided). Tags that are unique to a different type are not included in the output, even if they appear in the sheet.

Most characters use the following format.

Using this character sheet:

```
A devilishly evil man, forever battling a British spy.

@realname Dr. Evil
@name Douglas Powers, not widely known
@type Human
@group Evil League of Evil
@rank Pre-Founding Non-Member
@group SPECTRE
@rank Groupie

@appearance Bald, with a scar down his cheek and cocky eyebrow.
```

The listing would appear like this:

```markdown
# Dr. Evil

*AKA Douglas Powers, not widely known*
Human, Evil League of Evil (Pre-Founding Non-Member)
Member of SPECTRE (Groupie)

*Appearance:* Bald, with a scar down his cheek and cocky eyebrow.

A devilishly evil man, forever battling a British spy.
```

#### Changeling Characters

If Dr. Evil were kidnapped by a mad Faerie and returned as a Changeling (bear with me), his sheet might instead look like this:

```
A devilishly evil man, forever battling a British spy. Now doubly evil!

@realname Dr. Evil
@name Douglas Powers, not widely known

@changeling Wizened Chatelaine
@court Summer
@motley AWM
@group Evil League of Evil
@rank Pre-Founding Non-Member
@group SPECTRE
@rank Groupie

@mask Bald, with a scar down his cheek and cocky eyebrow.
@mien His body is completely depilated, with permanent eyebrows of dried blood. The scar on his cheek is an angry purple, and his eyes burn icy blue with resentment for the world.
```

His listing would then appear as this:

```markdown
# Dr. Evil

*AKA Douglas Powers, not widely known*
Changeling, AWM Motley, Summer Court
Wizened Chatelaine
Member of Evil League of Evil (Pre-Founding Non-Member), SPECTRE (Groupie)

*Mien:* His body is completely depilated, with permanent eyebrows of dried blood. The scar on his cheek is an angry purple, and his eyes burn icy blue with resentment for the world.
*Mask:* Bald, with a scar down his cheek and cocky eyebrow.

A devilishly evil man, forever battling a British spy. Now doubly evil!
```

## More About Metadata

Automatic fields: title, created


