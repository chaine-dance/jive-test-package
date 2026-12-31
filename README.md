# @chaine.dance/jive-test-package

The one throwaway package Jive's package provisioning is tested with, reused for every test run. Built with
jive-abstract-library 0.35.0, its deploy only stamps, packs and publishes it: the npm package is created, and its trusted
publisher set, when the organization deploys, not in this package's pipeline. It has no other purpose; don't depend on it.
