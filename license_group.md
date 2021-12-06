# License groups

The current solution, in flict, to check compatiblity between two
licenses is done using the license compatiblity matrix from
[OSADL](https://www.osadl.org/).

This matrix does not cover all licenses as supported and identified by
Scancode and listed in [ScanCode
LicenseDB](https://scancode-licensedb.aboutcode.org/). Adding ~700
permissive licenses to a matrix would be quite a job so a discussion
has been iniiated with [Till Jaeger](https://github.com/LeChasseur)
and [Philippe Ombredanne](https://github.com/pombredanne/) to look in
to using Scancode license database' category, such as
*[Permissive](https://scancode-licensedb.aboutcode.org/?search=Permissive)*,
and treat the licenses in that Category as *one* and add compatiblity
information for that group. This would make it possible to add a rule
stating that for example `GPL-2.0-only` is compatible with
`Permissive` and we would all of a sudden gain support for ~700
licenses.

## Problem

However the Permissive vartegory contains `Apache-2.0` which is not
compatible (in either way) with GPL-2.0 family of licenses.

## Solution

We need to add, perferably in Scancode license database, additional
information about which licenses (staring with the licenses in the
matrix) is compatible with this group.

## Future

We could also look into other Categories.

