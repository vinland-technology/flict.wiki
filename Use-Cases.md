# Definitions

* **package** - a package consists of **name**, **version**, **license** and a list or tree of dependencies (themselves packages)

* **license** - can be a single license (e.g. `MIT`) or a compound (e.g. `MIT AND BSD-3-Clause or GPL-2.0-or-later`) 

# Use Cases

* **check compatibility for a package** - check if the licenses of a package and the licenses of its dependencies are compatible with each other, and suggest licenses for outbound

* **check compatibility between licenses** - check if licenses are compatible with each other

* **simplify license expression** - simplify license expressions such as `MIT AND MIT` to `MIT`

* **apply policy to checked package** - given a checked package, and reported outbound licenses, a policy should be applied to the outbound to see if a package can be used given the policy and compatibility
