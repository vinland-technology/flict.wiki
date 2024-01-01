# Applicability

A report is returned from a call to `verify`:
* flict project file
* SBoM (SPDX 2.3)

# Definition

**combined work** - a package and its dependencies

**normalized license** - the normalized form, e.g. `GPL-2.0-only`, for a license, e.g. `GPLv2`

# Content

## meta

## all_licenses

## packages

package
* name of the package
* version
* description 
* license of the package
* licenses - list of all the licenses (not expressions) in the combined work
* compatibility - see separate section below
* dependencies - a list of packages
* outbound_licenses - a list of compatible outbound licenses 
* outbound_licenses_aliased - normalized names of the above
* outbound_license - the preferred compatible outbound licenses 
* outbound_license_aliased - normalized name of the above

# compatibility

Each package license is checked for compatibility against all the licenses of the combined work. 

* type - either "license" or "operator"
* name - license name (e.g. GPLv3)
* license_aliased - normalized license (e.g. "GPL-3.0-only")
* check - "inbounds_outbound" containing:

    * outbound - outbound license information. One of the licenses in the combined work 

        * type - either "license" or "operator"

        * name - name of the outbound license to check the packages license against

     * outbound_aliased - normalized outbound license

     * allowed - whether or not the license is allowed as per license policy 

     * problems - problems encountered while checking compatibility (e.g. unknown license)

     * compatibility - "No", "Yes", "Unknown" - the status of the compatibility check

## 



