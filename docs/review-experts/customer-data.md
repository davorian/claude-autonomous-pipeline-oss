---
id: customer-data
label: "Customer data — none, one or several matches, and is it the right one?"
when_content: ["findFirst", "findOne", "find_by", "get_by", "Repo.one", "List.first", "Enum.at", "scalar_one", "(query|results?|rows|scalars..).first", "(ies|rows|results|items|records|data|list|matches|users|customers|accounts|orders|members).0.", "limit:? 1$", "limit:? 1 ", "date.?of.?birth", "phone", "postcode", "surname", "last.?name"]
blast_radius: high
reversibility: varies
---

# Expert: customer-data

Code is usually written against one tidy example. Real people share phones, hold several
accounts, change their names and leave old records behind. This lens runs the code
against them.

## Questions

1. **None, one, several** — for each lookup, what happens with no match, one match and
   many? Taking the first result needs a stated rule that makes it the right one.
2. **Shared details** — can two people have this phone, email, address, name or birth
   date (a household, a business, a parent and child)? Is a person picked before the code
   knows who they are?
3. **Same value, different spelling** — for each comparison of dates, phone numbers, names
   or money: are both sides put into one form first? Compared as plain text, 01.01.1980
   and 1980-01-01 are different days, and a real person is turned away.
4. **Old and odd records** — cancelled, expired, merged, imported, or missing a field that
   is "always" there. Does the record's status matter here, and is it checked?
5. **Meaning** — does the answer say what the business would say? An unknown customer is
   not a broken system, and a broken system is not an unknown customer.

## How to use

Answer each question for every lookup and comparison in the diff, not once for the whole
change.

## Falsifiability

Write the one line of made-up data that breaks it, and what the code would return. If that
data can't exist (a unique constraint, a validated field), cite the line and drop the
finding.
