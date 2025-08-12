This is a typical `pyproject.toml` to use at the root of `the odoo/enterprise` repo.
Replace `${ODOO_VERSION}` as appropriate (e.g. `18.0`).

```toml
# use the hatchling build backend, with the hatch-odoo plugin
[build-system]
# hatchling upper bound as temporary workaround for
# https://github.com/pypa/hatch/issues/1113#issuecomment-1850233588
requires = ["hatchling!=1.19", "hatch-odoo"]
build-backend = "hatchling.build"

[project]
name = "odoo-addons-enterprise"
version = "${ODOO_VERSION}"
authors = [{name = "Odoo SA", email = "info@odoo.com"}]
readme = "README.md"
#license = "LicenseRef-Proprietary"
classifiers=[
    "Development Status :: 5 - Production/Stable",
    "Programming Language :: Python",
    "Framework :: Odoo",
    "Framework :: Odoo :: ${ODOO_VERSION}",
    "Private :: Do Not Upload",
]
# dependencies are dynamic because they will be generated from Odoo addons manifests
dynamic = ["dependencies"]

# enable the hatch-odoo metadata hook to generate dependencies from addons manifests
[tool.hatch.metadata.hooks.odoo-addons-dependencies]
# enable the hatch-odoo build hook to locate the Odoo addons
[tool.hatch.build.hooks.odoo-addons-dirs]

[tool.hatch-odoo]
# if our addons have non standard version numbers, let's help hatch-odoo discover the Odoo version
odoo_version_override = "${ODOO_VERSION}"
# don't generate dependencies on odoo addons, since all addons on which enterprise depends are in odoo
external_dependencies_only = true
dependencies = ["odoo==18.0.*"]
# our addons are at the repo root
addons_dirs = ["."]
```
