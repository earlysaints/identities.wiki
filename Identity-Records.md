# Standards

Each identity appears in the Early Saints repository as a JSON record. These identity files housed in `identities/ids` do not adhere to a standardized schema. This allows for variations in naming traditions, alternate spellings, potential duplicates, and other data concerns across the set. Even so, when certain fields _are_ used in an identity record, they must adhere to the following standards.

## id (required)

All records must include an `id` key. Once issued, the `id` value cannot change.

The value begins with a 6-digit base-36 incremental number, with leading zeroes. For example, the record after `000009` would be `00000A`, then `00000B`. Digits must be capitalized (no lowercase a-z).

The rest of the ID value should approximate the name of the person as a string separated by dashes (not underscores). Where possible, place the principal surname first, followed by first and additional names: `000000-Roundy-Johanna-Carter`.

### Reserved ID Value

The ID number reserved for examples is `000000`. Official identites begin with `000001`.

##### Example

```json
{
    "id": "000000-Roundy-Johanna-Carter"
}
```

## locale (required)

All name values must be localized to the person's origin. The `locale` key maps an [IETF language code](https://en.wikipedia.org/wiki/IETF_language_tag) for interpreting values. As name values are encoded in the UTF-16 standard, the IETF code defines the character set in use and may also define the naming schemes used in the locale (e.g., use of patronymics vs. single paternal surname).

##### Examples

```json
{
    "id": "000000-Roundy-Johanna-Carter",
    "locale": "en_US"
}
```

```json
{
    "id": "000000-Mahābhārat-Śiv",
    "locale": "sd_IN"
}
```

## names (required)

The `names` key maps to an array of name objects. Each identity record must include at least one name object to be issued an ID.

## names.full (required)

The expression of the name as a string as normally written out in primary or curated sources.

##### Example

```json
{
    "id": "000000-Roundy-Johanna-Carter",
    "locale": "en_US",
    "names": [
        {
            "full": "Johanna Carter Roundy"
        }
    ]
}
```