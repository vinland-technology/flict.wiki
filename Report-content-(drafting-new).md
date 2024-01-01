# Applicability

A [Package Report](#package_report) is returned from a call to `verify`:
* flict project file (e.g. `flict verify --flict example-data/europe-small.json`) 
* SBoM / SPDX 2.3 (e.g. `flict verify --sbom-dir example-data/ --sbom example-data/freetype-2.9.spdx.json`)

A [Compatibility Report](#compat_report) is returned from a call to `verify`:
* outbound license against an inbound license (e.g. `flict verify -il MIT or X11 -ol BSD-3-Clause`)

# Definition

**combined work** - a package and its dependencies

**normalized license** - the normalized form, e.g. `GPL-2.0-only`, for a license, e.g. `GPLv2`

# <a name="package_report">Package report</a> 
 
## meta

## all_licenses

## packages

package
* name of the package
* version
* description 
* license of the package
* licenses - list of all the licenses (not expressions) in the combined work
* compatibility - Each package license is checked for compatibility against all the licenses of the combined work. See [Compatibility Report](#compat_report)
* dependencies - a list of packages
* outbound_licenses - a list of compatible outbound licenses 
* outbound_licenses_aliased - normalized names of the above
* outbound_license - the preferred compatible outbound licenses 
* outbound_license_aliased - normalized name of the above

# <a name="compat_report">Compatibility report</a> 

* type - either "license" or "operator"
* operands - list of [Compatibility Report](#compat_report). Only present if type is "operator". 
* name - license name (e.g. GPLv3)
* license_aliased - normalized license (e.g. "GPL-3.0-only")
* check - "inbounds_outbound" containing:

    * outbound - outbound license information. One of the licenses in the combined work 

        * type - either "license" or "operator"

        * name - name of the outbound license to check the packages license against

     * outbound_aliased - normalized outbound license

     * allowed - whether or not the license is allowed as per license policy 

     * problems - problems encountered while checking compatibility (e.g. unknown license)

     * compatibility - "No", "Yes", "Unknown" - the status of the compatibility check. If type is "operator", this value contains the value summarized from the operands (which themselves may be [Compatibility Report](#compat_report). So this value is the only value you need to check.



